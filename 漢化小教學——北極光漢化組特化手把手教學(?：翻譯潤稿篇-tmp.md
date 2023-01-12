# 每個人習慣跟喜歡的方式都不一樣
> 所以選一個自己手順的就好了，我就分享我目前找到比較舒服的方式這樣

## 1. 可能比較重要的事
> * 對故事背景，人物性格設定的認識，以TSR為例(謝謝 [icebear San](https://space.bilibili.com/112873242))：https://www.bilibili.com/read/readlist/rl195539?spm_id_from=333.999.0.0
> * 漢化組大家的翻譯風格與看重潤稿的點，可以從漢化組的[Github commits](https://github.com/portalers/ABLocalization/commits/main)的隨版本推進熟悉一下
> * 也可以在群裡詢問或討論，但先假設大家都很忙自己先做功課會比較好(?
> * 綜合以上資訊，主要是想做出比較正確的翻譯，機翻或太像機翻的很微妙句子就可以避免或潤掉，還有跟大家合作風格會和諧一點，不會一下病嬌一會女王(如果作者真的那樣寫就算了XD?
> * 雖然沒明講，漢化組的組風偏向自主自願，重視個體意志。我一開始進來時誤會這邊像地獄廚房的流水線XXD，把新版漢化當成食材，然後大家分工很專業的產出；但實際上這邊像客廳，新版漢化像零食櫃各式洋芋片糖果，有人想吃才去拿來吃，經常大家都是閒聊放鬆，配著吃這樣，有幾種零食就會長久沒人想吃是很正常的XXD，就也不用太緊張，就自己舒服找個位子就好了 ʕง•ᴥ•ʔง ʕ•ᴥ•ʔ ʕ ᵔᴥᵔ ʔ
## 2. 翻譯檔的結構格式
> * 目前就兩種形式
> * 以建好的 [Ren'Py 翻譯／開發環境](https://github.com/Rowolphy/ABLocalization/wiki/漢化小教學——北極光漢化組特化手把手教學\(%3F：Ren'Py-翻譯%EF%BC%8F開發環境建置) game/tl/Tchinese/commonroute.rpy為例：
> * 第一種：translate + 翻譯檔名稱(Tchinese) + 特徵碼(commonroute_ed791d5b):
> ```python
># game/commonroute.rpy:7
>translate Tchinese commonroute_ed791d5b:
>
>    # "Tired."
>    "Tired."
>
> ```
> * 這是遊戲開始的第一句話
> ![這是遊戲一開始圖片](https://user-images.githubusercontent.com/65488654/212099711-1eab9c43-3261-4d59-8116-b798205b8811.png)
> * 此時你會發現'#號'後的東西Ren'Py都不會理
> * 然後我們把雙引號中的Tired.改成翻譯的中文：好累。(雙引號一定要留，不然就炸了)
> ```python
># game/commonroute.rpy:7
>translate Tchinese commonroute_ed791d5b:
>
>    # "Tired."
>    "好累。"
>
> ```
> * 在文字編輯器裡會像這樣：
> ![在文字編輯器裡圖片](https://user-images.githubusercontent.com/65488654/212102018-580fa676-1ed1-4810-8afd-97813a79b37e.png)
> * 儲存之後，關閉再重新啟動專案，你就會看你翻譯漢化完成了一句：
> ![翻譯漢化完成了一句圖片](https://user-images.githubusercontent.com/65488654/212102743-afba929a-186a-46c8-9dcd-73f6aa24934e.png)
> * 第二種(區塊)：translate + 翻譯檔名稱(Tchinese) + strings:
> * 裡面都是 old<->new 一對的形式，通常是遊戲中的選項按鈕，且通常在翻譯檔的最下方區域：
> ```python
>translate Tchinese strings:
>
>    # game/commonroute.rpy:1555
>    old "Fit Cliff in for a booking."
>    new "Fit Cliff in for a booking."
>
>    # game/commonroute.rpy:1555
>    old "Take on Murdoch’s bet."
>    new "Take on Murdoch’s bet."
>
>    # game/commonroute.rpy:1555
>    old "See if Nikolai is here."
>    new "See if Nikolai is here."
>
>    # game/commonroute.rpy:1555
>    old "Tell William the truth."
>    new "Tell William the truth."
> ```
> * 然後old像第一種的特徵碼去做索引，new就是我們翻譯的地方，以下就舉一個例子，類推就可以了：
> ```python
>translate Tchinese strings:
>
>    # game/commonroute.rpy:1555
>    old "Fit Cliff in for a booking."
>    new "安排Cliff的預定"
>
> ```
> * 這樣基本原理就全部結束了！然後接下來就是怎麼把大家之前翻譯好，舊版可用資料轉到新版上了
## 3. 翻譯小工具
> * 
