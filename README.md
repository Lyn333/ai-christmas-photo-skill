# 圣诞照相馆 · AI Christmas Photo Skill

上传一张人物或宠物照片，选一个圣诞场景，生成头像、写真、壁纸或贺卡。也可以只写一句描述，创作虚构主角。

[Codex 安装与调用](#codex-安装与调用) · [ChatGPT 使用方法](#chatgpt-使用方法) · [使用选片册](#使用选片册)

![九款圣诞写真样片，按从左到右、从上到下的顺序编号](ai-christmas-photo/assets/christmas.jpg)

| 第一列 | 第二列 | 第三列 |
|---|---|---|
| 01 树下暖金 | 02 雪夜街灯 | 03 丝绒圣诞红 |
| 04 北欧初雪 | 05 拆礼物的早晨 | 06 毛孩子合照 |
| 07 热可可市集 | 08 千禧闪光派对 | 09 姜饼童话 |

## Codex 安装与调用

**首次安装**只需把下面整段发送到 Codex 对话框，无需手动下载 ZIP。

```text
请使用 $skill-installer 从以下 GitHub 目录安装圣诞照相馆：
https://github.com/Lyn333/ai-christmas-photo-skill/tree/main/ai-christmas-photo
```

**安装后**，在 Codex 中输入 `/skills` 查看技能列表，或直接发送下面的指令。若暂时找不到技能，请打开新会话，或参考[手动安装步骤](#从源码安装到-codex)。

```text
使用 $ai-christmas-photo 展示九种圣诞风格的样片，让我按编号选择。
```

已选好风格时，附上参考照，任选一条发送即可。当前会话需要有生图工具才能直接出图，否则技能会提供可复制的提示词。

**个人写真**

```text
使用 $ai-christmas-photo，选 03 丝绒圣诞红。保留我的五官和发型，生成 6 张 4:5 的时尚杂志写真，每张单独出图。
```

**情侣组照**

```text
使用 $ai-christmas-photo，选 02 雪夜街灯。图一的人撑伞，图二的人戴红围巾。分别拍伞下对视、雪中散步和回头微笑，共 3 张。
```

**宠物头像**

```text
使用 $ai-christmas-photo，选 09 姜饼童话。把照片里的猫做成羊毛毡玩偶，保留毛色和花纹，生成一张适合圆形裁切的 1:1 头像。
```

## ChatGPT 使用方法

GitHub 仓库公开后，任何人都能查看源码。要在 ChatGPT 中通过 `@` 调用，需先在当前账号中启用该技能。本地 Codex 安装不会自动同步到 ChatGPT。

- **已经安装**：在新对话中输入 `@`，搜索并选中「圣诞照相馆」，再附上照片，发送下面的拍摄要求。上方 Codex 示例也适用，选好技能后省略 `使用 $ai-christmas-photo` 即可。
- **尚未安装**：如果当前环境支持从 GitHub 安装个人技能，可以尝试发送下方安装请求。确认技能已出现在列表中，再用 `@` 选择。若当前环境不支持安装，可以使用 [Codex](#codex-安装与调用)，或直接将[风格与动作](ai-christmas-photo/references/styles.md)中的场景描述和拍摄要求一起发给支持生图的对话。

**ChatGPT 安装请求（仅限支持该功能的环境）**

```text
请从 https://github.com/Lyn333/ai-christmas-photo-skill/tree/main/ai-christmas-photo 安装个人技能 ai-christmas-photo，并确认安装结果。
```

**选中技能后，附上照片试拍**

```text
选 01 树下暖金，做一张 4:5 竖版写真。保留眼镜和发型，穿米白毛衣，正在给圣诞树挂红色玻璃球。
```

**没有照片也可以试拍**

```text
选 09 姜饼童话。生成一张 9:16 手机壁纸。主角是一只左耳黑、右耳白的虚构小兔，围着红围巾。上方留出时钟位置。
```

## 从源码安装到 Codex

在 GitHub 点击 **Code → Download ZIP**，解压后找到包含本说明和 index.html 的目录。将里面完整的 ai-christmas-photo 文件夹复制到用户技能目录。已有同名技能时先备份或移走旧版本。

在项目根目录执行以下命令。

### Windows PowerShell

```powershell
$dest = Join-Path $HOME ".codex/skills"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
if (Test-Path (Join-Path $dest "ai-christmas-photo")) { throw "已有同名目录，请先备份并移走旧版本" }
Copy-Item -Recurse -Path .\ai-christmas-photo -Destination $dest
```

### macOS 或 Linux

```bash
mkdir -p ~/.codex/skills
test ! -e ~/.codex/skills/ai-christmas-photo && cp -R ./ai-christmas-photo ~/.codex/skills/
```

开启新对话，输入 `使用 $ai-christmas-photo 展示九种圣诞风格`。

如果看不到菜单，检查安装路径是否为 `~/.codex/skills/ai-christmas-photo/SKILL.md`。本地安装与 ChatGPT 账号中的技能分开管理。

## 使用选片册

1. 保留解压后的目录结构，用浏览器打开 [index.html](index.html)。单独下载这个文件会缺少样片。
2. 点击风格，选择主角、素材、画幅和张数。可选 1、3、6 或 9 张。把想保留的细节填入补充要求。
3. 点击「复制拍摄指令」，粘贴到已启用该技能的对话。在 Codex 中使用时，把指令里的 `@ai-christmas-photo` 换成 `$ai-christmas-photo`。若浏览器限制剪贴板，可点「预览指令」手动复制。使用本人或宠物照片时，在对话中附图。
4. 直接出图需要当前对话提供生图工具。选择即梦、豆包、Nano Banana 或 Midjourney 时，技能会编写逐张提示词，需自行在对应平台使用。选片册在本地运行，不上传照片，也不调用付费接口。

## 常见拍摄需求

| 用途 | 可直接复制的要求 |
|---|---|
| 情侣组照 | 02，图一的人在左侧撑伞，图二的人在右侧。拍 3 张独立照片，依次拍伞下对视、过街全景和雪花特写。 |
| 宠物头像 | 06，只拍参考图中的猫，1:1，保留左耳缺口和白爪，耳尖留在圆形裁切范围内。 |
| 家庭贺卡 | 05，按合照人数生成 3:2 横图，人物靠左，右侧留白供后期写祝福，不加文字。 |
| 仅提示词 | 请给我 08 的 6 条即梦提示词，分别写清动作、镜头和光线，不生图。 |
| 局部调整 | 只修改组照第 2 张，把围巾换成深红色，保持原构图和其余服饰。 |

多张参考照请写清楚谁是谁，以及哪些照片是同一人的不同角度。实际相似度、可用比例和出图数量受模型与参考图质量影响。请使用有权使用的照片，勿将私人原图、密钥或生成记录提交到仓库。

## 项目文件

- [技能入口](ai-christmas-photo/SKILL.md) 负责选风格、使用参考照及复拍。
- [风格与动作](ai-christmas-photo/references/styles.md) 收录九种风格与 54 个基础分镜。
- [分镜与平台](ai-christmas-photo/references/direction.md) 说明组照构图和提示词写法。
- [选片册](index.html) 包含交互界面与指令生成逻辑。


