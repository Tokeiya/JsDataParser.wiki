# JsDataParseが何をしているのか

そーいや、この辺、何にも話してなかったので、ボチボチ書いておこうかと。

# 1st stage Parse

当たり前だけど、最初のステージはパースとなる。
これは所与のテキストデータの構造を解釈して適宜`Entity`と呼ばれるJsDataParserの以後の加工が楽な形に変換するコトになる。

例えば以下のようなデータがあったとしよう

```js

{
  1: {
    name: '12cm Single Cannon',
    atype: A_GUN,
    FP: 1,
  },
  2: {
    name: '12.7cm Twin Cannon',
    atype: A_GUN,
    FP: 2,
  },
  3: {
    name: '10cm Twin High-Angle Cannon',
    atype: A_HAGUN,
    FP: 2,
  }
}

```
これは、大きな`{...}`の中に要素が3つ入っていることになる。
で、JsDataParsermには`Entity`には

1. IdentifierEntity
1. ValueEntity
1. ObjectLiteralEntity

の3種類が有り、上記の例だと、

1. 最外周の`{...}`はObjectLiteralEntityとなる
2. `1:`、`2:`、`3:`みたいな識別子は`IdentifierEntity`となる
3. 入れ子のオブジェクトは`ValueEntity`になる。

と言う形で解釈される。

なので、こいつをまぁ、直接C#で書くと、以下のような感じになる。(無論これはパーサが普通してくれる仕事なので書く必要は無いよ。多田まぁこー言うことしてるよってコトで)


```cs

		private static void Main()
		{
			List<(IdentifierEntity, ValueEntity)> list = new List<(IdentifierEntity, ValueEntity)>();

			//12cm Single Cannon
			var contents = new[]
			{
				(new IdentifierEntity("name", true), new ValueEntity("12cm Single Cannon", ValueTypes.String)),
				(new IdentifierEntity("atype", true), new ValueEntity("A_GUN", ValueTypes.Identity) ),
				(new IdentifierEntity("FP", true), new ValueEntity("2", ValueTypes.Integer) )
			};

			var nestedObject = new ObjectLiteralEntity(contents);

			(IdentifierEntity id, ValueEntity value) tmp = (null, null);
			tmp.id = new IdentifierEntity(1);
			tmp.value = new ValueEntity(nestedObject);

			list.Add(tmp);

			//12.7cm Twin Cannon
			contents = new[]
			{
				(new IdentifierEntity("name", true), new ValueEntity("12.7cm Twin Cannon", ValueTypes.String)),
				(new IdentifierEntity("atype", true), new ValueEntity("A_GUN", ValueTypes.Identity) ),
				(new IdentifierEntity("FP", true), new ValueEntity("2", ValueTypes.Integer) )
			};

			nestedObject = new ObjectLiteralEntity(contents);

			tmp.id = new IdentifierEntity(2);
			tmp.value = new ValueEntity(nestedObject);

			list.Add(tmp);

			//10cm Twin High-Angle Cannon
			contents = new[]
			{
				(new IdentifierEntity("name", true), new ValueEntity("10cm Twin High-Angle Cannon", ValueTypes.String)),
				(new IdentifierEntity("atype", true), new ValueEntity("A_HAGUN", ValueTypes.Identity) ),
				(new IdentifierEntity("FP", true), new ValueEntity("2", ValueTypes.Integer) )
			};

			nestedObject = new ObjectLiteralEntity(contents);

			tmp.id = new IdentifierEntity(2);
			tmp.value = new ValueEntity(nestedObject);

			list.Add(tmp);

			//こいつがLoadRawと同じ。
			var rootEntity = new ObjectLiteralEntity(list);
		}

```


## 各EntityのRole

### ObjectLiteralEntity

このEntityはjsの`{...}`の部分を表現している。
中身を`Key-Value`スタイルで保持している。たとえば先のサンプルで作成した、`rootEntity`に対して、`1:`の要素を取得したい場合は、以下のようにする。

```cs

var value = rootEntity[new IdentifierEntity(1)];

```

但し、ここで取得できるのは後述する`ValueEntity`となる。

### IdentifierEntity

これはPropertyの識別子を表現している。
なぜ一般的な文字列では無く、このような形式を用いたかは、Propertyの識別子が一般的な識別子だけでは無く、リテラル出会ってもかまわないことに起因している。

従って、IdentifierEntityは、以下の型をとりえる。

1. Integer literal
1. Real literal
1. String literal
1. Boolean literal
1. Common identifier

各々は当該するProperty経由で適宜C#の型にマッピングされる形で取得可能。
但し、取得が不正な場合は例外が発生する。

### ValueEntity

Propertyの値を表現している。
とりえる型は以下の通りとなる。

1. Integer literal
1. Real literal
1. Boolean literal
1. String literal
1. Constant identifier
1. Array
1. Nested object literal
1. Function

各々は当該するProperty経由で適宜C#の型にマッピングされる形で取得可能。
但し、取得が不正な場合は例外が発生する。

## Entity経由で値を呼び出す

Entityのみを使って特定の要素へのアクセスは以下のようになる。

```cs

		private static void Main()
		{
			ObjectLiteralEntity rootEntity=BuidEntity();
			ObjectLiteralEntity nested = rootEntity[new IdentifierEntity(1)].NestedObject;
			ValueEntity nameValue = nested[new IdentifierEntity("name", true)];

			Console.WriteLine(nameValue.String);
		}

```
