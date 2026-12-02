# 经典书籍 · 成人绘本书架

五本值得一生重读的经典，做成了"给成年人看的绘本"：大幅水彩插图、竖排翻页式排版、金句与核心思想提炼。

## 在线阅览

发布到 GitHub Pages 后，访问 `https://<你的用户名>.github.io/<仓库名>/` 即可。

| 书籍 | 作者 | 年份 | 页面 |
|---|---|---|---|
| 小王子 | 圣埃克苏佩里 | 1943 | `books/little-prince/` |
| 活着 | 余华 | 1993 | `books/to-live/` |
| 百年孤独 | 马尔克斯 | 1967 | `books/one-hundred-years/` |
| 月亮与六便士 | 毛姆 | 1919 | `books/moon-and-sixpence/` |
| 瓦尔登湖 | 梭罗 | 1854 | `books/walden/` |

## 页面结构

每本书统一为 8 个"页"：

1. 封面（书名 + 点题金句）
2. 这本书是什么（背景、体裁、地位）
3. 作者生平与创作缘起
4. 故事主线 / 结构脉络
5. 六个核心思想（卡片式）
6. 角色谱 / 家族谱
7. 五段中英对照金句
8. 当代意义 + 结尾页

## 技术说明

- 纯静态 HTML + CSS，无框架、无外部依赖，离线可开
- 图片已压缩为渐进式 JPG（1500px 宽），全站约 6MB
- 根目录 `.nojekyll` 用于关闭 GitHub Pages 的 Jekyll 处理
- 每本书使用独立配色主题（CSS 变量）

## 本地预览

直接用浏览器打开根目录 `index.html` 即可，或在目录下执行：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000

## 发布到 GitHub Pages

```bash
# 在 GitHub 上新建空仓库（不要勾选 README），然后：
git remote add origin https://github.com/<用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

推送后在仓库 **Settings → Pages** 中把 Source 设为 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存后约 1 分钟生效。

## 版权说明

插图为 AI 生成，文字为书籍要点整理与摘引，仅供学习交流；书籍原文版权归原作者与出版方所有。
