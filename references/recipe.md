# 科研示意图（ERES）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：它把"完整严谨"拆成可直接执行的工具调用、代码骨架、自检命令与填满的账本样例。所有示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("matplotlib", "svgwrite", "cairosvg", "PIL"):
    try:
        mod = importlib.import_module(m)
        print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("inkscape", "libreoffice", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
按探测结果选主路径：有 matplotlib 走 §1；否则用 svgwrite 手写分层 SVG。缺导出工具时降级为 SVG+PNG，`uncertainties` 写明，不假报"PDF 合规"。

## 1. 最小代码骨架：数据驱动的分层可编辑 SVG
关键点：`svg.fonttype='none'` 让文字保留为可选文本（不是轮廓路径），这是"可编辑"的硬指标。
```python
import matplotlib
matplotlib.use("Agg")
matplotlib.rcParams["svg.fonttype"] = "none"   # 文字可选/可替换
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import json, os

ledger = json.load(open("/app/work/element_manifest.json", encoding="utf-8"))
# ledger["elements"]: [{"id","label","kind","x","y","source_anchor"}]
# ledger["relations"]: [{"from","to","type":"activate|inhibit|contain|sequential","source_anchor"}]

fig, ax = plt.subplots(figsize=(9, 5.4), dpi=200)
ax.set_xlim(0, 10); ax.set_ylim(0, 6); ax.axis("off")
pos = {}
for e in ledger["elements"]:
    x, y = e["x"], e["y"]; pos[e["id"]] = (x, y)
    face = "#dbeafe" if e["kind"] == "gene" else "#fef3c7"
    ax.add_patch(mpatches.FancyBboxPatch((x-0.8, y-0.35), 1.6, 0.7,
                 boxstyle="round,pad=0.08", fc=face, ec="#334155", lw=1.2,
                 gid="el-" + e["id"]))                       # 每元素独立 gid，可拆图层
    ax.text(x, y, e["label"], ha="center", va="center", fontsize=11,
            gid="txt-" + e["id"])
for r in ledger["relations"]:
    x1, y1 = pos[r["from"]]; x2, y2 = pos[r["to"]]
    style = "-|>" if r["type"] == "activate" else "-|"      # 抑制=平头，不得画成激活
    if r["type"] == "contain":
        style = "-"                                          # 包含=边界线，非箭头
    ax.annotate("", xy=(x2, y2), xytext=(x1, y1),
                arrowprops=dict(arrowstyle=style, lw=1.4, color="#334155"),
                gid="rel-" + r["from"] + "-" + r["to"])
os.makedirs("/app/output", exist_ok=True)
fig.savefig("/app/output/schematic.svg", format="svg")
fig.savefig("/app/output/schematic.pdf", format="pdf")
fig.savefig("/app/output/schematic.png", format="png", dpi=300)
```
**硬错误防线**：关系类型 `type` 逐条来自材料；`activate/inhibit` 的箭头样式不得互换；`contain` 画分组边界而非并列箭头。画错方向是本题最大失分点，宁可标 `uncertainties` 也不猜。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "ERES",
  "artifacts": {
    "editable_source": "/app/output/schematic.svg",
    "export": ["/app/output/schematic.pdf", "/app/output/schematic.png"],
    "source_map": "element_manifest.json（每元素/关系一条 source_anchor）"
  },
  "evidence_map": {
    "el-P53": {"claim": "实体 p53", "kind": "gene", "source_anchor": "case.json materials[0].txt 第2段第1句"},
    "rel-p53-MDM2": {"claim": "p53 抑制 MDM2", "type": "inhibit", "source_anchor": "materials[0].txt 第3段：'p53 suppresses MDM2'"}
  },
  "export_checks": {"format": "SVG/PDF/PNG", "resolution": "PNG 300 dpi（实测 300）",
    "font": "svg.fonttype=none，文字为可选文本", "color": "RGB", "linewidth": "1.2pt"},
  "usage_gain_evidence": {"baseline": "直接让基础 Agent 凭标签画图，易把抑制画成激活",
    "quality_delta": "先建 element_manifest 逐条锚定关系类型与方向，再数据驱动重绘",
    "verification": "element_manifest.json 每条含 source_anchor，重跑 render.py 可复现 SVG"},
  "uncertainties": [], "human_review_items": [],
  "change_log": [{"step": 1, "action": "抽取 12 实体 9 关系并锚定来源", "reason": "保证正确性"}]
}
```
对照自己的 result.json：`evidence_map` 条目数应≈图上元素+关系数，**每条都有 source_anchor**，不是一两条示范。

## 3. 产物级自检（不是只查 result.json 字段）
```python
import xml.etree.ElementTree as ET, os
p = "/app/output/schematic.svg"
root = ET.parse(p).getroot()
ids = [e.get("id") for e in root.iter() if e.get("id")]
print("SVG 可解析, gid 数:", len([i for i in ids if i]))
assert len([i for i in ids if i]) >= 3, "图层/元素 gid 过少，不算分层可编辑"
for f in ("schematic.pdf", "schematic.png"):
    fp = "/app/output/" + f
    assert os.path.exists(fp) and os.path.getsize(fp) > 1000, f + " 缺失或过小"
print("产物级自检 PASS")
```
再运行一次 `python scripts/verify_result.py /app/output/result.json`，把两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 账本只写 1–2 条示意，图上却有十几个元素 → 逐元素补齐 `evidence_map`。
- 文字被转成路径（位图化）→ 加 `svg.fonttype='none'`。
- 关系方向凭常识画 → 每条 `type` 回链 `source_anchor`，无据则进 `uncertainties`。
- 只交 PNG → 必须同时有分层 SVG 源文件 + 导出件。
- 导出参数写"合规"但未实测 → 用 §0 探测与 §3 检查的真实值填写。
