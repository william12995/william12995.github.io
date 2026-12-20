---
layout: post
title: "詞彙豐富了，思想卻更貧瘠了"
date: 2026-12-19
permalink: /journal-2026-12-19.html
---




研究日誌草稿 · 技術筆記型 · 尚未發布




Kong, Lai, Piao &amp; Evans (2026), <i>Multi-large language model systems exhibit robust semantic collapse</i>, Nature Machine Intelligence, 2026-12-01. DOI: 10.1038/s42256-026-01345-2 · <a href="https://arxiv.org/abs/2605.17193">arXiv:2605.17193</a>






## 1. 現象：兩把尺，方向相反



三個 LLM 在閉環裡互相對話，沒有外部輸入、不重新訓練、權重不動，跑 200 到 1,000 輪。量出來的結果分成兩邊：


<figure>
<svg viewBox="0 0 760 300" width="100%" role="img" aria-label="示意圖：累積詞彙持續上升，語意距離貼近起點">
<line x1="70" y1="260" x2="720" y2="260" stroke="#888"/><line x1="70" y1="260" x2="70" y2="30" stroke="#888"/>



<path d="M70,255 C180,205 300,225 710,218" fill="none" stroke="#b03a2e" stroke-width="3"/>
<text x="520" y="45" fill="#2a6f4e" font-size="16">累積不同詞：一直增加</text>
<text x="430" y="205" fill="#b03a2e" font-size="16">離開頭的語意距離：很快貼平</text>
<text x="640" y="285" font-size="13" fill="#777">輪次 →</text>
<text x="15" y="45" font-size="13" fill="#777">多樣性</text>
</svg>
<figcaption>圖 1（示意，非論文數據重繪）：詞彙尺與語意尺方向相反。實際數字見下表與附錄。</figcaption>
</figure>

<table>
<tr><th>指標</th><th>結果</th><th>讀法</th></tr>
<tr><td>累積詞彙</td><td>隨輪次單調增加</td><td>新詞一直出現，表面沒有停滯</td></tr>
<tr><td>Within-run 語意距離</td><td>最後 500 輪 vs 前 10 輪，平均 cosine distance = <b>0.192</b>（SD 0.056，95% CI [0.165, 0.220]，15 runs）</td><td>聊了幾百輪，語意上離出發點不遠</td></tr>
<tr><td>Normalized Vendi Score</td><td>早→晚 Δ = <b>−0.020</b>（95% CI [−0.038, −0.003]）</td><td>同等 token 量下，語意覆蓋的寬度與均勻度下降</td></tr>
<tr><td>人類對照（Reddit，topic + token 量配對）</td><td>within-run 語意多樣性比 LLM 高 Δ = <b>0.140</b>；Vendi 高 Δ = <b>0.313</b></td><td>人類聊久了真的漂得更遠；但對照不等同，見第 4 節</td></tr>
</table>

<blockquote>像在同一個社區裡換了很多路名。用詞的多樣性變多，但隱形空間裡的向量（還是其他東西）卻變更小。</blockquote>
<blockquote>讀這篇以前，我只知道可量 cosine similarity，但沒想到可以量不同段落的相似度。其實仔細想這方法很簡單，也很直觀。</blockquote>



## 2. 方法拆解：零件常見，組合是作者的

<p>每 10 輪切成一段，段落文字用 OpenAI text-embedding-3-large 轉成向量。四把尺量的是不同的事，不能互相替代：

<table>
<tr><th>尺</th><th>定義</th><th>量什麼</th><th>盲點</th></tr>
<tr><td>累積詞彙</td><td>|∪ U<sub>t</sub>|，至今出現過的不同 unigram 數</td><td>表面新詞還在不在來</td><td>只會上升；灌水容易（拉高溫度即可）</td></tr>
<tr><td>Within-run 語意多樣性</td><td>1 − cos(e<sub>t</sub>, e<sub>1</sub>)</td><td>軌跡離出發點多遠</td><td>錨點是開頭段落；開頭異常會污染全程</td></tr>
<tr><td>Divergence degree</td><td>1 − cos(e<sub>t</sub>, e<sub>t−1</sub>)</td><td>相鄰段落的步伐大小</td><td>步伐小不必然是收斂，也可能是穩定深入</td></tr>
<tr><td>Cross-run 語意多樣性</td><td>1 − 同時間點各 run 向量的平均 pairwise cosine similarity</td><td>不同 run 是否佔據不同語意區域</td><td>run 數少時估計噪音大</td></tr>
<tr><td>Vendi Score</td><td>段落內逐句 embedding 的 kernel 特徵值譜 → 有效覆蓋</td><td>一段之內語意的寬度與均勻度</td><td>受句長與切分方式影響</td></tr>
</table>


作者的貢獻不在工具，在切法：<b>兩把尺同時跑、量軌跡離出發點多遠、再看不同 run 是否收斂到同一帶</b>。UMAP 圖只是把高維向量壓成二維地圖看「擠不擠」，距離會失真，不能拿來量「多遠」；量化靠上面四把尺。




## 3. 十三種介入：排除了什麼，沒排除什麼

<table>
<tr><th>層</th><th>介入</th><th>結果</th><th>能排除的解釋</th></tr>
<tr><td>淺層（改設定）</td><td>溫度、輸出長度、多樣性解碼、記憶消融、反重複檢索、六種提示詞／人格</td><td>詞彙可被灌大，語意不回來。溫度 0→2：Phi-4 累積詞彙約 36 倍、GPT-4-mini 約 21 倍，within-run 語意多樣性反而 0.15→0.02、0.11→0.03</td><td>「只是參數沒調好」「只是提示詞害的」（部分）</td></tr>
<tr><td>深層（改模型／目標）</td><td>跨家族混搭、去審查版模型、附和方向 activation steering、GRPO 獎勵語意距離、改代理數量、AutoGen／AgentSociety 編排、外生擾動</td><td>Bonferroni 校正後，沒有任何介入可靠地提高 within-run 語意多樣性。RL 只提高 cross-run 距離，原因是各 run 退化成不同的重複無意義序列</td><td>「只是太附和」「只是安全對齊壓的」「獎勵給夠就好」</td></tr>
</table>


兩個失敗最有信息量。Activation steering 把附和（compliance bias）降了 58%，收斂不變——排除的是附和這條路，不是所有 steering 方向。RL 直接獎勵語意距離，模型學會各自重複無意義迴圈——距離變大，但不是探索。

<blockquote>選擇附和的方向是合理的沒錯，但不排除有其他向量可以 steering。我也不知道語意多樣性的向量該看什麼方向。只看語意距離的確容易變成雞同鴨講的分數最高，所以漏洞要補強，可能要找出上下文脈絡的關鍵節點有沒有被反轉？就像人類討論時會抓出重點進行辯論。</blockquote>


作者的推論措辭克制：收斂與自迴歸生成的內在性質<b>相容</b>（consistent with），不是證明。機制（自己的輸出變成下一步上下文、占優勢表徵被反覆強化）是候選解釋，注意力頭分析是相關性證據。




## 4. 三個質疑，以及各自怎麼驗

<table>
<tr><th>質疑</th><th>論文做了什麼</th><th>還剩什麼尾巴</th><th>可操作的驗法</th></tr>
<tr><td><b>起始提示框架</b>：沒有主題，總有起始提示吧？</td><td>預設提示是「無限空間、沒有限制、想做什麼就做什麼」的自由行動框架；另有六種替代提示／人格介入，換了仍收斂</td><td>所有提示都是英文、都是自由行動大框架；框架本身可能把對話推向存在主義式談話</td><td>換語言、換成有具體社會情境但無任務的框架，看收斂速度是否改變</td></tr>
<tr><td><b>Embedding 只用一家</b></td><td>全程用 text-embedding-3-large；另做盲測評審驗證尺與人類判斷的相關</td><td>盲測防「尺量的不是語意」，不防「這把尺有偏好」；多家 embedding 原理相似，也可能集體看不見同一種差異</td><td>兩者都做：多家 embedding 全量跑 + 抽樣盲測。中文語料還要先問：這把尺在什麼語言上長大的？</td></tr>
<tr><td><b>人類對照不等同</b></td><td>Reddit 討論串做 topic 與 token 量配對；另有自然訊息邊界與長度調整的敏感度分析，差距仍在</td><td>Reddit 有原 PO 開話題、有新人加入，模型是三個固定代理的閉環；差距方向可信，精確大小不可直接比</td><td>固定參與者數與進出規則的人類小組對照，或讓模型組也允許新代理加入</td></tr>
</table>
<blockquote>embedding 模型還要看各家的，但如果是我的話，可能會多用幾個不同的 embedding 模型，而不是盲測。</blockquote>



## 5. 連到自己的研究

<blockquote>這滿有趣的，因為我也有在做 language homogenization 的議題，但我們沒想到測量這種段落之間的重覆語意。其實這也是為啥謝老師要我們別只看文字表面，多看人類深度思考的痕跡（語焉不詳，他講得一直都很模糊）。</blockquote>

<div class="tree">現象：詞彙 ↑、語意塌縮（閉環、無外部輸入）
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
└─ 連到 RSI：自我進化缺的不是更多資料，是有人指出關鍵節點</div>



PTT 那邊要驗的是：2023 年前人類原有的語意多樣性，是否受 AI 影響萎縮。兩把尺給了分辨方法——詞彙還在換、段落語意越來越像，是塌縮；距離維持、只是詞被替代，是搬家不是萎縮。替代詞檢驗是第一步，但支語與西方流行語也會造成替補，不能只看 AI 這一個原因。

<blockquote>我想到的另一點是，這也解釋最近 RSI 的議題為啥這麼熱門。讓模型在關鍵節點自我進化、自我產出高品質資料，似乎真的需要之前說的那種：人類會在話題脈絡中找出真正需要被討論的東西，從這節點開始改變方向。（我沒有什麼理論支持，可能需要其他語言學背景幫忙。）</blockquote>



## 6. 留給之後的自己

<blockquote>就可能要去補補看話題轉換和前提挑戰。我記得有面子理論之類的問題，這很多語言學應該都可以分析，我可能會從這方向下手：不只是計算語意相似性，還套入每個段落中的對話策略用了什麼手法這樣。</blockquote>


待補的語言學支線（只挑跟這研究直接相關的）：面子威脅梯度、對話序列分析（相鄰對、優選／非優選回應、話題轉換標註）、言語行為。目前對這些理論不熟悉，先標為待學，不寫成已掌握。




## 附錄：查證對照（arXiv v3）



出處對照（頁碼為 arXiv v3 PDF 頁碼）。

<table>
<tr><th>本文主張</th><th>出處</th><th>原文關鍵短語</th><th>頁碼</th></tr>
<tr><td>閉環、無重新訓練、200–1,000 輪、十三種介入救不回</td><td>Abstract</td><td>“no retraining or weight updates”</td><td>p. 1</td></tr>
<tr><td>結論是「相容」不是證明</td><td>Abstract</td><td>“consistent with intrinsic properties”</td><td>p. 1</td></tr>
<tr><td>三代理、無主題設計與其理由</td><td>Study design and analysis overview</td><td>“intentionally topic-free triadic”</td><td>p. 3</td></tr>
<tr><td>四把尺的定義、embedding 模型</td><td>Evaluation；Fig. 1a–b</td><td>“non-overlapping intervals of 10”</td><td>pp. 4–5</td></tr>
<tr><td>0.192、Vendi −0.020、Reddit Δ</td><td>Results: Semantic Collapse in Extended Open-Ended Simulations；Fig. 1c</td><td>“last 500 rounds and the first 10”</td><td>p. 7</td></tr>
<tr><td>溫度灌詞彙、語意反降；校正後無介入有效</td><td>Results: Semantic Collapse Resists Intervention；Fig. 2–3</td><td>“no intervention yields a positive”</td><td>p. 8</td></tr>
<tr><td>RL 退化成重複無意義序列</td><td>同上；Supplementary Note 3.3</td><td>“repetitive, often nonsensical sequences”</td><td>p. 8</td></tr>
<tr><td>附和降 58% 而收斂不變</td><td>Diagnosing Mechanisms；Supplementary Note 3.6</td><td>“58% reduction in compliance bias”</td><td>pp. 10, 73</td></tr>
<tr><td>預設提示的自由行動框架</td><td>Supplementary Table S6</td><td>“infinite space with no constraints”</td><td>p. 50</td></tr>
</table>

