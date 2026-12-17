# 圣诞照相馆 · AI Christmas Photo Skill

上传一张人物或宠物照片，选一个圣诞场景，生成头像、写真、壁纸或贺卡。也可以只写一句描述，创作虚构主角。

![九款圣诞写真样片，按从左到右、从上到下的顺序编号](ai-christmas-photo/assets/christmas.jpg)

| 第一列 | 第二列 | 第三列 |
|---|---|---|
| 01 树下暖金 | 02 雪夜街灯 | 03 丝绒圣诞红 |
| 04 北欧初雪 | 05 拆礼物的早晨 | 06 毛孩子合照 |
| 07 热可可市集 | 08 千禧闪光派对 | 09 姜饼童话 |

每种风格有 6 个基础分镜。样片用于选择氛围，主角和人数由你决定。比如 02 也能拍单人雪景，09 可以把家里的猫变成羊毛毡玩偶。

## 快速开始

如果你的 ChatGPT 已安装「圣诞照相馆」，在新对话中选中该 Skill，附上清晰的正脸照，发送下面这句话。

> 使用 @ai-christmas-photo，选 01 树下暖金，做一张 4:5 竖版写真。保留眼镜和发型，穿米白毛衣，正在给圣诞树挂红色玻璃球。

没有照片也可以试试下面的指令。

> 使用 @ai-christmas-photo，选 09 姜饼童话。生成一张 9:16 手机壁纸。主角是一只左耳黑、右耳白的虚构小兔，围着红围巾。上方留出时钟位置。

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

开启新对话，输入 `使用 $ai-christmas-photo 展示九种圣诞风格`。如果看不到菜单，检查安装路径是否为 `~/.codex/skills/ai-christmas-photo/SKILL.md`。本地安装与 ChatGPT 账号中的技能分开管理。

## 使用选片册

1. 保留解压后的目录结构，用浏览器打开 [index.html](index.html)。单独下载这个文件会缺少样片。
2. 点击风格，选择主角、素材、画幅和张数。可选 1、3、6 或 9 张。把想保留的细节填入补充要求。
3. 点击「复制拍摄指令」，粘贴到已启用该技能的对话。若浏览器限制剪贴板，可点「预览指令」手动复制。使用本人或宠物照片时，在对话中附图。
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

工作流灵感来自 [wenyachen/ai-wedding-photo-skill](https://github.com/wenyachen/ai-wedding-photo-skill)。本项目的圣诞样片由 AI 生成。
