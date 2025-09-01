# Web3用のKali Linuxをセットアップする

## Stardustユーザを作成する

```
┌──(kali㉿kali)-[~]
└─$ sudo adduser Stardust
┌──(kali㉿kali)-[~]
└─$ sudo usermod -aG sudo Stardust
```

## kaliユーザを削除する

```
┌──(Stardust㉿kali)-[~]
└─$ sudo deluser --remove-home kali
```

## aptパッケージの最新化

```
┌──(root㉿kali)-[/home/Stardust]
└─# apt-get update
┌──(root㉿kali)-[/home/Stardust]
└─# apt-get upgrade -y
```

## スクリーンロックを無効化する

```
┌──(Stardust㉿kali)-[~]
└─$ gsettings set org.gnome.desktop.screensaver lock-enabled false 
```

## スクリーンセーバーのタイムアウトを無効化する

```
┌──(Stardust㉿kali)-[~]
└─$ gsettings set org.gnome.desktop.session idle-delay 0  
```

## タイムスタンプをJSTに変更する

```
┌──(Stardust㉿kali)-[~]
└─$ sudo timedatectl set-timezone Asia/Tokyo  
```

## 日本語ロケールの設定

```
┌──(Stardust㉿kali)-[~]
└─$ sudo dpkg-reconfigure locales
Generating locales (this might take a while)...
  en_US.UTF-8... done
  ja_JP.UTF-8... done
Generation complete.
```

## 日本語フォントのインストール

```
┌──(Stardust㉿kali)-[~]
└─$ sudo apt-get install fonts-noto-cjk
```

## SHELLをBASHに変更する

```
┌──(Stardust㉿kali)-[~]
└─$ chsh -s /usr/bin/bash  
```

## Google Chromeのインストール

```
┌──(Stardust㉿kali)-[~]
└─$ wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb 
┌──(Stardust㉿kali)-[~]
└─$ sudo apt install ./google-chrome-stable_current_amd64.deb  
```

## Wire Guardのインストール

```
┌──(Stardust㉿kali)-[~]
└─$ sudo apt-get install wireguard resolvconf   
```

## WireGuardの接続

```
┌──(Stardust㉿kali)-[~]
└─$ sudo sudo wg-quick up wg0    
```

### PostgreSQLを起動する

```
┌──(Stardust㉿kali)-[~]
└─$ sudo systemctl start postgresql  
┌──(Stardust㉿kali)-[~]
└─$ sudo systemctl status postgresql
```

### Metasploit のデータベースを初期化

```
┌──(Stardust㉿kali)-[~]
└─$ sudo msfdb init
┌──(Stardust㉿kali)-[~]
└─$ msfconsole 
msf > db_status
[*] Connected to msf. Connection type: postgresql.
```


