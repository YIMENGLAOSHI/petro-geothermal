# petro-geothermal · 千界花园 P 系（石油替代 / Power-to-X）

> [!NOTE]
> **📌 仓库状态** · 🟡 建设中(building) · `Markdown` · 生成 2026-12-14 · **工程线**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

地热梯级利用/EGS 工程基准+选址判据

## 状态
- tier=2 · kind=能量 · state=building

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | 原实现 `tools/lcoh.py`（蒙特卡洛，固定种子，报 p10/p50/p90）与 `repro_independent.py`（Halton 低差异序列独立复算） |
| `data/` | 占位参数 `params.example.json` 与运行输出 / 独立复算输出 |
| `evidence/` | 五级证据记录（JSON，带可复算锚点） |
| `docs/` | 复用矩阵 |
| `templates/` | 能源化工域模板：预注册、对照设计、失效模式、数据纪律、阶段门评审 |

## 红线
未执行不得标 executed+；建仓/合并/发布需逐字授权。


## 复现命令

```bash
# 两个脚本都只依赖标准库、固定种子
python3 tools/lcoh.py
python3 tools/repro_independent.py
# 结果对照：evidence/PETRO-GEO-LCOH-0001.evidence.json（numerically_reproduced）
```

未在本机验证：无。
