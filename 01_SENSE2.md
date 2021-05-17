# 透過 KeyMojiAPI 計算 SENSE2

### 範例程式 ###

```python
from KeyMojiAPI import KeyMoji
from pprint import pprint

keymoji = KeyMoji()

inputSTR = "不要逃啊，卑鄙的傢伙。鬼殺隊一直在對你們有利的黑夜中戰鬥，我們都是有血有肉之軀的人，受傷之後無法簡單治好，失去的性命也無法挽回⋯⋯大哥沒有輸，他真的到了最後、守護到了最後。是你輸了，大哥才沒有輸！謝謝你，我心中的煉獄大哥。一直以來你在我面前擋住了很多攻擊、一直以來你都沒有放棄要成為更好的自己、一直以來有一個懦弱的我，一直躲在你後面，覺得自己很沒用，但你的任務圓滿結束了，從今天起，你可以好好休息。謝謝你一直以來的照顧，沒有讓在場的任何一個人死去。"
sense2Result = keymoji.sense2(inputSTR)

# Print Sense2 Result
pprint(sense2Result)

# Sense2 Visualization
status = keymoji.keymoji2visual(sense2Result, filename="kimetsu.png")
print(status)
```

### 視覺化圖像 ###

![](https://droidtown.co/static/public_img/sense2.png)