# Linux 用 Anaconda の Ubuntu へのインストール

1. 左側のアイコンの並びの一番上 Ubuntu アイコンをクリックし、"Terminal" と入力してください。Termnal が検索されるので、これをクリックします。

![Anaconda-INS-macOS01](images/python-exec-ubuntu-01.png)

2. 「端末」が起動しますので、Anaconda のインスーラがダウンロードされたフォルダに移動し、"bash Anaconda3-4.3.1-Linux-x86_64.sh" を実行してください。

![Anaconda-INS-macOS01](images/anaconda-install-ubuntu-01.png)

3. インストーラが起動します。ライセンス条項が表示されます。"--More--" と表示されたらリターンキーを押してください。

> Welcome to Anaconda3 4.3.1 (by Continuum Analytics, Inc.)
> 
> In order to continue the installation process, please review the license
> agreement.
> Please, press ENTER to continue
> >>> 
> ================
> Anaconda License
> ================
> 
> Copyright 2016, Continuum Analytics, Inc.
> 
> All rights reserved under the 3-clause BSD License:
> 
> Redistribution and use in source and binary forms, with or without
> modification, are permitted provided that the following conditions are met:
> 
> * Redistributions of source code must retain the above copyright notice,
> this list of conditions and the following disclaimer.
> 
> * Redistributions in binary form must reproduce the above copyright notice,
> this list of conditions and the following disclaimer in the documentation
> and/or other materials provided with the distribution.
> 
> * Neither the name of Continuum Analytics, Inc. nor the names of its
> contributors may be used to endorse or promote products derived from this
> software without specific prior written permission.
> 
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
> --More--

4. ライセンス条項への同意が求められるので("Do you approve the license terms? ")、"yes" と入力してリターンキーを押してください。

> A Python library which exposes cryptographic recipes and primitives.
> 
> Do you approve the license terms? [yes|no]
> >>> yes

5. インストール場所の入力になります。デフォルトで示されているもので問題なければ、そのままリターンキーを押してください。

> Anaconda3 will now be installed into this location:
> /home/inachi/anaconda3
> 
>   - Press ENTER to confirm the location
>   - Press CTRL-C to abort the installation
>   - Or specify a different location below
> 
> [/home/inachi/anaconda3] >>> 

6. インストールが始まります。

> PREFIX=/home/inachi/anaconda3
> installing: python-3.6.0-0 ...
> installing: _license-1.1-py36_1 ...
> installing: alabaster-0.7.9-py36_0 ...
>     :
> installing: anaconda-4.3.1-np111py36_0 ...
> installing: conda-4.3.14-py36_0 ...
> installing: conda-env-2.6.0-0 ...
> Python 3.6.0 :: Continuum Analytics, Inc.
> creating default environment...

7. Anaconda のコマンドがインストールされるフォルダを PATH 環境変数に追加するかの確認を求められます。追加すると、自分が利用する限りにおいて Ubuntu にデフォルトでインストールされている Python に優先して、今回インストールするものが使われるようになります。システム向けの作業をするのでなければ特に問題ありませんので、"yes" と入力してリターンキーを押してください。

> installation finished.
> Do you wish the installer to prepend the Anaconda3 install location
> to PATH in your /home/inachi/.bashrc ? [yes|no]
> [no] >>> yes

8. インストーラが終了します。"exit" と入力してリターンキーを押してください。端末が閉じます。

> Prepending PATH=/home/inachi/anaconda3/bin to PATH in /home/inachi/.bashrc
> A backup will be made to: /home/inachi/.bashrc-anaconda3.bak
> 
> 
> For this change to become active, you have to open a new terminal.
> 
> Thank you for installing Anaconda3!
> 
> Share your notebooks and packages on Anaconda Cloud!
> Sign up for free: https://anaconda.org
> 
> $ exit

