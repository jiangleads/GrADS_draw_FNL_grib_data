# GrADS_draw_FNL_grib_data

<!-- local-audit:2026-12-20:start -->

## 仓库说明与审计记录

### 用途

Windows 环境下生成 FNL/CFSR GRIB 的 GrADS 控制文件和索引，并通过批处理调用绘图流程。

### 主要入口

- `CTL_solution/autogrib2ctl_perl.bat`、`CTL_solution/g2ctl.pl`、`draw figs/FNL2Graph4grads20.bat`。
- Windows 批处理、Perl、GrADS 以及 wgrib/wgrib2；实例脚本含本机盘符路径。

### 已核对的范围

- 基准提交：`6edabbf2a7cf`。已清点文件与可用入口，未发现适用的可执行代码语法检查。
- 执行的是只读静态检查，不是集成测试；未执行此仓库的脚本、联网下载或科研计算。

### 发现与限制

- 在上述覆盖范围内，未确认新的失败项；不等于代码可运行或算法正确。

**依赖或待复核**
- `draw figs/FNL2Graph4grads20.bat:7`：依赖固定 Windows 盘符和工作目录；换机器先改路径再测试。

### 建议的下一步

先用一份 GRIB 验证 `.ctl`、索引和要素时间；验证前不要信任或直接启动仓库内附的旧二进制。

<!-- local-audit:2026-12-20:end -->
