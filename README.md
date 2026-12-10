# zen-pages

静态页面中转仓库：一个目录就是一个网页。

## 怎么用

1. 在仓库里建一个目录，名字就是网页名（只能用字母、数字、连字符），比如 `context`。
2. 把 HTML、Word、PPT、Markdown、PDF、图片等文件传进这个目录。
3. 5 分钟内自动部署，访问地址是 `https://<目录名>-zen.pages.dev`，比如 `https://context-zen.pages.dev`。

## 上传方法（在 GitHub 网页上操作）

- 新建文件：点 Add file → Create new file，在文件名框里写 `目录名/文件名`（比如 `context/index.html`），提交。
- 上传文件：点 Add file → Upload files，把文件拖进去，提交。
- 注意：空仓库没有 Add file 按钮，先建一个文件就有了；空目录传不上去，目录里必须有文件。

## 文件类型

- HTML：原样部署。
- Word（.docx）、PPT（.pptx）：自动转成能在浏览器里看的网页版，原文件也保留供下载。
- Markdown、PDF、纯文本、图片：能转的转，不能转的原样部署。
- 目录里没有 index.html 时，会用转换后的第一个页面或文件列表页做首页。

## 部署规则

每 5 分钟检查一次仓库，有变化的目录自动重新部署。
