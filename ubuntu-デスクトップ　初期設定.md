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
# chrome入れる
firefox開く→chromeのページ開く→debファイルをダウンロード→
ダウンロードされたところにいって インストーラを起動  
firefox消す
```
sudo apt remove firefox
```
# 各種
- fish
- vim
- git
- xclip
- curl  
など  
ターミナル側の設定
- ハンバーガーメニュー→preferences
- 透明度 調整
- Text and Background Color / built-in schemes : glay on black
- Palette / built-in schemes : Solarized


# githubのssh認証
```
cd ~
ssh-keygen
cat id_rsa.pub | xsel --clipboard --input
```
githubの設定から公開鍵を登録

# dotfilesを取得
readmeの通りに

# vscode
```
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
sudo install -o root -g root -m 644 microsoft.gpg /etc/apt/trusted.gpg.d/\
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt install apt-transport-https
sudo apt update
sudo apt install code
```
# 壊れてないか確認しよう
壊れてたらまたインストールすればええ 人生は冒険や