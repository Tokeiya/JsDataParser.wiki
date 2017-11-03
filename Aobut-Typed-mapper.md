# 現状

この[Issue](https://github.com/Tokeiya/JsDataParser/issues/6)にて、TypedMapperの実装ロードマップをユルく決めた。で、Tier-1は割と楽に作れたのだけど、Tier-2で蹴躓いた、てか想定外のことが一杯出てきた。

# 見えてた地雷

再帰だしまぁまぁハードルは高そうかなと思ったけど、実際問題、こっち方面は割とサクサク書けたので、地雷だと思ったら地雷じゃ無かった感じ。
但し、Debugはそれなりに面倒そうじゃある。

# 見えてなかった地雷てかホントの地雷原

問題はこっち。Tier-2をゆるゆる考えてたときに全く考えてなかったことが噴出するコトになった。
以下に認識した問題と現状での対策を示しておこうかなって。

## IdentifierがLiteralなときどーするのか

トップレベルじゃ`IEnumerable<Pair<object,T>>`で逃げが効くけど、Typedとしたときどのように取り扱うのか想定していなかった。

### 現状

放置と言うか無視w
トップレベルが処理できてりゃまず問題ないべと言うことで。

### 将来的

属性付きの`Dictionary<object,T>`当たりにぶち込めるようにしたいかなとは思う。
但し、

1. `TKey`の部分を`object`固定にするのはどーかなーと思う
1. IdentifierとLiteralStringが被ったときどーするのさ

と言う当たり何とかしないとしんどそうかなと。

## 配列に入ったLiteralObject

これはホントに見えてたはずなのに見えてなかった特大の地雷w
実装中にはたと気づいてマジでどーするんだよこれと頭抱えたレベルw

例として以下のようなjsのオブジェクトがあったとする。

```js

var sample=
{
    Name:'Hoge',
    Point:{X:10,Y:20},
    Values:[1,2,{Foo:10,Bar:20},{Foo:10,Piyo:20}]
}

```

で、受け側のC#のClassがこーあったとして、

```csharp

struct IntegerPoint
{
    public int X{get,set}
    public int Y{get,set}
}

struct SomeValue
{
    public int Foo{get,set}
    public int Bar{get,set}
}

struct OtherValue
{
    public int Foo{get,set}
    public int Bar{get,set}
    public int Piyo{get,set}
}

class Sample
{
    public string Name{get,set}
    public IntegerPoint Point{get,set}
    public object[] Values 
}


```

このとき、

1. `Name`は`StringLiteral`なので、解決できる。
1. `Point`は名前で引けばC#側の`IntegerPoint`にFix出来るので解決可能。
1. `Values`の中に入ってる`LiteralObject`は対となる型情報をどーやっても取得不可能なので、解決不可能。

となる。

当初、CandidateMapperナリを別途与えておけば問題ねーかなと思ったんだけど、C#側のサンプル通り、`SampleValue`と`OtherValue`はどっちも不完全ながらMapping出来る。んで、そもそも運用性のことを考えれば厳密にMapping出来なければ失敗するような作りには出来ないので、複数有る候補から何を選択すべきか判定不能に陥っちまう。

よしんば、適合度で弁別してもそれはそれで

1. 提示されたMapperを総当たりで試す必要がある。
1. たまたま適合度が高かっただけで本当は別の型にマッピングしたかったなんてコトがあり得る。

と言う結構ろくでもない状態になる。

### 解決策

どーしょうも無いから逃げるw
逃げ先は`DynamicMapper`にしてしまって、動的呼び出しで対応すればまぁ良いか的な。

と言うか、これくらいしかやりようが無いと思う。

また、似たような感じで、配列に埋まってる配列も同じ扱いとする。(これはLiteral固定であれば何とかなるかも知れないけど、めどいから当座この扱い)

## 型付きCollection

`MapTo`の`Type`からどう判定するか。
まとまったら書く。


# 実装計画の変更に関して

Tier-2が想定外に規模がでかくなりそなよかんがするので、以下のように仕切り直す

### Tier-1

実装済みにつき、未変更

### Tier-1.1

Mapの際、識別子と供に返却可能にする。(実装済み。未リリース)

### Tier-1.5

NestedTypeを一括してDynamicとして読めるようにする。

### Tier-2

上記の懸案を解決しつつ実装

### Tier-3

現状凍結。こいつを式木で構築とかちょっとどころで無くしんどそうなので。
ただ、速さが欲しいと言うことなら、局所的にExpressionTreeを使うことで最適化する目はありそう。(未検証w)