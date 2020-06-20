## ファイルのオープン・クローズ
open関数を使うと、ファイルを開いてファイルハンドルを取得できる。
ファイルハンドルを取得した後は、ファイルハンドルを使ってファイルからデータを読み込んだり書き込んだりすることができるようになる。
ファイルハンドルを使用し終わった後は、close関数でファイルハンドルを破棄するようにする。

e.g. ファイルを一行ずつ読み込んで出力する。
```perl
my $file_path = './my/file.txt';
open(my $file_handle, '<', $file_path); # ファイルハンドル取得。'<'は読み取り専用の意味。
while(my $line = <$file_handle>)
{
    # <>演算子でファイルハンドルを囲むことで、テキストファイルから一行ずつ読み込むことができる。
    print $line;
}
close($file_handle);
# [output]
# (ファイル./my/file.txtの中身そのまま)
```
e.g. 入力ファイルから一行ずつ読み込んで出力ファイルに一行ずつ書き出す。
```perl
my $input_file_path = './input_file.txt';
my $output_file_path = './output_file.txt';
open(my $input_fh, '<', $input_file_path); # ファイルハンドル取得。'<'は読み取り専用の意味。
open(my $output_fh, '>', $output_file_path); # ファイルハンドル取得。'<'は書き出し専用の意味。ファイルが既に存在していれば、最初にファイルの中身を空にしてから書き出しを始める。そうではなくて追記したい場合は、'<'ではなく'<<'を使う。
while(my $line = <$input_fh>)
{
    print $output_fh $line; # print関数の最初の引数にファイルハンドルを指定すると、そのファイルへ出力を行う。
}
close($output_fh);
close($input_fh);
```


