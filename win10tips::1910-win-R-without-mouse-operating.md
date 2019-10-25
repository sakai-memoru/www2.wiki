# [keyboard派] win+Rで、フォルダを開く
#win10tips
command line が好きで、mouse 操作でkeyboardから手を放したくないヒトに向けたTipsです。

# overview
keyboard操作で、Windowsの特定フォルダを開く、自分が使っているGitレポジトリ等のフォルダを開く操作を、記述します。

# ユーザディレクトリ配下のフォルダを開く
**win + R** で、「コマンドを実行する」ダイアログ（Runダイアログ）が開きます。ここで、以下のフォルダ名を入力すると、対象のフォルダをExplorerで開くことができます。

  - Downloads
  - Documents
  - Pictures
  - Music

![image](https://gyazo.com/53d5afa61dcd9dcfd8c489986ef7715e)

[https://gyazo.com/9fdec72bf4de8b6530df2a6e28982107]

これは、当該のRunダイアログの作業フォルダが、users/<user_name>フォルダなので、その配下のフォルダをフォルダ名で開けるということ。以下のコマンドで、Explorerを開くと、サブフォルダが確認できる。

code:Run Dialog
  - explorer .

[https://gyazo.com/1adc62281ca74736c5740549c09e149d]


# 環境変数のPathが通っているフォルダ配下のサブフォルダを開く（サブフォルダ名を入力）

Runダイアログからコマンドを打つと、Pathが通っていれば、そのコマンドを実行することができる。で、そのPathの通っているフォルダ配下のサブフォルダは、フォルダ名を指定して、Explorerで開くことができるということになる。（同じフォルダ名のものが複数あると、最初に探索されたフォルダが開くことになるので注意）

例えば、Git用のRepositoryを、g:\workspaceの下に作っているとした場合に、このg:\workspaceにPathを通すと、Repository名を打って、Explorerで開くことができる。

code:powershell
  - ## 環境変数 Pathの確認
  - PS G:\Users\sakai> ($Env:Path).Split(';') | out-string -stream | select-string 'workspace'
  - 
  - G:\workspace
  - 

Pathが通っている「G:\workspace」配下の「www2」フォルダを開いてみる。

code:powershell
  - PS G:\workspace> ls
  - 
        - Directory: G:\workspace
  - 
  - Mode                LastWriteTime         Length Name                             
  - ----                -------------         ------ ----                             
  - d-----       13/05/2019     17:48                backup                           
  - d-----       12/11/2018     00:03                gibo                             
  - d-----       04/05/2019     08:46                jekyll                           
  - d-----       07/05/2019     16:09                mdwiki                           
  - d-----       09/10/2019     10:23                ml19b                            
  - d-----       04/08/2019     22:25                nodejs                           
  - da----       22/08/2019     21:20                powershells                      
  - d-----       12/06/2018     06:32                pug                              
  - d-----       09/10/2019     20:40                pwshnote                         
  - d-----       22/07/2019     11:55                py                               
  - d-----       20/04/2019     21:11                rb                               
  - d-----       13/05/2019     17:37                sma19                            
  - d-----       09/10/2019     10:24                www                              
  - d-----       09/05/2019     18:41                www.wiki                         
  - d-----       07/06/2019     11:03                www2
  - 

以下、Explorerで対象のフォルダが開いた。
[https://gyazo.com/899c130f6b7224dc1916f684b003b7a1]

[https://gyazo.com/4fe02dd574f0c16f8e0d3a6fa3e08aa4]

上記の方法は、環境変数のPathが通っていることで、使えるTipsである。ただ、前述したように、同じフォルダ名（よくあるのはbackupなど）が異なるPathの配下にあると使えない。

# Startupなどの特定フォルダをコマンドで開く

上記の方法は、環境変数のPathが通っている前提。より、よく使うフォルダを、Runダイアログで開こうとすると、そのようにPathを設定さればいいということになるが、・・・無意味にPathを多く設定したくない。

で、ときどき、設定などで開きたくなる以下のWindowsの特定フォルダを開くには、以下のコマンドが使える。

startupフォルダを開く例
[https://gyazo.com/889f375e33bb116d7aa52ea55233ee49]

ただ、コマンドが長いので、コマンド・ファイル（バッチ・ファイル）を作成するのがよい。上記のようなcmdファイルを作成して、Pathの通ったフォルダにcmdファイルを配置する。（私は、Desktop配下に、「tool」フォルダを作成して、そのフォルダにcmdファイルを置いています。なお、DesktopにもPathを通しておくと便利。）
code:startup.cmd
  - explorer shell:startup

>reference : Shell Commands to Access the Special Folders in Windows 10/8/7/Vista/XP
> https://www.winhelponline.com/blog/shell-commands-to-access-the-special-folders/

以下、Path設定の確認例

code:powershell
  - PS G:\workspace> ($Env:Path).Split(';') | out-string -stream | select-string 'desktop'
  - 
  - G:\Users\Sakai\Desktop\tool
  - G:\Users\Sakai\Desktop
  - 

Runダイアログから起動。
[https://gyazo.com/46b6cbff3e6fab9a32bd2e388ed50fca]

[https://gyazo.com/a21f5873036c6bf44e490a3282803439]


# 自分の開きたいフォルダを開くコマンドを作成して開く

ここまでくると、コマンドを設定するなら、自分の開きたいフォルダを開くshellを作って、開けば良いことに気づく。以下、cmdファイルで、フォルダを指定して、Explorerで開く例。

code:journal.cmd
  - explorer G:\Users\sakai\OneDrive\Documents\journal


# 参考：Explorerのアドレスで、コマンドを打つ

ExplorerのGUIのアドレスバーで、コマンドを打つことができる。上記のRunダイアログでできることは、Explorerのアドレスバーでもできる。

Explorerの画面で、「ctrl+L」のShortcutで、アドレスバーに移動できる。以下のような感じ。

[https://gyazo.com/4d5a6bf57495928b538f8a6e99440260]

[https://gyazo.com/279e8ea7e8a33c353131d343a9ecc78c]


Journalフォルダに移動
[https://gyazo.com/b7c4672ad38fa584056460fbd7293b07]


[https://gyazo.com/ff0f22d0d08779aff167f0233bd0be34]

# まとめ

  - Windows 10上で、「win + R」 で呼び出せるRunダイアログ上で、Explorerでフォルダを開くときのTipsでした。

# Keyboardから手を離さないで、作業効率をあげましょう！！
