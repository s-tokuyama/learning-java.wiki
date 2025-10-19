`Stream API` :「コレクションや配列を宣言的に処理するための仕組み」

---

# 1. **フィルタリング（絞り込み）**

### 事例

* 顧客リストから「アクティブな顧客」だけ取り出す
* 商品リストから「在庫数が0」のものを除外する

```java
import java.util.*;
import java.util.stream.*;

public class FilteringSample {
  public static void main(String[] args) {
    record Customer(String name, boolean active) {}

    List<Customer> customers = List.of(
      new Customer("A", true),
      new Customer("B", false),
      new Customer("C", true)
    );

    // アクティブ顧客のみ抽出
    List<Customer> actives = customers.stream()
                                      .filter(c -> c.active())
                                      .toList();

    actives.forEach(System.out::println);
  }
}
```

---

# 2. **変換（マッピング）**

### 事例

* ユーザーオブジェクトから「メールアドレス」だけ抜き出す
* 商品オブジェクトから「価格（税込）」リストを作る

```java
import java.util.*;

public class MappingSample {
  public static void main(String[] args) {
    record Product(String name, int price) {}

    List<Product> products = List.of(
      new Product("Pen", 100),
      new Product("Book", 500)
    );

    // 税込価格リストに変換
    List<Integer> taxPrices = products.stream()
                                      .map(p -> (int)(p.price() * 1.1))
                                      .toList();

    System.out.println(taxPrices); // [110, 550]
  }
}
```

---

# 3. **集計（リダクション）**

### 事例

* 売上リストから「合計金額」を求める
* 配列から「最大値／最小値」を求める

```java
import java.util.*;

public class ReductionSample {
  public static void main(String[] args) {
    List<Integer> sales = List.of(100, 200, 300);

    int sum = sales.stream().mapToInt(Integer::intValue).sum();
    int max = sales.stream().mapToInt(Integer::intValue).max().orElse(0);

    System.out.println("sum=" + sum); // sum=600
    System.out.println("max=" + max); // max=300
  }
}
```

---

# 4. **グルーピング**

### 事例

* 社員リストを「部署ごと」にまとめる
* 商品リストを「価格帯ごと」に分類する

```java
import java.util.*;
import java.util.stream.*;

public class GroupingSample {
  public static void main(String[] args) {
    record Employee(String name, String dept) {}

    List<Employee> employees = List.of(
      new Employee("Taro", "Sales"),
      new Employee("Hanako", "Sales"),
      new Employee("Jiro", "Dev")
    );

    // 部署ごとにグルーピング
    Map<String, List<Employee>> grouped =
      employees.stream()
               .collect(Collectors.groupingBy(Employee::dept));

    System.out.println(grouped);
    // {Dev=[Employee[name=Jiro, dept=Dev]],
    //  Sales=[Employee[name=Taro, dept=Sales], Employee[name=Hanako, dept=Sales]]}
  }
}
```

---

# 5. **ソート**

### 事例

* 社員を「年齢順」に並べる
* 商品を「価格の安い順」に並べる

```java
import java.util.*;
import java.util.stream.*;

public class SortingSample {
  public static void main(String[] args) {
    record User(String name, int age) {}

    List<User> users = List.of(
      new User("A", 30),
      new User("B", 20),
      new User("C", 25)
    );

    List<User> sorted = users.stream()
                             .sorted(Comparator.comparing(User::age))
                             .toList();

    System.out.println(sorted);
  }
}
```

---

# 6. **重複除去・一意化**

### 事例

* 購入履歴から「購入した商品IDの一覧」を一意にする
* 入力文字列から「重複文字」を除去する

```java
import java.util.*;

public class DistinctSample {
  public static void main(String[] args) {
    List<String> history = List.of("pen", "book", "pen", "pen", "pencil");

    List<String> unique = history.stream()
                                 .distinct()
                                 .toList();

    System.out.println(unique); // [pen, book, pencil]
  }
}
```

---

# 7. **並列処理**

### 事例

* 大量の画像ファイルを並列で処理する
* 数百万件のデータから条件一致を探す

```java
import java.util.*;

public class ParallelSample {
  public static void main(String[] args) {
    List<Integer> bigList = new ArrayList<>();
    for (int i = 0; i < 1_000_000; i++) bigList.add(i);

    // 並列に偶数の合計を計算
    int sum = bigList.parallelStream()
                     .filter(i -> i % 2 == 0)
                     .mapToInt(Integer::intValue)
                     .sum();

    System.out.println(sum);
  }
}
```

---

## まとめ

* **フィルタリング**：条件に合うデータだけ残す
* **マッピング**：オブジェクトから必要な属性に変換
* **集計**：合計・最大・最小など
* **グルーピング**：カテゴリごとにまとめる
* **ソート**：順序を整える
* **重複除去**：ユニーク化
* **並列処理**：大量データを高速化
