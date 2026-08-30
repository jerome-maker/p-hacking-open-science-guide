# 研究生學術研究指南：拆解 $`p`$-hacking 與實踐開放科學規範

一份給研究生的互動式方法學教材，說明 $`p`$-hacking 如何在沒有任何造假意圖的情況下製造假陽性，以及開放科學工作流程如何防範它。

**線上閱讀：** https://jerome-maker.github.io/p-hacking-open-science-guide/

## 內容

| 章節 | 主題 |
| --- | --- |
| 1 | 什麼是 $`p`$-hacking：FWER 假陽性膨脹的數學推導 |
| 2 | 研究者自由度（Researcher Degrees of Freedom）五大常見形態 |
| 3 | 可重現性危機：四大學門重複驗證成功率 |
| 4 | 互動模擬器：即時生成常態雜訊，親手製造假顯著 |
| 5 | 開放科學五大防禦規範 |
| 6 | 論文提交前自我檢核表 |
| 附錄 | 效應值、統計檢定力、Bonferroni 與 Benjamini-Hochberg 技術解析 |

## 互動模擬器的運作方式

模擬器並非直接抽取 $`p`$ 值，而是每次實驗都以 Box–Muller 法即時生成標準常態亂數作為原始資料（真實效應恰為零），再以單樣本雙尾 $`z`$ 檢定（已知 $`\sigma = 1`$）計算 $`p`$ 值。因此中途窺視所產生的多次分析彼此相關（後期樣本包含早期樣本），呈現的是**真實的序列檢定膨脹率**，而非 $`1-(1-\alpha)^k`$ 的獨立檢定上界。

以 20 萬次模擬驗證的結果：

| 設定 | 模擬假陽性率 | 理論值 |
| --- | --- | --- |
| 1 個依變數，1 次分析 | 4.94% | 5.0%（名目 $`\alpha`$） |
| 1 個依變數，2 次分析 | 8.15% | 8.3%（Armitage et al. 1969） |
| 1 個依變數，4 次分析 | 12.56% | 12.6%（Armitage et al. 1969） |
| 10 個依變數，1 次分析 | 40.09% | 40.1%（$`1-0.95^{10}`$） |

## 資料來源

- Open Science Collaboration (2015). Estimating the reproducibility of psychological science. *Science*, 349(6251). — 心理學，N=100，重現率 36%
- Errington et al. (2021). Reproducibility Project: Cancer Biology. *eLife*. — 癌症生物學，重現率約 46%
- Camerer et al. (2016). Evaluating replicability of laboratory experiments in economics. *Science*. — 實驗經濟學，N=18，重現率 61%
- Camerer et al. (2018). Evaluating the replicability of social science experiments in *Nature* and *Science*. *Nature Human Behaviour*. — N=21，重現率 62%
- Simmons, Nelson & Simonsohn (2011). False-Positive Psychology. *Psychological Science*.
- Benjamini & Hochberg (1995). Controlling the false discovery rate. *JRSS-B*.

## 技術

單一 HTML 檔，無建置流程。使用 Tailwind CSS（CDN）、Chart.js、MathJax 3。

## 授權

CC BY 4.0
