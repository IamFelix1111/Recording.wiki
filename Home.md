# Recording

<img src="https://raw.githubusercontent.com/IamFelix1111/Recording/master/icon.svg" width="128" height="128" style="float: right" alt="Recording icon"/>

零外部依赖的 Windows 屏幕录制工具，仅使用系统原生 API（DXGI / GDI / Media Foundation / Win32），
原生 Win32 图形界面 + 系统托盘。构建产物为**单文件 exe**（运行库全部静态链接，无需任何 DLL）。

## 特性

- **采集**：优先 DXGI Desktop Duplication（GPU 高效路径），不可用时自动回退 GDI BitBlt；可强制 GDI
- **编码**：Media Foundation H.264 → MP4（硬件编码可用时自动启用）
- **鼠标指针**：合成到画面中（DXGI 路径为逐像素 alpha 混合，GDI 路径用 DrawIconEx），可关闭
- **多显示器**：选择单个显示器，或录制整个虚拟桌面（GDI 后端）
- **录制边框**：录制时在采集区域四周显示红色边框（暂停变黄），置顶且鼠标穿透，
  通过 `WDA_EXCLUDEFROMCAPTURE` 排除捕获——边框不会录进视频（Windows 10 2004+）
- **实时统计**：信息栏四列（状态/时长/fps/大小，MiB 与资源管理器一致）实时更新，标题栏同步显示
  `(录制中) 屏幕录制 00:00:21 31.0 fps`；暂停及结束后显示平均帧率
- **状态图标**：标题栏/任务栏图标随状态变色（就绪绿、录制红、暂停黄、准备中与保存中蓝），
  图标为程序化预生成缓存（SDF + 超采样抗锯齿），切换零开销；录制中任务栏按钮显示带灰色细环的
  红点角标并以约 2.4s 周期闪烁（红↔暗红，无渐变）
- **系统托盘**：准备/录制/暂停/保存期间常驻——左键单击暂停/继续、双击显示界面、
  中键停止、右键菜单（显示界面/暂停继续/停止）；托盘图标随状态变色并同步闪烁；
  期间关闭主窗口为隐藏（不退出），停止后自动弹出并激活主窗口
- **瞬态抑制**：准备/保存短于 10ms 时不做任何状态视觉变更（按钮/圆点/图标/托盘/标题均不切换）
- **路径模板**：输出路径支持已知文件夹令牌 `CAPTURES`（默认，捕获文件夹）、`VIDEOS`、`PICTURES`、
  `SCREENSHOTS`，以及逐个日期时间令牌 `YYYY`/`YY`/`MM`/`DD`/`HH`/`MM`/`SS`（第一个 MM 为月、
  紧跟 HH 的 MM 为分钟），保存时刻展开为实际路径
- **设置记忆**：输出目录、显示器、帧率、码率、鼠标、后端等选项持久化，任何更改立即保存，重启自动恢复
- **自动建目录**：输出目录不存在时自动创建
- **界面语言**：内置中文/英文双语资源，自动跟随系统 UI 语言（翻译只需改 `gui.rc` 字符串表）

## 文档

- [[构建]] — 依赖、CLion/命令行构建、CI 自动 Release
- [[用法]] — 界面操作、托盘控制、输出路径模板
- [[结构]] — 源码模块地图
- [[实现说明]] — 帧率控制、统计、后台初始化等细节
- [ARCHITECTURE.md](https://github.com/IamFelix1111/Recording/blob/master/ARCHITECTURE.md) — 详细架构（模块地图、数据流、GUI 状态机、线程模型）
- [Fixed Bugs&Todos.md](https://github.com/IamFelix1111/Recording/blob/master/Fixed%20Bugs%26Todos.md) — 历史问题与实现记录

## 链接

- [项目主页](https://iamfelix1111.github.io/Recording) — 功能介绍（多语言）
- [Releases 下载](https://github.com/IamFelix1111/Recording/releases) — `Recording-<tag>-win64.zip`
- [Issues](https://github.com/IamFelix1111/Recording/issues) — 问题与建议

## 许可证

[GNU General Public License v3.0](https://github.com/IamFelix1111/Recording/blob/master/LICENSE)
