# Graphviz (`.dot`) 流程图编写与编译用法说明

本文档记录 `documents\理论分析\` 目录中保存全链路流程图所使用的 Graphviz DOT 语法约定、配色规范、防重叠技巧及本地编译方法，便于后续补充或修改流程图时保持风格一致。

---

## 1. 目录内流程图清单

| 阶段 | DOT 源码 | 矢量图 | 位图 |
|---|---|---|---|
| 总览 (Big Picture) | [save_flow_00_big_picture.dot](save_flow_00_big_picture.dot) | [save_flow_00_big_picture.svg](save_flow_00_big_picture.svg) | [save_flow_00_big_picture.png](save_flow_00_big_picture.png) |
| 子过程 1：UI 入口与预检 | [save_flow_01_ui_preflight.dot](save_flow_01_ui_preflight.dot) | [save_flow_01_ui_preflight.svg](save_flow_01_ui_preflight.svg) | [save_flow_01_ui_preflight.png](save_flow_01_ui_preflight.png) |
| 子过程 2：原子事务保存 | [save_flow_02_transactional_save.dot](save_flow_02_transactional_save.dot) | [save_flow_02_transactional_save.svg](save_flow_02_transactional_save.svg) | [save_flow_02_transactional_save.png](save_flow_02_transactional_save.png) |
| 子过程 3：控制流编译管线 | [save_flow_03_control_flow_compile.dot](save_flow_03_control_flow_compile.dot) | [save_flow_03_control_flow_compile.svg](save_flow_03_control_flow_compile.svg) | [save_flow_03_control_flow_compile.png](save_flow_03_control_flow_compile.png) |
| 子过程 4：投影写出与提交同步 | [save_flow_04_projection_and_commit.dot](save_flow_04_projection_and_commit.dot) | [save_flow_04_projection_and_commit.svg](save_flow_04_projection_and_commit.svg) | [save_flow_04_projection_and_commit.png](save_flow_04_projection_and_commit.png) |

---

## 2. 编译命令（Windows PowerShell）

环境要求：已安装 Graphviz，且 `dot` 在 `PATH` 中（当前验证版本为 `dot - graphviz version 16.1.2`）。

### 2.1 编译单个文件

```powershell
# 生成无损矢量图（推荐用于网页/文档缩放查看）
dot -Tsvg documents/理论分析/save_flow_00_big_picture.dot -o documents/理论分析/save_flow_00_big_picture.svg

# 生成高清 PNG 位图（150 DPI，适合直接预览与评审）
dot -Tpng -Gdpi=150 documents/理论分析/save_flow_00_big_picture.dot -o documents/理论分析/save_flow_00_big_picture.png
```

如需要 PDF，可将 `-Tsvg` 替换为 `-Tpdf`；若图较大导致 PNG 分辨率过高或过低，可调整 `-Gdpi=120` 或 `-Gdpi=200`。

### 2.2 批量编译目录下全部 `save_flow_*.dot`

```powershell
Get-ChildItem "documents/理论分析/save_flow_*.dot" | ForEach-Object {
    $base = [System.IO.Path]::ChangeExtension($_.FullName, $null)
    dot -Tsvg $_.FullName -o "${base}svg"
    if ($LASTEXITCODE -ne 0) { throw "svg failed: $($_.Name)" }
    dot -Tpng -Gdpi=150 $_.FullName -o "${base}png"
    if ($LASTEXITCODE -ne 0) { throw "png failed: $($_.Name)" }
}
```

---

## 3. 本系列流程图使用的 DOT 语法规范

### 3.1 图级全局属性 (`graph [...]`)

```dot
digraph ExampleFlow {
    graph [
        label="主标题\n副标题说明"
        labelloc=t                 // 标题置于图表顶部 (top)
        fontsize=16
        fontname="Microsoft YaHei" // Windows 下必须指定中文字体，避免中文方块乱码
        rankdir=TB                 // 从上到下布局 (Top -> Bottom)；横向可用 LR
        splines=true               // 使用平滑曲线；避免 ortho 模式下边标签位置错乱
        nodesep=0.50               // 同层节点最小水平间距（英寸）
        ranksep=0.45               // 相邻层级最小垂直间距（英寸）
        bgcolor="white"
    ];
```

### 3.2 节点默认样式与形状语义 (`node [...]`)

```dot
    node [
        fontname="Microsoft YaHei"
        fontsize=10
        shape=box
        style="rounded,filled"
        fillcolor="#F5F7FA"
        color="#607D8B"
        margin="0.14,0.08"
    ];
```

本系列图采用统一的**形状 + 颜色**语义约定：

| 节点类型 | 形状与样式 | 配色 (`fillcolor` / `color`) | 用途 |
|---|---|---|---|
| 起点 / 成功终点 | `shape=ellipse` | 蓝 `#E3F2FD`/`#1565C0` 或 绿 `#C8E6C9`/`#1B5E20` | 入口函数、成功返回/弹窗 |
| 失败 / 中止终点 | `shape=ellipse` | 红 `#FFEBEE` / `#C62828` | 校验失败、异常中止、未写盘返回 |
| 条件判断 / 分支 | `shape=diamond, style=filled` | 琥珀 `#FFF8E1` / `#F57F17` | `if` 条件、预检开关、循环判断 |
| UI / ViewModel 步骤 | `shape=box, style="rounded,filled"` | 浅蓝 `#E3F2FD` / `#1565C0` | UI 入口、副本创建、状态同步 |
| 编译 / 核心算法 | `shape=box, style="rounded,filled"` | 浅紫 `#EDE7F6` / `#4527A0` 或 `#D1C4E9` | 控制流编译 Stage、计划应用、降级 |
| 临时投影 / 校验步骤 | `shape=box, style="rounded,filled"` | 青蓝 `#E1F5FE` / `#0277BD` | 草稿备份、写 `.tmp`、五重回读核验 |
| 磁盘提交 / 成功步骤 | `shape=box, style="rounded,filled"` | 浅绿 `#E8F5E9` / `#2E7D32` | `File.Move`、`File.Replace`、完成回调 |

### 3.3 子图分组 (`subgraph cluster_*`)

在 Graphviz 中，**子图名称必须以 `cluster_` 开头**，才会渲染出外框与标题背景：

```dot
    subgraph cluster_tx_save {
        label="3. 原子事务保存服务 (TransactionalConfigSaveService.Save)";
        style="rounded,dashed";
        color="#4527A0";
        bgcolor="#F9F7FD";

        tx_clone_val [label="..."];
        tx_compile [label="..."];
    }
```

### 3.4 连线、多行标签与端口锚点 (`edge [...]`)

```dot
    edge [
        fontname="Microsoft YaHei"
        fontsize=9
        color="#455A64"
    ];

    // 1. 常规连线与分支标签（长标签用 \n 换行，避免相邻分支文字碰撞）
    s7_branch -> s7_move [label="requireNewFile\n或 !File.Exists"];
    s7_branch -> s7_replace [label="File.Exists\n&& !requireNewFile"];

    // 2. 虚线表示异常/回退/失败跳转
    v1:e -> abort_tmp [style=dashed, label="失败"];

    // 3. 端口锚点 (:n, :s, :e, :w) 控制出/入方向，防止长回退线穿过中间节点
    s5_write:e -> ret_fail:e [style=dashed, label="异常"];
```

---

## 4. 常见排版问题与修正经验

1. **中文显示为方框或字体回退**：必须在 `graph`、`node`、`edge` 三处分别声明 `fontname="Microsoft YaHei"`（仅在 `graph` 声明不会自动继承到节点和边标签）。
2. **`splines=ortho` 下边标签丢失或警告**：`dot` 对正交折线（`ortho`）的 `label` 支持较弱，容易产生位置漂移或警告；改用 `splines=true`（默认样条曲线）配合足够的 `nodesep`（`0.50`–`0.60`）即可获得稳定、无遮挡的标签位置。
3. **多条异常边穿过主流程框**：当多个中间步骤都指向同一个失败终点时，默认路由可能横穿下方节点。统一给异常出边加上 `:e`（右侧出）和终点 `:e`（右侧入），即可将异常通道规整到图右侧。
4. **双分支菱形下方标签重叠**：当 `shape=diamond` 的两个出边标签都较长时，通过 `\n` 换行并适当增大 `nodesep`（如 `0.60`）即可消除文字重叠。
5. **字符串转义**：节点 `label` 中的双引号需转义为 `\"`（例如 `\"EditorData\"`），换行使用 `\n`；若需左对齐，可用 `\l` 代替 `\n` 作为行尾。
