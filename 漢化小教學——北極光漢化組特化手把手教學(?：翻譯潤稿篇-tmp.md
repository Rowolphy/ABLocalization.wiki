# 每個人習慣跟喜歡的方式都不一樣
> 所以選一個自己手順的就好了，我就分享我目前找到比較舒服的方式這樣

## 1. 可能比較重要的事
> * 對故事背景，人物性格設定的認識，以TSR為例(謝謝 [icebear San](https://space.bilibili.com/112873242))：https://www.bilibili.com/read/readlist/rl195539?spm_id_from=333.999.0.0
> * 漢化組大家的翻譯風格與看重潤稿的點，可以從漢化組的[Github commits](https://github.com/portalers/ABLocalization/commits/main)的隨版本推進熟悉一下
> * 也可以在群裡詢問或討論，但先假設大家都很忙自己先做功課會比較好(?
> * 綜合以上資訊，主要是想做出比較正確的翻譯，機翻或太像機翻的很微妙句子就可以避免或潤掉，還有跟大家合作風格會和諧一點，角色不會一下病嬌一會女王(如果作者真的那樣寫就算了XD?
> * 雖然沒明講，漢化組的組風偏向自主自願，重視個體意志。我一開始進來時誤會這邊像地獄廚房的流水線XXD，把新版漢化當成食材，然後大家分工很專業的產出；但實際上這邊像客廳，新版漢化像零食櫃各式洋芋片糖果，有人想吃才去拿來吃，經常大家都是閒聊放鬆，配著吃這樣，有幾種零食就會長久沒人想吃是很正常的XXD，就也不用太緊張，就自己舒服找個位子就好了 ʕง•ᴥ•ʔง ʕ•ᴥ•ʔ ʕ ᵔᴥᵔ ʔ
> * 我是希望大家能更專注在內容上，我可以幫忙建置環境跟生檔案，想要翻譯跟潤稿的人可以只要會"[@簡單來說](https://github.com/Rowolphy/ABLocalization/wiki/漢化小教學——北極光漢化組特化手把手教學\(%3F：翻譯潤稿篇-tmp#簡單來講你只需要在result裡面搜尋然後翻譯都完成之後人工看一次最下面跑完翻譯小工具一定在最下面第二種區塊的地方填完再把result裡的檔案複製取代掉gametltchinese裡的檔案就沒完成了)"那邊(最後那幾步)就可以了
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
> * 建議大家先建立3個資料夾：resource, destination, result(取名自己認得出來就可以了，反正現在建議要三個資料夾就對了)
> * 然後把漢化組資料夾The_Smoke_Room/Tchinese，除了這四個檔：common.rpy, define.rpy, options.rpy, screens.rpy以外的都放進剛剛建立的resource資料夾
> ![resource資料夾圖片](https://user-images.githubusercontent.com/65488654/212117571-8866c488-ad6b-4e30-8700-3f352f5c194a.png)
> * 因為這次翻譯小工具我還來不及跟漢化組的大家講，所以舊翻資料裡有新版未翻譯的資料，請先刪掉(之後有溝通過應該就沒有這步驟了)
> ![我還來不及跟漢化組的大家講圖片](https://user-images.githubusercontent.com/65488654/212123748-c4309f65-8745-404c-afc7-4618abec47b2.png)
> * 把game/tl/Tchinese裡對應漢化組檔名，且結尾是.rpy的檔**複製**到剛剛建立的destination資料夾
> ![destination資料夾圖片](https://user-images.githubusercontent.com/65488654/212116669-b6ddbe46-dae7-4e0b-85ee-63dd6016c3c0.png)
> * 翻譯小工具在漢化組資料夾/TranslationKit/GUI裡面，看是要繁體是TC，簡體是SC，然後看自己系統選程式
> * MacOS不想處理未知開發者問體的可以開withCommandLine裡的翻譯小工具，會跳出終端機，但不用緊張
> * 怕有毒或惡意程式的，可以直接用python，pip裝完requirements.txt跑/TranslationKit/TransGUI-XD-TC.py(TransGUI-XD-SC.py)，原始碼都在上面了
> * 開啟翻譯小工具之後如下圖操作：
> ![開啟翻譯小工具之後圖片](https://user-images.githubusercontent.com/65488654/212124118-7289a4c9-0bbb-4be7-8bb5-fb8258cf0947.png)
> * 點生成製作開始按鈕，結果會在result資料夾裡面，還會生成一個diff資料夾，裡面有新舊兩檔差異，假設沒有差異(空的)就是都填上了，不用在修改補翻譯，但要人工看一次最下面(跑完翻譯小工具一定在最下面)把第二種(區塊)的地方
> * 只用文字說明會變很複雜，請看圖吧(好像也好不到哪裡去XXD)
> ![好像也好不到哪裡去圖片](https://user-images.githubusercontent.com/65488654/212132036-cf6935da-bace-42f8-93a0-59dba5707e65.png)
> * ### @簡單來講
> * 你只需要在result裡面搜尋'@@@'然後翻譯都完成，之後人工看一次最下面(跑完翻譯小工具一定在最下面)第二種(區塊)的地方填完，再把result裡的檔案複製取代掉game/tl/Tchinese裡的檔案就完成了！
> ![簡單來講圖片](https://user-images.githubusercontent.com/65488654/212136361-02dcee53-d315-4adc-a4c2-3b50272af2d7.png)
> * 主要流程就是這樣，其他的翻譯小工具功能大概試一下就會知道了
> * 熟了之後destination跟result這兩個都可以設成game/tl/Tchinese，但這樣就沒有反悔藥，洗掉就是洗掉了，只能再用Ren'Py SDK生成一次翻譯檔了
> * 我是希望大家能更專注在內容上，我可以幫忙建置環境跟生檔案，想要翻譯跟潤稿的人可以只要會"簡單來說"那邊(最後那幾步)就可以了，但方法我還是留在這邊吧，說不定有人想知道一下這樣
> * 感謝大家啦。
