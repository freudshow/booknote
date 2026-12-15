# TortoiseGitMerge 双击选词偏位修复记录

TortoiseGitMerge 2.19.3.0 的双击事件用固定列宽换算鼠标位置，点在 `12619` 左缘附近时，可能把前面的 `regNo` 标黑。修复让双击复用单击的字符定位逻辑。已把本机当前账户的默认文本对比切换到修正版，并通过 TortoiseGit 的实际对比入口验证。

## 复现和定位

- 本机运行的是 Windows x64 版 TortoiseGitMerge 2.19.3.0。复现时窗口 DPI 为 96，使用默认的 Consolas 10 磅字体，开启了自动换行。
- 用两份小型 JSON 构造双栏对比。两侧都有 `"regNo": 12619,`，并在后续行重复同一个数值，另外改动一行中文文本，使窗口有实际差异可显示。
- 在右栏双击第一个 `12619` 左缘附近。旧版在两侧标黑 `regNo`。左栏同一行和后续行的黑色背景可以直接用来判定程序选中了哪个词。

检查 `src/TortoiseMerge/BaseView.cpp` 后发现，`OnLButtonDown` 调用 `CalcColFromPoint`。这个函数按展开 Tab 后的文本测量字符的累计显示宽度，并定位到最近的插入位置。旧版 `OnLButtonDblClk` 将横坐标除以固定列宽，相当于向左取整到一个列位置。靠近词边界时，这两种算法可能返回不同的位置，双击处理随后根据错误的位置决定要标记的词。 [2.19.3.0 的 BaseView.cpp](https://gitlab.com/tortoisegit/tortoisegit/-/blob/REL_2.19.3.0_EXTERNAL/src/TortoiseMerge/BaseView.cpp)

## 源码修改

基于官方标签 `REL_2.19.3.0_EXTERNAL`，对应提交 `2e5ddca97a58c54778be6839e9a16e86e447b9ac`。修改集中在 `BaseView.cpp`。双击先用 `CalcColFromPoint` 定位，再由现有的 `CalculateCharIndex` 将显示列转换为字符索引。空行在测量结果为零时返回第 0 列，避免访问空的字符位置数组。

```diff
diff --git a/src/TortoiseMerge/BaseView.cpp b/src/TortoiseMerge/BaseView.cpp
--- a/src/TortoiseMerge/BaseView.cpp
+++ b/src/TortoiseMerge/BaseView.cpp
@@ -3319,7 +3319,7 @@ void CBaseView::OnLButtonDblClk(UINT nFlags, CPoint point)
 	{
 		POINT ptCaretPos;
 		ptCaretPos.y = nClickedLine;
-		ptCaretPos.x = CalculateCharIndex(ptCaretPos.y, m_nOffsetChar + (point.x - GetMarginWidth()) / GetCharWidth(), false);
+		ptCaretPos.x = CalculateCharIndex(ptCaretPos.y, CalcColFromPoint(point.x, nClickedLine), false);
 		SetCaretPosition(ptCaretPos);
 		ClearSelection();
 
@@ -3786,6 +3786,8 @@ int CBaseView::CalcColFromPoint(int xpos, int lineIndex)
 		SIZE size;
 		GetTextExtentExPoint(pDC->GetSafeHdc(), text, fit, INT_MAX, &fit, posBuffer.get(), &size);
 		ReleaseDC(pDC);
+		if (fit == 0)
+			return 0;
 		int lower = -1, upper = fit - 1;
 		int xcheck = xpos - GetMarginWidth() + m_nOffsetChar * GetCharWidth();
 		do
```

## 编译

1. 从官方仓库检出上述标签，准备 `apr`、`apr-util`、`tgit`、`zlib`、`libgit2`、`editorconfig`、`pcre2`、`simpleini` 和 `Detours` 的锁定版本。按文件名顺序将 `ext/libgit2-*.patch` 应用到 `ext/libgit2`。 [官方构建说明](https://gitlab.com/tortoisegit/tortoisegit/-/blob/REL_2.19.3.0_EXTERNAL/build.txt)
2. 使用 Visual Studio 2022 的 MSBuild、v143 x64 工具链和 Windows SDK 10.0.26100.0，编译 `src/TortoiseMerge/TortoiseMerge.vcxproj` 的 `Release | x64`，并将 `SolutionDir` 指向仓库下的 `src`。Ribbon 资源编译使用该 SDK 的 `x86\uicc.exe`。
3. 本机的 VS 2022 缺少 MFC。实际构建时，从微软安装目录的 VS 包清单取得对应版本的 MFC 头文件和 x64 库，校验下载包的 SHA-256 后解压到临时工具链目录。用 MSBuild 属性 `VCToolsInstallDir` 指向该目录，`MFC_KeyFile` 指向其中的 `atlmfc\lib\x64\mfcs140u.lib`。为资源编译显式加入 `atlmfc\include`，解决了 `gitdll.rc` 找不到 `afxres.h` 的问题。
4. 编译成功，输出为 `bin\Release64\bin\TortoiseGitMerge.exe`，文件版本为 `2.19.3.0`。

## 部署

将编译好的可执行文件放到 `%LOCALAPPDATA%\TortoiseGitMerge-Fix\bin`，同目录使用本机 2.19.3.0 安装附带的 `gitdll.dll`、`libgit2_tgit.dll` 和 `zlib1_tgit.dll`。通过当前用户的 `HKCU\Software\TortoiseGit` 注册表项配置 `Diff` 字符串值，避开了替换 `Program Files` 下文件所需的管理员权限。以下是配置模板，其中可执行文件路径写入时已展开成绝对路径。

```text
"%LOCALAPPDATA%\TortoiseGitMerge-Fix\bin\TortoiseGitMerge.exe" /base:%base /mine:%mine /basename:%bname /minename:%yname /basereflectedname:%bpath /minereflectedname:%ypath
```

这个设置用于默认文本对比。TortoiseGit 优先使用已有的文件名或扩展名专用对比工具。已打开的旧窗口需要关闭后，从原入口重新打开对比。若要恢复内置版本，在 **TortoiseGit 设置 → Diff Viewer** 选择 **TortoiseGitMerge**。 [对比工具选择逻辑](https://gitlab.com/tortoisegit/tortoisegit/-/blob/REL_2.19.3.0_EXTERNAL/src/TortoiseProc/AppUtils.cpp#L430)

## 验证结果

在独立测试窗口中，通过原版 `TortoiseGitProc.exe /command:diff` 打开带空格的测试文件路径，核对它启动的是用户目录里的修正版。向右栏发送双击事件，检查左栏相同词的背景色。

| 操作 | 结果 |
| --- | --- |
| 旧版双击 `12619` 左缘附近 | 标黑 `regNo`，复现偏位 |
| 修正版在相同坐标双击 | 标黑 `12619` |
| 修正版双击首位数字或中间数字 | 标黑完整的 `12619` |
| 修正版双击中文前缀后面的数字 | 标黑完整的 `12619` |
| 修正版双击空行 | 窗口正常响应，未标记词 |
