# zui_translator —— 翻译核心的云编译仓库

只包含"翻译 + 语言检测 + HTML 翻译 + 语言包安装/删除"这一块（不含 OCR、朗读、PDF、词典）。
编出两个文件给你的软件用：

| 平台 | 产物 | 放哪里 |
|---|---|---|
| 安卓 arm64 | `libzui_translator.so` + `libc++_shared.so` | `ZUI.Android` 的 arm64-v8a 原生库（两个都要） |
| Windows x64 | `zui_translator.dll` | `ZUI.Desktop` 输出目录 |

## 使用步骤
1. 新建一个 GitHub 仓库（只放这个文件夹的内容，你的软件代码不用上传）。
2. 推送后到 Actions 页面运行 `build-native`（也可以手动点 Run workflow）。
3. 任务各自独立：`android-arm64`，以及 Windows 的 `windows-xwin`、`windows-native`（各有 static / dynamic 两个版本）。
   Windows 是同一个目标的几种编译方式，优先用 **static**（不需要用户装 VC++ 运行库），
   static 编不过时先用 dynamic 的 dll 测功能。日志里有 "查看 dll 依赖" 一步，列出 dll 依赖了哪些系统库。
4. 全部跑完后（不管成功失败），到本次运行页面最下方的 Artifacts 里下载 **final-log**，
   里面的 `final-log.txt` 汇总了每个任务的状态、工具版本、dll 依赖、报错行和日志结尾，直接发给我即可。
5. `csharp/翻译原生.cs` 放进你的项目；语言目录文件 `index_v7.json` 从安卓翻译应用的
   `app/src/main/assets/` 里取，作为你软件的内置资源。

## 安卓项目里加载原生库（示例，csproj 里）
```xml
<ItemGroup>
  <AndroidNativeLibrary Include="native\arm64-v8a\libzui_translator.so" />
  <AndroidNativeLibrary Include="native\arm64-v8a\libc++_shared.so" />
</ItemGroup>
```
