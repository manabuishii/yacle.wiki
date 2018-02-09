# No 1

# No 2

# No 3

# No 4

`cat` `hello.txt`
が期待される

`numbering` がないので、 `numbering` の中の `-n` が出力されないとのこと。

# No 5

`cat` `-n` `hello.txt`

が、出力される。
この場合 `numbering` がある。


# No 6

expression を評価する必要がある。
JavaScript の処理系が必要だと思われる

# No 7

`output.txt` の情報を出力するとのことだが、これについては、現在 specification にない。
Issue を作る。ー＞作った
`File`オブジェクトなので、　`location`などを返す

# No 8

`stdout` の省略形
`stdout` に、ファイル名がないケース
その場合、ランダムにファイル名をふる

[Common Workflow Language \(CWL\) Command Line Tool Description, v1\.0\.2](http://www.commonwl.org/v1.0/CommandLineTool.html#stdout)

# No 9

`stdout` の省略形
`stdout` に、ファイル名があるケース

[Common Workflow Language \(CWL\) Command Line Tool Description, v1\.0\.2](http://www.commonwl.org/v1.0/CommandLineTool.html#stdout)

# No 10 stderr.cwl empty.json

`stderr` のテスト。

`baseCommand` は、ない。
`arguments` の中に `valueFrom` がある。

# No 11 stderr-shortcut.cwl empty.json

`stderr` の省略形
`stderr` に、ファイル名がないケース
その場合、ランダムにファイル名をふる

[Common Workflow Language \(CWL\) Command Line Tool Description, v1\.0\.2](http://www.commonwl.org/v1.0/CommandLineTool.html#stderr)

# No 12 stderr-mediumcut.cwl empty.json

`stderr` の省略形
`stderr` に、ファイル名があるケース

[Common Workflow Language \(CWL\) Command Line Tool Description, v1\.0\.2](http://www.commonwl.org/v1.0/CommandLineTool.html#stderr)
