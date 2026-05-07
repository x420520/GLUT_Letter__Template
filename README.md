# GLUT Letter Template

这是一个为桂林理工大学信函场景整理的 LaTeX 模板。它适合用来制作申请信、推荐信、正式通知、对外联系信等文档。

模板已经包含学校风格的页眉、页脚、右侧联系信息、背景水印和示例正文。你可以直接修改 `main.tex`，替换收件人信息、称呼和正文内容，然后编译生成 PDF。

## 文件说明

- `main.tex` 是示例信函文件，也是主要编辑入口
- `GLUTletter.cls` 是模板类文件，控制页面布局、页眉、页脚和主题样式
- `glut_square.png` 是页眉中使用的图片
- `glut_background.png` 是页面水印图片
- `main.pdf` 是当前示例编译后的预览文件
- `Cambria*.ttf` 是随模板附带的字体文件

## 使用方法

1. 打开 `main.tex`
2. 修改发件信息、收件人信息和正文内容
3. 按需调整日期、电话、地址和网站
4. 使用 XeLaTeX 编译

```bash
xelatex main.tex
xelatex main.tex
```

建议编译两次，这样页码和总页数可以正确显示。

## 字体说明

模板中已经预留 Cambria 字体设置。默认情况下相关代码是注释状态。如果你想使用随模板提供的字体，可以在 `main.tex` 中启用对应的 `\setmainfont` 代码。

如果不启用该设置，LaTeX 会使用当前环境中的默认字体。

## 自定义建议

- 修改 `\Where` 可以调整学校或部门名称
- 修改 `\Address`、`\ZipCode`、`\TEL`、`\FAX` 和 `\URL` 可以调整右侧联系信息
- 修改 `\school` 可以调整页脚信息
- 如果不需要水印，可以移除或注释 `\GLUTWatermark`

## 预览

你可以先查看 `main.pdf`，了解模板的默认效果。

## Star

如果这个模板对你有帮助，欢迎在 GitHub 上点一个 Star。您的支持可以让更多人看到并使用这个模板。
