C++のプロジェクト構成は規模やビルドシステム（CMake, Visual Studio, Makefileなど）によって変わりますが、**メンテナンス性・可読性・再利用性**を意識した「ベストプラクティス」の基本形があります。

以下に整理します。

---

# 📂 C++プロジェクト構成のベストプラクティス

```
project_name/
├── CMakeLists.txt        # CMakeを使う場合のビルド設定
├── include/              # 公開ヘッダファイル（外部から使うインターフェース）
│   └── project_name/
│       ├── module1.hpp
│       ├── module2.hpp
│       └── ...
├── src/                  # 実装ファイル（.cpp）
│   ├── module1.cpp
│   ├── module2.cpp
│   └── main.cpp
├── tests/                # テストコード（ユニットテスト・統合テスト）
│   ├── test_module1.cpp
│   └── test_module2.cpp
├── docs/                 # ドキュメント (README, API仕様, 設計書など)
│   └── design.md
├── external/             # 外部ライブラリ（必要なら）
│   └── ...
├── scripts/              # ビルドやデプロイ用のスクリプト
│   └── build.sh
└── README.md             # プロジェクトの説明
```

---

## 🟢 重要な考え方

### 1. **`include/` と `src/` を分離する**

* **`include/`** → 外部に公開するインターフェース (`.hpp`, `.h`)
* **`src/`** → 実装 (`.cpp`)
  👉 これでライブラリとして再利用しやすくなります。

例：

```cpp
// include/project_name/module1.hpp
namespace project_name {
    void foo();
}
```

```cpp
// src/module1.cpp
#include "project_name/module1.hpp"
#include <iostream>

namespace project_name {
    void foo() {
        std::cout << "Hello from foo!" << std::endl;
    }
}
```

---

### 2. **CMake / ビルドシステムを整える**

C++プロジェクトは手動ビルドが大変なので、**CMakeが事実上の標準**。
例（基本の CMakeLists.txt）：

```cmake
cmake_minimum_required(VERSION 3.15)
project(project_name VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)

# インクルードパス
include_directories(include)

# ソースコードとヘッダをまとめてビルド
add_library(project_name
    src/module1.cpp
    src/module2.cpp
)

# 実行ファイル
add_executable(main src/main.cpp)
target_link_libraries(main project_name)
```

---

### 3. **テストを分離する**

* `tests/` ディレクトリを用意
* GoogleTest / Catch2 / doctest などを使うのが一般的

例（tests/test\_module1.cpp）:

```cpp
#include "project_name/module1.hpp"
#include <gtest/gtest.h>

TEST(Module1, FooWorks) {
    EXPECT_NO_THROW(project_name::foo());
}
```

---

### 4. **名前空間の統一**

* プロジェクト名で `namespace project_name { ... }` を作る
* グローバル名前空間の汚染を避ける

---

### 5. **外部依存を管理**

* `external/` に配置、または `find_package()` を使う
* vcpkg, Conan などのパッケージマネージャを利用すると便利

---

### 6. **ドキュメントを整える**

* `README.md` にビルド手順を書く
* `docs/` に設計やAPI仕様をまとめる
* Doxygenを使うとヘッダコメントから自動生成可能

---

## 🔑 まとめ

* `include/`（公開API）と `src/`（実装）を分ける
* CMakeで構成管理
* `tests/` でユニットテストを独立させる
* 名前空間を統一して整理
* 外部依存やドキュメントもディレクトリ単位で管理


