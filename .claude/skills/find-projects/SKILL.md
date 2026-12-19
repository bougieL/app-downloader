---
name: find-projects
description: 每次运行从 docs/ 已收录的应用实时归纳兴趣方向（方向、关键词、star 门槛都不写死），用 gh search repos 在 GitHub 找「近一周内有 push」且可能感兴趣的新项目（自动排除已收录仓库），按固定模板输出推荐清单。用于"找找有什么新项目 / 推荐点项目 / 有什么值得装的"这类发现请求；要安装找到的项目时交给 download-app。
---

# 发现 GitHub 上感兴趣的新项目

兴趣来源就是本项目 `docs/`：docs 收录了什么，就说明用户对什么感兴趣。
只读操作：只搜、只看，**不** star / watch / fork / 发 issue。是否安装由用户决定；
要装就交给 `download-app` skill，由它建 `docs/<应用名>.md` 并安装。

## 0. 前提

- 先 `gh auth status` 确认已登录（未登录搜索限额只有 10 次/分钟，登录后 30 次/分钟）。
- search API 限额 30 次/分钟：整轮控制在 **10 次搜索以内**，相邻两次搜索之间 `sleep 2`。
- 网络偶发 `EOF`（走代理），重试一次即可；连续失败就停下报告，别硬刷。
- 临时文件放项目 `tmp/`。

## 1. 从 docs/ 实时归纳兴趣方向

**方向不写死在本文档里，每次运行都从 docs 重新归纳**——docs 收录变了，
方向、关键词、star 门槛都跟着变。

第一步，读这些文件拿到"当前收录了什么"：

- `README.md` 的应用表（应用、仓库、类型）
- `docs/games/README.md`、`docs/pc-games/README.md`、`docs/waydroid/README.md`、`docs/mobile/README.md`
- `docs/tv/` 没有 README，看文件名即可

第二步，把收录的应用聚类成若干**兴趣方向**。聚类看这些信号——只是提示，
不是固定分类，也不穷尽：docs 里出现新的聚类线索就用上。

- 应用类型：桌面客户端 / CLI / TV APK / 模拟器……
- 使用场景：B 站、TV 影视、游戏串流、输入法、邮件……
- 技术栈：GPUI、Flutter、GTK4/libadwaita、TVBox、rime……
- 生态圈：GNOME 扩展、coding agent 配套工具、zsh 插件……

第三步，给每个方向落地搜索参数，全部从 docs 推导：

- **关键词**：优先用 docs 里现成的描述词和技术栈词（某文档自称"B 站第三方客户端"
  → `bilibili client`；用 GPUI 写的 → `gpui`）；中文场景词（哔哩哔哩、短剧、电视盒子）
  也值得单独搜一遍。
- **star 门槛**：按该方向已收录应用的量级定——同类都是几千 star 就定 `>=500`，
  收录的是几百 star 的小众应用就降到 `>=50`。
- 方向总数以"整轮 ≤10 次搜索"为限，相近方向合并；用户点名了方向就只搜那几个。

第四步，机械收集"已收录仓库"作为排除清单（比对时大小写不敏感）：

```bash
mkdir -p tmp
grep -rhoE 'github\.com/[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+' README.md docs \
  | sed -E 's/[.)]+$//' | sort -u > tmp/known-repos.txt
```

（清单里混着 `github.com/repos/xxx` 这类 API 路径和 `.git` 后缀，无所谓，不会撞上搜索结果。）

## 2. 搜索

"近一周有更新"的判定 = **pushedAt（最后一次 push）在近 7 天内**，硬过滤，两层都要上：

- `--updated ">=<7 天前的日期>"`：gh 会翻译成 GitHub 的 `pushed:` 限定符（实测生效）；
- `--jq` 里再用完整时间戳精确复核（`--updated` 只到日期粒度）。

单方向主查（在"近一周活跃"里按热度排）：

```bash
d=$(date -u -d '7 days ago' +%Y-%m-%d)
ts=$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)
gh search repos '<关键词>' \
  --updated ">=$d" --stars '>=<该方向门槛>' --archived=false \
  --sort stars --limit 15 \
  --json fullName,description,stargazersCount,language,pushedAt,createdAt,homepage \
  --jq ".[] | select(.pushedAt >= \"$ts\") | [.fullName, .stargazersCount, .language, .pushedAt, (.description // \"-\")] | @tsv"
```

第二遍（可选，找"新冒头的"）：同一查询加 `--created ">=90 天前的日期"`，其余不变。

要点：

- 一个方向 1 次搜索起步，结果太少再补第二组关键词；所有方向合计 ≤10 次。
- 用户点名只找某几个方向时只搜那几个；没点名就全方向各跑一轮。
- **平台剔除**：本机是 Linux + GNOME + Wayland。描述里明显 Windows-only / macOS-only /
  iOS-only 的项目直接剔除；TV / Android / iOS 端配合家里电视和手机用的可以保留。
- 已收录项目的 fork、镜像、re-release（`xxx-releases` 这种发布仓库）默认跳过，
  除非明显比本体活跃得多。
- 结果里 star 数或简介看起来像营销/刷量的，标注存疑，不要直接推荐。

## 3. 短名单复核

每个方向取前 3，合并去重后总数 ≤10，逐个补三件事，支撑"值不值得装"的判断：

```bash
for repo in <owner/repo ...>; do
  echo "== $repo"
  gh api "repos/$repo" --jq '"pushed: " + .pushed_at + "  stars: " + (.stargazers_count|tostring)'
  gh api "repos/$repo/commits?per_page=1" --jq '"默认分支最近提交: " + .[0].commit.committer.date'
  gh api "repos/$repo/releases/latest" --jq '"最新 release: " + .tag_name + "（" + .published_at + "）"' 2>/dev/null \
    || echo "最新 release: 无"
done
```

- pushedAt 一周内、但默认分支最近提交很旧 → 标注「仅侧分支有推送」，降级处理。
- 有近一周的新 release → 对本项目可直接走 download-app，重点标注。

## 4. 输出模板

输出**必须**套用下面的模板，**全程用列表，不用表格**。日期一律换算成「x 天前」
（相对运行当天，且 ≤7 天，因为过了硬过滤）：

```markdown
# GitHub 项目发现（<YYYY-MM-DD>）

筛选：近 7 天有 push（>= <YYYY-MM-DD>）｜非 fork｜非 archived｜已排除 docs/ 收录的 <N> 个仓库
本轮搜索 <M> 次，覆盖方向：<方向列表>

## <方向名>

- **[owner/repo](https://github.com/owner/repo)** ｜ ⭐ 12.3k ｜ Rust ｜ 推送 2 天前 ｜ release v1.2.3 · 3 天前（无 release 写「无」）
  - 说明：一句话中文简介
  - 理由：具体到胜出的点——活跃、有 deb/rpm 资产、能替代现有某应用等

## 小结

- **值得装**：[owner/repo] —— 理由。想装就说「装 <应用名>」，走 download-app。
- **观望**：[owner/repo] —— 理由（release 长期不发 / 仅侧分支有推送 / 平台不符 / 同类已有更强的）。
- **本周没有新发现**：<方向列表>（想放宽就把该方向 star 门槛减半，或换关键词再跑一轮）。
```

输出规则：

- 每个方向最多 3 条，宁缺毋滥；没有合格结果的方向保留标题并写「无」。
- ⭐ 用 k 缩写（如 23436 → 23.4k）；简介翻成中文，全中文输出。
- 推荐理由要具体；「很活跃」「很热门」这类没有信息量的词不要写。
- 排除掉的已收录仓库不要出现在清单里，也不用逐条说明。

## 5. 边界

- 全程只读；不自动安装、不自动写 `docs/`、不自动提交。
- 搜索词里不要带用户名、内网地址等私有信息。
- 用户选定要装的应用后交给 `download-app` 处理，本 skill 到输出为止。
