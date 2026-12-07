# Develop Kit

一个清爽、零依赖的开发工具箱，目前已内置 JSON 格式化校验与 JSON/对象递归对比，已部署在 GitHub Pages。

**在线使用：** https://hlhygr.github.io/develop-kit/

没有注册、没有统计脚本、没有第三方请求。也可以下载后双击 `index.html` 本地使用。

![Develop Kit 界面预览](preview.png)

## 功能

通过顶部功能菜单可在 **JSON 格式化** 与 **JSON 对比** 两个工作台之间自由切换：

### 1. JSON 格式化
- **自动格式化**：输入或粘贴后 200ms 自动更新结果，手动“格式化”按钮和快捷键仍然可用。
- **格式化 / 压缩**：支持 2 空格、4 空格和 Tab 缩进，可一键压缩为一行。
- **精确校验**：自研严格 JSON 解析器，错误精确到行、列和字符位置，并给出中文修复提示。
- **大整数不丢失**：数字按原始文本保留，`900719925474099312345` 这种超过 JS 安全整数的值格式化后不会被改写。
- **重复键提醒**：保留所有重复键，同时提示重复位置，避免数据被静默覆盖。
- **树形浏览**：展开 / 折叠、搜索键和值、复制 JSONPath、大节点分页渲染。
- **键排序**：可按键名 A→Z 重排输出和结构视图。
- **结果操作**：复制、下载为 `.json`、格式化/压缩状态一目了然。
- **文件处理**：支持打开本地文件、拖拽导入、撤销清空；输入内容不会上传。

### 2. JSON / 对象递归对比
- **支持 JSON 与 JS 对象**：无 `eval` 自研解析器，兼容标准 JSON 与 JS 对象字面量（无引号键名、单引号、注释、尾随逗号、`undefined`、`NaN`、`Infinity` 等）。
- **深层递归对比**：递归对比任意层级的嵌套对象与数组，精确识别新增属性、缺失属性、值修改与类型变更。
- **双视图展示**：支持 **差异树**（可切换“仅看差异”、搜索、展开/折叠）与 **差异清单**（按新增/缺失/修改筛选、左右对照展示）。
- **源码定位与导出**：支持点击差异项直接定位到对象 A / B 对应行列、复制 JSONPath、一键复制结构化 JSON 差异报告。
- **灵活选项**：对象属性顺序不影响对比，支持“忽略数组顺序”、键排序、交换 A/B、拖拽单文件或双文件导入。

## 打开方式

在线访问：https://hlhygr.github.io/develop-kit/

也可以直接双击 `index.html`，无需安装依赖。

如果想用本地服务器：

```bash
cd develop-kit
python3 -m http.server 8080
# 打开 http://localhost:8080
```

也可以使用任意静态服务器，例如 `npx serve .`。

## 发布

站点由 [统一托管仓库](https://github.com/hlhygr/hlhygr.github.io) 的 `main` 分支提供服务。两个仓库在本地同级存放时，在本仓库根目录运行以下命令，将当前提交的运行文件导出至托管仓库的 `develop-kit/`：

```bash
git -C ../hlhygr.github.io pull --ff-only
git archive --prefix=develop-kit/ HEAD -- index.html styles.css json-core.js app.js favicon.svg | tar -x -C ../hlhygr.github.io
git -C ../hlhygr.github.io diff -- develop-kit/
```

核对文件后，在托管仓库提交并推送 `develop-kit/` 的变更，GitHub Pages 会自动发布。

## 快捷键

| 快捷键 | 功能 |
| --- | --- |
| `⌘ + Enter` / `Ctrl + Enter` | 格式化（格式化页）/ 立即对比（对比页） |
| `⌘ + Shift + M` / `Ctrl + Shift + M` | 压缩为一行（格式化页） |
| `⌘ + Shift + X` / `Ctrl + Shift + X` | 交换对象 A / B（对比页） |
| `⌘ + O` / `Ctrl + O` | 打开本地文件（格式化页） |
| `⌘ + S` / `Ctrl + S` | 下载当前结果（格式化页） |
| `Tab` | 在输入区插入两个空格 |

## 关于解析

- 严格遵循 JSON 语法：不支持注释、单引号字符串、尾随逗号。
- 数字不使用 `Number()` 转换，因此超大整数、指数写法（如 `1e400`）都会原样保留。
- 重复键属于合法 JSON，工具不会替你丢弃任何一个；格式化结果中会保留全部重复键并给出提醒。
- 出现语法错误时不会生成残缺结果，而是显示错误上下文和定位按钮。

## 目录结构

```text
develop-kit/
├── index.html      # 页面结构
├── styles.css      # 界面与主题
├── json-core.js    # 解析、序列化、递归对比、语法高亮（无 DOM 依赖）
├── app.js          # 交互、树视图、差异视图、文件读写
├── favicon.svg
└── README.md
```

## 隐私

页面没有分析工具、远程字体或第三方脚本。输入内容不会上传到任何服务器；主题、缩进和分栏宽度等偏好只写入本地 `localStorage`，不会保存 JSON 内容。

## 浏览器

面向现代浏览器（Chrome、Edge、Safari、Firefox）。建议使用较新版本以获得 `backdrop-filter`、`dvh` 和剪贴板 API 的完整体验；不支持时也会有可用的降级路径。
