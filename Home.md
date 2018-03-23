Welcome to the latexdiff wiki!

本 fork version は、`latexdiff-vc` に `--hook` オプションを追加しただけなので、このオプションの使い方を説明します。

* `--hook` は `--flatten` オプションと併用した時に有効です。
* `--hook <command>` で、`-r <rev>` で指定されたバージョンの tree を抽出した後、`latexdiff` を呼び出す前に、そのトップディレクトリで `<command>` を実行します。`-r` がひとつしかない場合は、カレントディレクトリでも `<command>` を実行します。

例えば、論文のレポジトリに対して、`paper/main.tex` がメインのファイルである場合は、(レポジトリトップで)
`latexdiff-vc --git --flatten -r HEAD --hook 'cd paper; omake' paper/main.tex && cd paper && pdflatex main-diffHEAD.tex` とかすればいいです。
レポジトリトップで実行する理由は、上述のように、抽出される HEAD のトップとカレントディレクトリの両方で hook が実行されるためです。また、生成されるファイル名の `diff` の後は `-r` の引数とそろえる必要があります。

https://nekketsuuu.github.io/entries/2017/01/27/latexdiff-vc.html を参考に `git ldiff master` などで `master` と latexdiff が取れるよう細工しておくと便利です。