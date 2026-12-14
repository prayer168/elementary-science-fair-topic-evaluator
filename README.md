# elementary-science-fair-topic-evaluator v1.0.0

**國小科展題目批次評估與視覺化儀表板 Skill**

以唯讀方式遞迴掃描資料夾中的 Markdown（`.md`）科展題目構想，自動抽取結構化欄位、歸類相似研究家族、進行多維度評分與風險扣分調整，並產出可離線閱讀的互動式 HTML 評估儀表板。

## 核心特色
- **唯讀保護**：絕不修改、搬移或覆蓋原始 Markdown；每次執行自動建立獨立時間戳資料夾 `results_YYYY-MM-DD_HHmmss/`
- **結構化盤點與抽取**：透過 `scripts/inventory_markdown.py` 建立盤點基準與 `topic_database.json`
- **相似研究家族歸群**：辨識完全重複、高度相似與可整合題目，維持排行榜家族多樣性
- **雙軌評分與風險調整**：分開計算「題目潛力（100 分）」與「前置作業完整度」，並列出具體風險扣分理由

## 目錄結構
```text
elementary-science-fair-topic-evaluator/
├── SKILL.md
├── README.md
├── VERSION
├── agents/
│   └── openai.yaml
├── assets/
│   └── inline_charts.js
├── references/
│   └── html-report-visualization.md
└── scripts/
    └── inventory_markdown.py
```

## 快速使用
對 Agent 說：
```text
使用 elementary-science-fair-topic-evaluator 批次評估這個資料夾裡的科展題目 Markdown 檔。
```
