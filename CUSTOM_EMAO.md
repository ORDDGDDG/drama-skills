# 带货定制层（ORDDGDDG 分支说明）

本仓库 fork 自 [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)（MIT）。在原版短剧流程上加了一层「带货剧情广告」规则，来自拼多多沐浴油外星人带货片（EMAO 项目）的打磨与出片复盘。原版文件只在索引里各加了一行链接，方便以后同步上游。

## 新增文件

| 文件 | 用途 | 由哪个技能读取 |
| --- | --- | --- |
| `skills/short-drama-develop/references/genre-cards/带货剧情广告.md` | 题材卡：对立到认同五拍结构、嘴替角色、口号、CTA、拆条 | short-drama-develop |
| `skills/short-drama-image-prompts/references/nano-banana.md` | 香蕉 / 香蕉 Pro 生图：参考图用法、正面写法、微观尺寸参照 | short-drama-image-prompts |
| `skills/short-drama-video-prompts/references/ad-production-lessons.md` | 视频生成实测经验：不传九宫格、角色锁只写外观、HappyWan / HappyHorse 参数 | short-drama-video-prompts |
| `skills/short-drama-review/references/rubric-ecommerce-ad.md` | 带货合规与转化核查：宣称、画面、产品效果如实、平台 CTA | short-drama-review |

## 改动的原版文件（各加一行链接）

- `skills/short-drama-develop/references/genre-cards.md`（题材表加一行，卡数 15 → 16）
- `skills/short-drama-develop/SKILL.md`、`references/genre-and-hook-playbook.md`（卡数 15 → 16）
- `skills/short-drama-image-prompts/SKILL.md`、`skills/short-drama-video-prompts/SKILL.md`、`skills/short-drama-review/SKILL.md`（按需参考列表各加一行）

## 用法

立项时说明是带货片，例如：

```text
用 short-drama 技能新建一个带货剧情广告项目：拼多多，EMAO 香氛水感沐浴油，80–100 秒，竖版，生图用 Nano Banana，视频用 HappyWan
```

审查时：

```text
用 short-drama-review 审查 EP001，按带货广告合规清单一起查
```

## 同步上游

```bash
git remote add upstream https://github.com/zenstory-ai/drama-skills
git fetch upstream
git merge upstream/main   # 冲突只可能出在上面几行索引链接
```
