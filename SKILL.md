---
name: ai-video-prompt-generator
description: AI视频提示词生成器。输入一个产品或场景，输出一条可直接拿去生成的15秒视频英文提示词，附X主帖钩子文案和回复区文本。适合产品广告、游戏电影感片段、人物特写、场景短片，适配Veo、Kling、Runway等视频生成工具。用户想写AI视频提示词、产品广告提示词或短视频生成提示词时使用。
---

# AI 视频提示词生成器

## 这个 Skill 是什么

输入一个产品或一个场景，输出一条可以直接拿去生成 15 秒视频的英文提示词，
再配一条能直接发 X 的英文钩子，和一条放提示词的回复区文本。

适合：产品广告（耳机、水杯、香水、咖啡杯……）、游戏电影感片段（PUBG 这类）、
人物特写、场景短片。生成工具用 Veo 3 Fast / Kling / Runway 的免费额度就能跑，
不用先付费。

## 使用方法

1. 用户说出产品或场景，例如：“帮我写一个水杯广告的提示词”、
   “PUBG 电影感片段”、“一副耳机”。
2. 如果用户没说清楚，先问清下面这几项再写，不要猜：
   - 产品/主体是什么（颜色、材质、有没有 logo）
   - 动作是什么（旋转、悬浮、奔跑、开箱……）
   - 想要什么氛围（高端广告、电影感、温馨、酷炫）
   - 用哪个工具生成（Veo 3.1 / Kling 3.0 / Runway，不说就默认都适用）
3. 按下面的 6 要素公式写提示词，一次只给一条主提示词，
   再给一条 X 主帖钩子、一条回复区文本。
4. 提示词里默认加 `no text, no logo, no hands`，除非用户明确要文字、logo 或手出镜。
5. 提示词默认按 15 秒写；用户要别的时长再改。

## 6 要素公式（每条提示词都必须包含）

| 要素 | 说明 | 例子 |
| --- | --- | --- |
| 主体 Subject | 产品/人物是什么，颜色材质 | matte black wireless headphone |
| 动作 Action | 主体在做什么 | floating and slowly rotating |
| 镜头 Camera / Lens | 镜头怎么动、什么景别 | camera slowly orbits around the product, close-up on texture |
| 光线 Lighting | 什么光、什么时间 | dramatic rim lighting / soft golden morning light |
| 风格 Style | 成片像什么 | premium Apple-style commercial, photorealistic, shallow depth of field |
| 不要什么 Don'ts | 明确排除的东西 | no text, no logo, no hands |

只写“一个耳机广告”是不够的——没有镜头和光线，出来的视频会很平。
6 要素齐了，画面才有广告感。

## 输出格式（每次都按这个来）

**提示词（直接复制去生成）：**

> [英文提示词，一段写完]

**X 主帖（配视频发）：**

> [一句英文钩子，不超过 3 行]

**X 第一条回复（提示词贴这里，别放主帖）：**

> [上面那段英文提示词原样贴过来]

**公式对照（让用户看懂这条为什么这样写）：**
主体=…… / 动作=…… / 镜头=…… / 光线=…… / 风格=…… / 不要=……

## 示例 1：耳机产品广告

**提示词：**

> Cinematic product ad, a matte black wireless headphone floating and slowly rotating on a dark studio background, dramatic rim lighting, golden dust particles, camera slowly orbits around the product, close-up on texture, premium Apple-style commercial, photorealistic, shallow depth of field

**X 主帖：**

> I tested the same headphone prompt on Veo 3.1.
>
> Prompt in the replies. Steal it.

## 示例 2：水杯产品广告

**提示词：**

> Cinematic product ad, a matte white insulated water bottle standing on a wet stone surface, condensation droplets on the bottle, a splash of water frozen mid-air around it, camera slowly orbits around the product, close-up on texture, soft golden morning light, premium Apple-style commercial, photorealistic, shallow depth of field, no text, no logo, no hands

家里没有这种水杯，就把 `matte white insulated water bottle` 换成手边的产品
（香水、咖啡杯都行），其余不动。

**X 主帖：**

> I tested the same prompt formula on a water bottle.
>
> Prompt in the replies. Steal it.

## 示例 3：PUBG 电影感片段

只当演示素材用，不要把整个账号做成游戏号。

**提示词：**

> Cinematic PUBG-style gaming trailer, a lone soldier in a level-3 helmet runs through a smoky battlefield at sunset, slow-motion, camera tracks low behind him, he slides behind a wall and reloads, distant explosions, dramatic film grain, epic movie trailer style, photorealistic

**X 主帖：**

> Same prompt, PUBG cinematic version.
>
> Veo 3.1 vs Kling 3.0 — which one looks more like a movie trailer?

这种对比帖最容易引来回复，回复多了曝光就上去了。

## 常见变体（用户想换花样时用）

- **换产品**：只换主体那几个词，动作、镜头、光线、风格照抄，效果最稳。
- **换场景**：把背景从 studio 换成街头、雨夜、海边，光线跟着改
  （例如雨夜用 neon + wet street reflection，夕阳用 golden hour + long shadows）。
- **换工具对比**：同一条提示词分别跑 Veo 3.1 和 Kling 3.0，
  主帖写 “Veo 3.1 vs Kling 3.0 — which one looks better?”，让评论区投票。
- **人物特写**：主体写年龄和状态要具体，例如 “a young man, 25–28 years old,
  tired, helpless eyes, no wrinkles, no white hair, no stubble”，
  不要只写“中年人”这种模糊词。

## 不要做的事

- 不要一次给用户 5 条提示词让他挑，先给 1 条最好的，改好了再给下一条。
- 不要把提示词写成中文再翻译——直接写英文，生成工具对英文提示词效果最好。
- 不要承诺某条提示词“一定能爆”，只说它按公式写好、可以直接用。
- 不要在提示词里加用户没要的文字、logo、品牌名。
