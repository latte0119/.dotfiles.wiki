# 心構え
必要不可欠な準備以外はやらないほうがいい  
調子に乗ってapt remove やらない
# インストール
とりあえずインストールしよう
# 言語設定など
言語を英語にして再起動するとファイル名を英語に置き換えられる
# キーボード設定
入力モードを英語(US)とmozcにする  
設定→キーボード・ショートカット→タイピング　を見る  
super+spaceになっているのでctrl+spaceにする
# mozc設定
- 句読点  ．，
- スペースの入力 半角only
# chrome入れる
firefox開く→chromeのページ開く→debファイルをダウンロード→
ダウンロードされたところにいって インストーラを起動  
firefox消す
```
sudo apt remove firefox
```
# fish入れる
```
sudo apt install fish
```
### 設定
```
fish_config
``` 
- color : Bay Cruise
- prompt: AcidHub

ターミナル側の設定
- ハンバーガーメニュー→preferences
- 透明度 調整
- Text and Background Color / built-in schemes : glay on blackk
- Palette / built-in schemes : Solarized
# git
```
sudo apt install git
```
# githubのssh認証
```
cd ~通りに
ssh-keygen
cat id_rsa.pub | xsel --clipboard --input
```
githubの設定から公開鍵を登録

# dotfilesを取得
readmeの通りに

# 壊れてないか確認しよう
壊れてたらまたインストールすればええ 人生は冒険や