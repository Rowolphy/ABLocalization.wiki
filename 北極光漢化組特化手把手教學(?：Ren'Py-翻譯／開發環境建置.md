# 先謝謝前輩的指引
> * https://www.bilibili.com/read/cv15067852
> * https://home.gamer.com.tw/creationDetail.php?sn=3924592

> > **以下這些流程可能沒必要做**
> > **可以直接請已經建立好翻譯/開發環境的人打包整個Ren'Py SDK的資料夾給你**
> > 
> > **只希望做翻譯跟潤稿的人能學會[＠簡單來講](https://github.com/Rowolphy/ABLocalization/wiki/北極光漢化組特化手把手教學\(%3F：翻譯潤稿#簡單來講)裡的東西就夠用了**
> >
> > **特別注意，路徑和檔案最好不要包含空格**
> > **譬如 'C:/Program Files/renpy-8.0.3-sdk/'或'我的專案 菸室'**
> >
> > **最好換個路徑或把空格換底線或橫槓：'C:/renpy-8.0.3-sdk/'或'我的專案_(-)菸室'** 

## 1. 準備必要的檔案
> * [Ren'Py SDK](https://www.renpy.org/latest.html)
> * [漢化資源檔-北極光漢化組的Github下載](https://github.com/portalers/ABLocalization/archive/refs/heads/main.zip)
> * 文字編輯器(其實都可以)，我是推薦用[VS code(?](https://code.visualstudio.com)
> * 遊戲原檔(此處拿菸室 TSR build 23 做範例)
> * (不一定會用到)UNRPA -> [線上解包](https://gameresourcesviewer.ru) or [會用或想學python的人](https://zhuanlan.zhihu.com/p/378644389)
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
> * 遊戲原檔裡的'game'資料夾 -> Ren'Py SDK創建一個資料夾(我設定叫TSR23)，然後把game資料夾放進去
> ![然後把game放進去圖片](https://user-images.githubusercontent.com/65488654/211982978-859270cf-a257-480b-b5e7-15018f8e94d6.png)
> * 此時打開Ren'Py SDK應該就會看到TSR23的專案出現了(沒有的話請重新整理一下)
> ![專案出現了圖片](https://user-images.githubusercontent.com/65488654/211983806-9f54eebb-76c1-4ec6-9cc1-4e1c260d6c29.png)
> * 選取該專案之後右下有個產生翻譯檔，點進去
> ![有個產生翻譯檔圖片](https://user-images.githubusercontent.com/65488654/211985267-543909a6-6aba-42b4-af8a-9666a7ecae88.png)
> * 產生翻譯檔設定跟生成：
> ![產生翻譯檔設定跟生成圖片](https://user-images.githubusercontent.com/65488654/211987303-1578c3bb-c963-493b-b8e8-bf8ee7e20974.png)
## 4. 漢化組內容移入與修改專案(建議多求救)
> * 字體在漢化組資料夾 TranslationKit/Materials/font裡面，複製移動到專案 game/font
> ![字體在漢化組資料夾圖片](https://user-images.githubusercontent.com/65488654/211992965-6da706d2-cab2-4c28-acbe-76e40efcde2c.png)
> * screens.rpy(沒有的話請找專案檔裡有定義screen preferences():的檔)
> * 在漢化組資料夾打開 The_Smoke_Room/None/screens.rpy ，然後打開 game/screens.rpy
> * 在game/screens.rpy搜尋'screen preferences():'
> ![在game/screens.rpy搜尋圖片](https://user-images.githubusercontent.com/65488654/211999996-f65eea92-aaef-4b55-8d57-f6812dbb4923.png)
> * 把相對應的區塊取代修改掉，主要是在設定中加上可以選語言的選項
> ```python
> screen preferences():
>
>    tag menu
>
>    if renpy.mobile:
>        $ cols = 2
>    else:
>        $ cols = 4
>
>    use game_menu(_("Preferences"), scroll="viewport"):
>
>        vbox:
>
>            hbox:
>                box_wrap True
>
>                if renpy.variant("pc"):
>
>                    vbox:
>                        style_prefix "radio"
>                        label _("Display")
>                        textbutton _("Window") action Preference("display", "window")
>                        textbutton _("Fullscreen") action Preference("display", "fullscreen")
>
>                if renpy.variant("pc"):
>                    vbox:
>                        style_prefix "radio"
>                        label _("Language")
>                        textbutton "English" action Language(None)
>                        textbutton "{font=font/SourceHanSansSC-Normal.otf}简体中文{font}" action Language("Schinese")
>                        textbutton "{font=font/SourceHanSansTC-Normal.otf}繁體中文{font}" action Language("Tchinese")
>
>                if renpy.variant("small"):
>
>                    vbox:
>                        style_prefix "radio"
>                        label _("Language")
>                        textbutton "English" action Language(None)
>                        textbutton "{font=font/SourceHanSansSC-Normal.otf}简体中文{font}" action Language("Schinese")
>                        textbutton "{font=font/SourceHanSansTC-Normal.otf}繁體中文{font}" action Language("Tchinese")
>
>                if renpy.variant("medium"):
>
>                    vbox:
>                        style_prefix "radio"
>                        label _("Language")
>                        textbutton "English" action Language(None)
>                        textbutton "{font=font/SourceHanSansSC-Normal.otf}简体中文{font}" action Language("Schinese")
>                        textbutton "{font=font/SourceHanSansTC-Normal.otf}繁體中文{font}" action Language("Tchinese")
>
>                vbox:
>                    style_prefix "radio"
>                    label _("Rollback Side")
>                    textbutton _("Disable") action Preference("rollback side", "disable")
>                    textbutton _("Left") action Preference("rollback side", "left")
>                    textbutton _("Right") action Preference("rollback side", "right")
>
>                vbox:
>                    style_prefix "check"
>                    label _("Skip")
>                    textbutton _("Unseen Text") action Preference("skip", "toggle")
>                    textbutton _("After Choices") action Preference("after choices", "toggle")
>                    textbutton _("Transitions") action InvertSelected(Preference("transitions", "toggle"))
>
>                ## Additional vboxes of type "radio_pref" or "check_pref" can be
>                ## added here, to add additional creator-defined preferences.
>
>            null height (4 * gui.pref_spacing)
> ```
> * **可以關注在這一塊程式碼就好了：(注意縮排！！！)**
> ```python
>                if renpy.variant("pc"):
>                    vbox:
>                        style_prefix "radio"
>                        label _("Language")
>                        textbutton "English" action Language(None)
>                        textbutton "{font=font/SourceHanSansSC-Normal.otf}简体中文{font}" action Language("Schinese")
>                        textbutton "{font=font/SourceHanSansTC-Normal.otf}繁體中文{font}" action Language("Tchinese")
>
>                if renpy.variant("small"):
>
>                    vbox:
>                        style_prefix "radio"
>                        label _("Language")
>                        textbutton "English" action Language(None)
>                        textbutton "{font=font/SourceHanSansSC-Normal.otf}简体中文{font}" action Language("Schinese")
>                        textbutton "{font=font/SourceHanSansTC-Normal.otf}繁體中文{font}" action Language("Tchinese")
>
>                if renpy.variant("medium"):
>
>                    vbox:
>                        style_prefix "radio"
>                        label _("Language")
>                        textbutton "English" action Language(None)
>                        textbutton "{font=font/SourceHanSansSC-Normal.otf}简体中文{font}" action Language("Schinese")
>                        textbutton "{font=font/SourceHanSansTC-Normal.otf}繁體中文{font}" action Language("Tchinese")
>
> ```
> * 假設報錯或介面炸了沒了，有可能是新版跟舊版有介面差異，或者改錯了，建議有程式基礎再處理，不然在群裡求救可能比較好(?
> ![區塊取代修改掉圖片](https://user-images.githubusercontent.com/65488654/212000009-c97ea3f7-4528-4b89-b837-a67587a238ad.png)
> * game/tl裡有剛剛生成翻譯檔資料夾(這邊以Tchinese為例)
> * 先'只'貼上The_Smoke_Room/Tchinese資料夾裡的define.rpy
> * 接著比較The_Smoke_Room/Tchinese跟game/tl/Tchinese裡這三個檔：common.rpy, options.rpy, screens.rpy
> * 只要看old旁邊的字都有對上新版的(game/tl/Tchinese)就可以直接取代掉，沒的話要留下來之後再翻譯
> ![只要看old都有對上圖片](https://user-images.githubusercontent.com/65488654/212014251-ec0bce33-33b2-4b1f-bb08-6abefb1fce4c.png)
> ![可以直接取代掉圖片](https://user-images.githubusercontent.com/65488654/212012894-0ce374a7-ca49-486d-ab84-6aae7ec7e79e.png)
> * game/tl裡的None資料夾，可以新增一個define.rpy，裡面定義初始語言(可以不做，少這個檔不會怎樣，初始語言就是None：代表原文)
> ```python
> init python:
>   config.default_language = "Tchinese"
> ```
> ![區塊取代修改掉圖片](https://user-images.githubusercontent.com/65488654/212002976-c5de6884-60ab-48d7-8f96-73557650bcc8.png)
> * 回到Ren'Py SDK介面，點選專案，保險起見，請先點在Actions下的刪除持久性資料，之後Shift+R重新載入一次
> ![回到Ren'Py圖片](https://user-images.githubusercontent.com/65488654/212017701-ad43c827-86de-420f-aa57-7167ad43e18c.png)
> * 沒意外的話這樣翻譯/開發環境就設定好了，點選啟動專案就可以進到遊戲裡面了
> ![沒意外的話圖片](https://user-images.githubusercontent.com/65488654/212026289-0002d040-37e1-4170-9018-8fafb99cdf27.png)
> * 這之後都是**翻譯**跟**潤稿**的工作了
> * 只要關注在game/tl/Tchinese(或者簡體game/tl/Schinese)裡的各個翻譯檔就可以了
> * 這邊先這樣，其他放在[另外一區說明](https://github.com/Rowolphy/ABLocalization/wiki/漢化小教學——北極光漢化組特化手把手教學\(%3F：翻譯潤稿)
