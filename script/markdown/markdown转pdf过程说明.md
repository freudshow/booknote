# Markdown 转 PDF 操作记录

本次使用 Pandoc 和 XeLaTeX，将 `documents/Strategy/检测中心负载率调节.md` 转换为同目录下的 `检测中心负载率调节.pdf`。命令在仓库根目录的 PowerShell 中执行。

## 环境

- Pandoc 和 XeLaTeX 均已加入 `PATH`。
- 使用 Windows 自带的 `Microsoft YaHei` 字体；PDF 中嵌入了使用到的字体子集。
- 验证工具为 `pdfinfo`、`pdffonts`、`pdftotext` 和 `pdftoppm`。
- 临时文件放在仓库内的 `temp/pdf-loadrate-20261204/`。

## 转换命令

先创建临时目录并配置进程环境变量：

```powershell
New-Item -ItemType Directory -Force 'temp/pdf-loadrate-20261204' | Out-Null
$env:TEMP = (Resolve-Path 'temp/pdf-loadrate-20261204').Path
$env:TMP = $env:TEMP
$env:TEXMFVAR = $env:TEMP
$env:TEXMFCONFIG = $env:TEMP
```

本次使用 PDF 技能时，还在生成文件前执行了以下操作登记命令。该命令属于本次运行环境，普通转换不依赖它：

```powershell
node 'C:/Users/floyd/.codex/plugins/cache/openai-primary-runtime/pdf/26.1030.10813/skills/pdf/container_tools/mark_artifact_operation_started.mjs' --operation-kind create --expected-output-count 1 --output-format pdf
```

生成临时 Markdown 并转换：

```powershell
$source = Get-Content -Raw -Encoding UTF8 'documents/Strategy/检测中心负载率调节.md'
$source = ($source -replace '(?m)^    1\.  ', '1. ').Replace('\lt','<')
[System.IO.File]::WriteAllText(
    (Join-Path $env:TEMP 'source.md'),
    $source,
    (New-Object System.Text.UTF8Encoding $false)
)
pandoc (Join-Path $env:TEMP 'source.md') -f markdown `
    -o 'documents/Strategy/检测中心负载率调节.pdf' `
    --pdf-engine=xelatex `
    -V CJKmainfont='Microsoft YaHei' `
    -V geometry:margin=2.5cm `
    -V fontsize=11pt

powershell -NoProfile -Command "$d = [IO.Path]::GetFullPath('..\..\temp\pandoc-convert'); [IO.Directory]::CreateDirectory($d) | Out-Null; $env:TEMP = $d; $env:TMP = $d; $s = [IO.File]::ReadAllText((Join-Path (Get-Location) '检测中心负载率调节.md'), [Text.Encoding]::UTF8); $s = ($s -replace '(?m)^    1\.  ', '1. ').Replace('\lt','<'); $t = Join-Path $d 'source.md'; [IO.File]::WriteAllText($t, $s, (New-Object Text.UTF8Encoding $false)); pandoc $t -f markdown -o '检测中心负载率调节.pdf' --pdf-engine=xelatex -V CJKmainfont='Microsoft YaHei' -V geometry:margin=2.5cm -V fontsize=11pt"
```

临时预处理将四个空格缩进的编号行改为普通列表，避免 Pandoc 将充电功率条件识别为代码块；同时将公式中的 `\lt` 替换为 `<`，以便 XeLaTeX 正确处理。原 Markdown 文件未修改。首次尝试未替换 `\lt`，XeLaTeX 报 `Undefined control sequence`；加入替换后转换成功。

## 验证命令和结果

```powershell
pdfinfo 'documents/Strategy/检测中心负载率调节.pdf'
pdffonts 'documents/Strategy/检测中心负载率调节.pdf'
pdftotext -layout 'documents/Strategy/检测中心负载率调节.pdf' (Join-Path $env:TEMP 'extracted.txt')
pdftoppm -scale-to 1100 -png 'documents/Strategy/检测中心负载率调节.pdf' (Join-Path $env:TEMP 'page')
```

生成的 PDF 共两页；`pdffonts` 显示微软雅黑字体子集已嵌入。已检查两页渲染图，中文、公式和分页显示正常。本次 `pdftotext` 提取结果未正确保留中文，因此中文显示以页面渲染和嵌入字体检查为准。
