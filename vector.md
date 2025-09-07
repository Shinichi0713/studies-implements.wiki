C++の `std::vector` は動的配列で、要素の追加や削除が簡単にできます。基本的なメソッドをまとめます。

---

## 1️⃣ 要素の追加

### `push_back`

末尾に要素を追加します。

```cpp
#include <vector>
#include <iostream>

int main() {
    std::vector<int> v;

    v.push_back(10);  // 10を末尾に追加
    v.push_back(20);

    for(int n : v) std::cout << n << " "; // 出力: 10 20
}
```

### `emplace_back`

`push_back` より効率的に、コンストラクタを直接呼んで追加します。

```cpp
struct Point { int x, y; };
std::vector<Point> points;
points.emplace_back(1, 2); // Point(1,2)を追加
```

### `insert`

任意の位置に要素を追加します。

```cpp
std::vector<int> v = {1,2,4};
v.insert(v.begin() + 2, 3); // インデックス2に3を挿入
// v = {1,2,3,4}
```

---

## 2️⃣ 要素の削除

### `pop_back`

末尾の要素を削除します。

```cpp
v.pop_back(); // 末尾の要素を削除
```

### `erase`

任意の位置や範囲の要素を削除します。

```cpp
v.erase(v.begin() + 1); // インデックス1の要素を削除
v.erase(v.begin(), v.begin() + 2); // インデックス0,1を削除
```

### `clear`

全ての要素を削除します。

```cpp
v.clear(); // vを空にする
```

---

## 3️⃣ サイズ関連

```cpp
v.size();    // 現在の要素数
v.empty();   // 空かどうか
v.capacity(); // 内部容量
```

---

💡 **ポイント**

* `push_back` / `emplace_back` で追加
* `pop_back` / `erase` / `clear` で削除
* `insert` で任意の位置に追加できる

