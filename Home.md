# KeyMoji

## KeyMoji 服務介紹
KeyMoji 關鍵情緒偵測 (**SENSE2、SENSE8、Tension**) 採用不同於其它「素人標記」和「純機器學習」的文本情緒偵測分析工具，結合了「**句型**」、「**邏輯語意**」和「**詞彙模型**」，設計出一個完整的「情緒計算過程」。</br>
並依中文的句法結構，定義了幾種句型：

* **正向表述句型** > 川普終於輸了！ (e.g., X 終於 Y 了！)
* **負向表述句型** > 你是有天才嗎？ (e.g., X 是有 Y 嗎？)
* **趨中性句型**&nbsp;&nbsp;&nbsp; > 我只是要他開心一點 (e.g., X 只是要 Y )
* **反轉極性句型** > 你不是有個富爸爸 (e.g., X 不是有 Y )
* ...

此外，KeyMoji 同時整合了「**句法知識**」和「**詞彙模型**」，將 [Rule-based](https://en.wikipedia.org/wiki/Logic_programming) 和 Data-driven 兩種方法 Hybrid 在一起。

### `Emotions in Formula`
<p>情緒的組成是由：詞彙 + 句型 + 語境 + 個人習慣 構成。</p>

![關鍵情緒偵測](https://droidtown.co/static/public_img/KeyMojiDoc_img01.png?v=1)</br>

KeyMoji 透過「句型」+「詞彙模型」的混合式演算法，將每一句的情緒偵測結果投射到二維 (SENSE2) 及八維 (SENSE8) 的情緒空間裡。另將「句型」本身的權重效果獨立成「情緒張力」(Tension) 的結果。

### `Context Sensitivity (語境敏感功能)`

KeyMoji 有 Context_Sensitivity (語境敏感開關) 的設計。
如果前幾句是「正向描述」而這一句是「中性描述」的話，那麼這個「中性描述」也會被前文裡「正向描述」的情緒延續，使分數拉高一點。這麼一來，就能呈現「因前後文的語境」帶出的正負向情緒計算了。

<p>舉個例子：</p>
「終於買到 PS5 啦！」(正向描述)</br>
「還有維京紀元」(中性描述，被前文帶出正向)</br>
「黑色行動」(中性描述，被前文帶出正向)</br>
「也一起入手了」(中性描述，被前文帶趨近正向)</br>

![語境敏感開關](https://droidtown.co/static/public_img/KeyMojiDoc_img02.png)

<aside class="warning">
<b>由於不同的文化族群會有不一樣的價值觀</b></br>
<b>KeyMoji</b> 排除涉及<b>文化</b>、<b>道德</b>與<b>社會善良風俗</b>判斷的詞彙。</br>
像是<b>「世界終於被政治正確毀滅了」</b>和<b>「阿哲終於考上台大醫學院了」</b>都是<b>正向</b>情緒。
</aside>


### `Scoping`

在語言裡還有一個叫 "[Scope](https://en.wikipedia.org/wiki/Scope_(formal_semantics) "Scope")" 的概念，它是用來計算某些語意的控制範圍的</br>
比如說「每個」和「某個」都是屬於帶有 "Scope" 的運算子 (operator)。那麼，以這個句子為例：

* 遊戲裡的**每個**玩家都選擇**某個**角色
    * 當「**每個**」的 scope 大於「**某個**」的時候，每個玩家扮演的是 **`不同`** 的角色
    * 當「**某個**」的 scope 大於「**每個**」的時候，每個玩家扮演的是 **`同一`** 個角色

簡單地說，這些含有 "socping" 語意功能的詞彙，會影響句子語意的計算結果。而我們已經知道像是「**每個**」、「**都**」、「**不**」、「**沒有**」…這些詞彙都是帶有 "scoping" 語意功能的詞彙。因此在 KeyMoji 裡，我們也加入了計算 Operator 的 "Scope" 的處理。如下圖：</br>
![Socping_1](https://droidtown.co/static/public_img/KeyMojiDoc_img03.png)</br>
![Socping_2](https://droidtown.co/static/public_img/KeyMojiDoc_img04.png)</br>

KeyMoji 在設計時，涉及了許多語言學典範轉移以後，對人類認知系統的許多理解的計算公式，然後利用形式語意學裡計算 Scope 的方法，最後再加上詞彙自帶的正負面表示，綜合起來得到的情緒正負面計算結果。

<aside class="success">
<b>文本情感分析的神兵利器 KeyMoji - Emotions in Formula</b>
</aside>