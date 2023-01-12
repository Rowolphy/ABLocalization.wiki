# 先謝謝前輩的指引
> * https://www.bilibili.com/read/cv15067852
> * https://home.gamer.com.tw/creationDetail.php?sn=3924592
## 1. 準備必要的檔案
> * [Ren'Py SDK](https://www.renpy.org/latest.html)
> * [漢化資源檔-北極光漢化組的Github下載](https://github.com/portalers/ABLocalization/archive/refs/heads/main.zip)
> * 文字編輯器(其實都可以)，我是推薦用[VS code(?](https://code.visualstudio.com)
> * 遊戲原檔(此處拿菸室TSR做範例)
> * (不一定會用到)UNRPA -> [線上解包](https://gameresourcesviewer.ru) or [會或想學python](https://zhuanlan.zhihu.com/p/378644389)
> * 圖例：
> ![準備必要的檔案圖片](https://user-images.githubusercontent.com/65488654/211978657-6da057ca-3e0e-46be-ae48-a4784b38290e.png)
## 2. 安裝與解壓縮好檔案
> * 圖例：
> ![安裝與解壓縮好檔案圖片](https://user-images.githubusercontent.com/65488654/211979142-68df1fe3-717c-4722-9634-b6653a00827f.png)
## 3. 檔案複製移動與產生翻譯檔
> * PC打開遊戲資料夾找一下應該就會看到了，MacOS比較麻煩，參照圖例方式與路徑：
> * **然後這邊如果game裡面看到是RPA檔，就需要解包(UNRPA)才能用**
> ![MacOS如下圖圖片1](https://user-images.githubusercontent.com/65488654/211982574-ad0e4f6d-1a4e-426a-8597-209a40cfd58e.png)
> ![MacOS如下圖圖片2](https://user-images.githubusercontent.com/65488654/211982610-9f893c7b-ebd8-4267-ad4b-dfd38ec8db08.png)
> * 遊戲原檔裡的'game'資料夾 -> Ren'Py SDK創建一個資料夾(我叫TSR23)，然後把game資料夾放進去
> ![然後把game放進去圖片](https://user-images.githubusercontent.com/65488654/211982978-859270cf-a257-480b-b5e7-15018f8e94d6.png)
> * 此時打開Ren'Py SDK應該就會看到TSR23的專案出現了(沒有的話請重新整理一下)
> ![專案出現了圖片](https://user-images.githubusercontent.com/65488654/211983806-9f54eebb-76c1-4ec6-9cc1-4e1c260d6c29.png)
> * 選取該專案之後右下有個產生翻譯檔，點進去
> ![有個產生翻譯檔圖片](https://user-images.githubusercontent.com/65488654/211985267-543909a6-6aba-42b4-af8a-9666a7ecae88.png)
> * 產生翻譯檔設定跟生成：
> ![產生翻譯檔設定跟生成圖片](https://user-images.githubusercontent.com/65488654/211987303-1578c3bb-c963-493b-b8e8-bf8ee7e20974.png)
## 4. 漢化組內容移入與修改專案
> * 字體在漢化組資料夾 TranslationKit/Materials/font裡面，複製移動到專案 game/font
> ![字體在漢化組資料夾圖片](https://user-images.githubusercontent.com/65488654/211992965-6da706d2-cab2-4c28-acbe-76e40efcde2c.png)
> * screen.rpy(沒有的話請找專案檔裡有使用prefereces()的檔)
> * tl資料夾裡的define.rpy


