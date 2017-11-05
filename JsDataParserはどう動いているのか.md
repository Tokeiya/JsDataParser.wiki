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