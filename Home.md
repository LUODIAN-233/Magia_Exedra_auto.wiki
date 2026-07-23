# Magia Exedra 自动挂机 Wiki

本 Wiki 收录不适合放在 README 首页的技术资料。普通下载和使用步骤请返回[项目首页](https://github.com/LUODIAN-233/Magia_Exedra_auto)。

## 文档导航

- [源码运行与构建](源码运行与构建)
- [项目架构](项目架构)
- [模板包与分辨率](模板包与分辨率)
- [自动更新与发布](自动更新与发布)
- [开发约定](开发约定)

## 项目范围

- Windows x86-64 / AMD64
- 游戏窗口标题：`MadokaExedra`
- GUI：PySide6
- 识图：OpenCV `TM_SQDIFF_NORMED`
- 鼠标操作：PyAutoGUI
- 模板缩放：ImageMagick
- 当前模式：Link Raid、Crystalis

## 测试边界

仓库目前没有正式自动化测试套件或 CI。发布前会执行 Python 编译/导入、模板完整性、更新 ZIP、锁、安装器、AMD64 PE 和打包启动冒烟等无游戏检查。

识图效果、DPI 与坐标命中、Link Raid/Crystalis 完整流程仍需要真实游戏人工验证。
