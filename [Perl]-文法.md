# 変数
## 変数の種類
Perlのコメントは#以降の文字列全て。
変数は3種類あり、変数名の頭に記号をつけて区別する。
```perl
# スカラ(数値、文字列など)
$変数名

# 配列
@変数名

# ハッシュ
%変数名
```

## 変数宣言
```perl
my $変数名;
```

## 変数宣言&初期化
```perl
my $変数名 = 値;
```
my ではなく our を使うと、グローバル変数になる。

## リファレンスを使った統一的な変数の取り扱い

個人的には、配列もハッシュも、「リファレンス」としてスカラ変数と同じように、  
$変数名  
に格納するよう統一するのが便利。

e.g. 配列をリファレンスとして保持し、リファレンスから配列の要素を取得。
```perl
my @array = (1,2,3); # 配列の宣言&初期化
my $ref = \@array; # \演算子で配列のリファレンスを取得して変数$refに格納。
my $element = $ref->[0]; # ->[0]で、配列のリファレンスから0番目の要素を取得。
print $element;
# [output]
# 1
```

e.g. ハッシュをリファレンスとして保持し、リファレンスからハッシュの特定のキーのバリューを取得。
```perl
my %hash = ('author' => 'Natsume Soseki', 'title' => 'Kokoro'); # ハッシュの宣言&初期化
my $ref = \%hash; # \演算子でハッシュのリファレンスを取得して変数$refに格納。
my $value = $ref->{'title'}; # ->{'title'}で、ハッシュのリファレンスからキー'title'に対するバリューを取得。
print $value;
# [output]
# Kokoro
```

e.g. スカラの初期化と出力
```perl
my $var = 2;
print $var;
# [output]
# 2
```

e.g. 配列の初期化と出力
```perl
my $array = [1,2,3]; # 配列をいきなりリファレンスとして宣言&初期化
foreach my $each (@$array)
{
    # リファレンスから順次、配列の要素を取得。
    # 配列のリファレンスの頭に@を付けることで、配列を取得できる。
    print "$each\n";
}
# [output]
# 1
# 2
# 3
```
```perl
my $array=[1,2,3];
for(my $i; $i< scalar(@$array); $i++)
{
    # scalar関数により、配列の要素数を取得できる。
    my $each = $array->[$i];
    print "$each\n";
}
# [output]
# 1
# 2
# 3
```

e.g. ハッシュの初期化と出力
```perl
my $hash = {'author' => 'Natsume Soseki', 'title' => 'Kokoro'}; # ハッシュをいきなりリファレンスとして宣言&初期化
foreach my $key (keys(%$hash))
{
    # keys関数により、ハッシュの全てのキーを配列として取得できる。
    # リファレンスから順次、ハッシュのキーに対応するバリューを取得。
    # ハッシュのリファレンスの頭に%を付けることで、ハッシュを取得できる。
    print "$key:";
    my $value = $hash->{$key};
    print "$value\n";
}
# [output]
# author:Natsume Soseki
# title:Kokoro
```