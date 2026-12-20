---
layout: post
title: "詞彙豐富了，思想卻更貧瘠了"
date: 2026-12-19
permalink: /journal-2026-12-19.html
---

研究日誌

Kong, Lai, Piao & Evans (2026), *Multi-large language model systems exhibit robust semantic collapse*, Nature Machine Intelligence, 2026-12-01. DOI: 10.1038/s42256-026-01345-2 · [arXiv:2605.17193](https://arxiv.org/abs/2605.17193)

## 1. 現象：

<figure>
<svg viewBox="0 0 760 300" width="100%" role="img" aria-label="示意圖：累積詞彙持續上升，語意距離貼近起點">
<line x1="70" y1="260" x2="720" y2="260" stroke="#888"/><line x1="70" y1="260" x2="70" y2="30" stroke="#888"/>
<path d="M70,255 C220,190 420,110 710,55" fill="none" stroke="#2a6f4e" stroke-width="3"/>
<path d="M70,255 C180,205 300,225 710,218" fill="none" stroke="#b03a2e" stroke-width="3"/>
<text x="520" y="45" fill="#2a6f4e" font-size="16">累積不同詞：一直增加</text>
<text x="430" y="205" fill="#b03a2e" font-size="16">離開頭的語意距離：很快貼平</text>
<text x="640" y="285" font-size="13" fill="#777">輪次 →</text>
<text x="15" y="45" font-size="13" fill="#777">多樣性</text>
</svg>
<figcaption>圖 1（示意，非論文數據重繪）：詞彙尺與語意尺方向相反。實際數字見下表與附錄。</figcaption>
</figure>

| 指標 | 結果 | 讀法 |
| --- | --- | --- |
| 累積詞彙 | 隨輪次單調增加 | 新詞一直出現，表面沒有停滯 |
| Within-run 語意距離 | 最後 500 輪 vs 前 10 輪，平均 cosine distance = **0.192**（SD 0.056，95% CI [0.165, 0.220]，15 runs） | 聊了幾百輪，語意上離出發點不遠 |
| Normalized Vendi Score | 早→晚 Δ = **−0.020**（95% CI [−0.038, −0.003]） | 同等 token 量下，語意覆蓋的寬度與均勻度下降 |
| 人類對照（Reddit，topic + token 量配對） | within-run 語意多樣性比 LLM 高 Δ = **0.140**；Vendi 高 Δ = **0.313** | 人類聊久了真的漂得更遠；但對照不等同，見第 4 節 |


## 2. 方法拆解：零件常見，組合是作者的

## 3. 十三種介入：排除了什麼，沒排除什麼

## 4. 三個質疑，以及各自怎麼驗

## 5. 連到自己的研究

現象：詞彙 ↑、語意塌縮（閉環、無外部輸入）
├─ 機制假說（作者）：自迴歸回饋強化占優勢表徵 ── 相容，非證明
├─ 語言學補充（我的下一步）
│   ├─ 面子威脅梯度：挑戰前提是 FTA，模型被推向緩和／遮掩
│   ├─ 優選回應：同意是優選、不同意是非優選，序列結構獎勵收斂
│   └─ 話題轉換／前提挑戰：關鍵節點有沒有被翻轉、別人接不接得住
├─ 搬到 PTT 語料庫（homogenization）
│   ├─ 表面尺：詞頻、詞彙擴散、替代詞有沒有補上來
│   ├─ 底層尺：段落語意距離隨年份／版面怎麼變（多家 embedding）
│   ├─ 策略尺：每段標對話策略，看策略分布與語意距離的關係
│   └─ 替代解釋：不是萎縮，是使用者察覺 AI 感而主動排斥某些詞
└─ 連到 RSI：自我進化缺的不是更多資料，是有人指出關鍵節點


## 6. 留給之後的自己

## 附錄：查證對照（arXiv v3）
