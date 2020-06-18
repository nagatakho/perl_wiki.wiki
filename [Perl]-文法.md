# 変数
$変数名 : スカラ(数値、文字列など)
@変数名 : 配列
%変数名 : ハッシュ

e.g. スカラ
```perl
my $var = 2;
print "$var";
# 2
```

e.g. 配列
```perl
my $var=[1,2,3];
foreach my $each (/$var)
{
    print "$each";
}
```