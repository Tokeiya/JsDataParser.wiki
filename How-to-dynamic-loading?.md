# 動的なサムシング

## 読み込み方

下記のようなデータを動的に読み込むときは、以下のようにします。


```js

{
  1: {
    name: '12cm Single Cannon',
    nameJP: '12cm単装砲',
    added: '2013-04-17',
    type: MAINGUNS,
    btype: B_MAINGUN,
    atype: A_GUN,
    FP: 1,
    AA: 1,
    RNG: 1
  },
  2: {
    name: '12.7cm Twin Cannon',
    nameJP: '12.7cm連装砲',
    added: '2013-04-17',
    type: MAINGUNS,
    btype: B_MAINGUN,
    atype: A_GUN,
    improveType: 1,
    FP: 2,
    AA: 2,
    RNG: 1
  },
}


```

```cs

dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");

```

## 値の読み込み

ロード後、`1:`、`2:`などの識別子以外のIdを呼び出す場合、添え字を使ってアクセスします。先のデータの`1:`を読みたい場合は、

`dynamic datum=data[1]`
のようにします。

続けて、識別子付きのプロパティを読み込みたい場合は、
`string name=datum.name;`のようにします。この際、大文字と小文字は区別されますので、ご注意ください。

# 配列の読み込み

以下のようなデータがあったとして、ロード済みだとします。

```js

{
      7: {
name: 'name6',
nameJP: 'name6Jp',
image: 'name6.png',
    type: 'DD',
    nid: 37,

    SLOTS: [0, 0],
    fuel: 15,
    ammo: 15,
    next: 260,
    prev: 0,
    nextlvl: 20,
  }
}

```

この、`SLOTS`にアクセスしたい場合を考えてみます。

### リスとして取得する

配列をリストとして取得したい場合は、`IReadonly<dynamic>`で受け取るコトが可能です。
以下に例を示します。


```cs

using System;
using System.Collections.Generic;
using JsDataParser.DataLoader;

namespace Sample
{
	internal class Program
	{
		private static void Main(string[] args)
		{
			dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");

			dynamic datum = data[7];

			IReadOnlyList<dynamic> slots = datum.SLOTS;

			Console.WriteLine(slots.Count);

			Console.WriteLine("Press enter to exit.");
			Console.ReadLine();
		}
	}
}

```

### 配列の要素にアクセスする

添え字演算子を使うことで要素にもアクセス可能です。

```cs

using System;
using JsDataParser.DataLoader;

namespace Sample
{
	internal class Program
	{
		private static void Main(string[] args)
		{
			dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");
			dynamic datum = data[7];

			Console.WriteLine(datum.SLOTS[0]);
			Console.WriteLine(datum.SLOTS[1]);

			Console.WriteLine("Press enter to exit.");
			Console.ReadLine();
		}
	}
}

```


## NestされたObjectLiteralへのアクセス

ネストされたオブジェクトリテラルは、再帰的に先述のルールが適用されます。
以下のようなサンプルを読み込んだとして、

```js

{
  28: {
    name: 'Type 22 Surface RADAR',
    nameJP: '22号対水上電探',
    added: '2013-04-17',
    type: RADARS,
    btype: B_RADAR,
    improveType: 1,
    improve: {
      ACCshell: 1.7,
      ACCnb: 1.6
    },
    LOS: 5,
    ACC: 3
  }
}

```

この中の`improve`にアクセスする場合、以下のようにします。

```cs

using System;
using JsDataParser.DataLoader;

namespace Sample
{
	internal class Program
	{
		private static void Main(string[] args)
		{
			dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");
			dynamic datum = data[28];

			dynamic improve = datum.improve;

			//Access via local variable.
			Console.WriteLine(improve.ACCshell);
			Console.WriteLine(improve.ACCnb);

			//Direct access.
			Console.WriteLine(datum.improve.ACCshell);
			Console.WriteLine(datum.improve.ACCnb);

			Console.WriteLine("Press enter to exit.");
			Console.ReadLine();
		}
	}
}

```

## プロパティの値がリテラル以外の場合の取り扱い

以下のようなデータの場合、プロパティの値は非リテラルとなります。



```js

{
   1: {
        canTorp: function () {
        return (this.HP / this.maxHP > .5);
        },
        type: MAINGUNM,
        btype: B_MAINGUN,
        atype: A_GUN
    }
}

```

このように、関数や、定数にアクセスする場合、以下のよう名プロパティアクセスが必要になります。

```cs

using System;
using JsDataParser.DataLoader;

namespace Sample
{
	internal class Program
	{
		private static void Main(string[] args)
		{
			dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");
			dynamic datum = data[1];

			string function = datum.canTorp.Function;
			Console.WriteLine(function);

			string identity = datum.type.Identity;
			Console.WriteLine(identity);

		}
	}
}

```

上記のように、関数を取得する場合は、`Function`プロパティに、定数値の場合は、`Identity`プロパティにアクセスすることで、文字列を取得できます。

## 列挙操作

単純に`foreach`したい場合は、普通に出来ます。
列挙結果は、`(dynamic key,dynamic value)`と言う形になります。

以下のようなデータをロードした場合


```js

{
  1: {
        name: 'name3',
        nameJP: 'name3Jp',
        image: 'name3.png',
		RNG: 0
  },
  2: {
        name: 'name4',
        nameJP: 'name4Jp',
        image: 'name4.png',
		RNG: 1
  },
  6: {
        name: 'name5',
        nameJP: 'name5Jp',
        image: 'name5.png',
		RNG: 0
  },
  7: {
        name: 'name6',
        nameJP: 'name6Jp',
        image: 'name6.png',
		RNG: 1
  }
}

```

この、Idとnameを列挙したい場合、以下のようにします。

```cs

using System;
using JsDataParser.DataLoader;

namespace Sample
{
	internal class Program
	{
		private static void Main(string[] args)
		{
			dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");

			foreach ((dynamic key,dynamic value) elem in data)
			{
				Console.WriteLine($"Id:{elem.key} name:{elem.value.name}");
			}
		}
	}
}

```

また、`data[1]`の内容を列挙する場合も同様になります。

```cs

using System;
using JsDataParser.DataLoader;

namespace Sample
{
	internal class Program
	{
		private static void Main(string[] args)
		{
			dynamic data = DataLoader.LoadAsDynamic("SampleData.txt");

			foreach ((dynamic key,dynamic value) elem in data[1])
			{
				Console.WriteLine($"PrpertyName:{elem.key} Value:{elem}");
			}
		}
	}
}

```




## 制約事項

動的なので以下のような制約がつきます。

### 型変換が直感的では無い
スカラ値の場合はまぁまぁうまく行くのですが、配列だったりネストされたさむしんぐだと大体失敗します。

