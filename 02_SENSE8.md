# 透過 KeyMojiAPI 計算 SENSE8

```python
from KeyMojiAPI import KeyMoji
from pprint import pprint

keymoji = KeyMoji(url="http://127.0.0.1:8965/KeyMoji")

# The bewildering sentence is generated with GPT-2 (CKIP).
inputSTR = "人跟人的連結，就是這麼神奇，他可能會被一些人或幾個國家所欺騙下去。"
sense8Result = keymoji.sense8(inputSTR)

# Print Sense8 Result
pprint(sense8Result)

# Sense8 Visualization
status = keymoji.keymoji2visual(sense8Result, filename="s8Result.zip")
print(status)
```
