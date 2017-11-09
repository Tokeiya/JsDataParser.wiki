# TypedMapper specifiction

## 探索手順

マップ先の探索は以下の手順とする｡

1. Attribute
1. LazyName

## Attribute

属性使って厳密に決めつける｡
Case sensitivityは有り｡

## Lazy name

js側の名前と､プロパティ､フィールドの名前をいい加減にマッチさせる｡
Case sensitivityは無し｡


## ValueTypesとCLRのTypeとのMatching priority

Name matchingが終了した後､Type matchingをする｡
Priorityは以下の通り｡

1. Equivalent
1. Implicit convertibility
1. Explicit convertibility
1. Upcast

また､配列に関しては以下の通り｡

1. Array
1. Ienumerable(Non generic)
