---
title: "Java面试|基础"
description: ""
pubDatetime: 2026-11-23T10:00:00+08:00
series: Java面试
tags: [java]
---

## 概念

> 了解 Java 的特点、优劣以及和其他语言的区别， JVM、JDK、JRE 三者的概念及关系，理解 Java 的参数传递（值传递）。

### Java的特点

#### 平台无关性

**Java 编译器把源代码编译为字节码（`bytecode`）`.class` 文件，而字节码可以在任何安装 JVM 的操作系统上运行**。 换言之，Java 支持跨平台，主要依赖于 JVM，通过 JVM 这一“中间层”实现了“一次编译，到处运行”。

需要注意：跨平台是 Java，不是 JVM。不同平台要安装不同版本的 JVM。

![java](https://cdn.xiaolincoding.com//picgo/1766932182349-87bbbed5-20b8-4273-9611-16a27d5e0895.png)

#### 面向对象

Java 严格面向对象编程。OOP 使得代码更易维护与重用，包括：类、对象、多态、抽象与封装。

#### 内存管理

Java 有**垃圾回收机制**，自动管类内存与回收不再使用的对象，从而减少内存泄漏与其他内存问题。

### Java 的优劣

优势：

1. 跨平台
2. OOP
3. 内存管理
4. 多线程支持
5. **强大的生态系统**，如：Spring生态、Hibernate，还有其他各种工具和库
6. 稳定性，版本更新注意向后兼容

劣势：

1. 性能，对比于：Cpp/Rust/Go
2. 语法繁琐，代码不够简洁，代码量大，拖慢开发节奏
3. 内存消耗，JVM本身占内存
4. 严格的面向对象

### JVM，JDK，JRE

![jdk-jre-jvm](https://cdn.xiaolincoding.com//picgo/image-20240725230247664.png)

#### JVM

Java 虚拟机，主要工作是解释自己的指令集（即字节码）并映射到本地的CPU指令集和OS的系统调用。

是**Java 程序运行的环境**。负责将 Java 字节码解释或编译生成机器码，执行程序。提供了内存管理、垃圾回收、安全性等功能，使 Java 具备跨平台特性。

#### JDK

Java 开发工具包。包含：JVM、编译器（javac）、调试器（jdb）等开发工具，以及一系列类库（如：Java标准库及开发工具库）。**JDK 提供开发、编译、调试和运行 Java 程序所需的全部工具与环境**。

#### JRE

Java 运行时环境，**Java 程序运行所需的最小环境**。包含：JVM 和一组 Java 类库，以支持 Java 程序运行。JRE 不包含开发工具，只提供运行所需的环境。

### Java 语言的执行方式（编译&解释）

![java执行](https://cdn.xiaolincoding.com//picgo/1715928000183-44fc6130-8abc-4f0b-8f6d-79de0ab09509.webp)

**编译**：Java 源代码先被 `javac` 编译为平台无关的字节码（`.class`）文件，这一步发生在程序运行之前。

**解释 / JIT**：JVM 启动后由解释器逐条解释执行字节码；同时 JVM 通过方法调用计数器和回边计数器识别热点代码，达到阈值后由 JIT 编译为本地机器码并缓存到 Code Cache 中，后续执行直接走机器码。

#### 编译型语言与解释性语言的区别

| 对比维度 | 编译型语言                                                   | 解释型语言                                                   |
| :------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 执行原理 | 运行前，**一次性把全部源代码编译成目标平台机器码**，生成独立可执行文件 | 运行时，**解释器逐行读取、翻译并执行源代码**，一般不生成独立可执行文件 |
| 执行速度 | 快，直接执行机器码                                           | 相对较慢，边解释边执行                                       |
| 跨平台性 | 差，编译产物绑定目标硬件 / 系统平台                          | 好，只要对应平台有解释器就可以运行                           |
| 典型代表 | C、C++                                                       | Python、JavaScript                                           |

> 注：**Java 属于混合模式，先编译为字节码，再由 JVM 解释 / JIT 执行**

### Java 的参数传递

Java 参数传递只有**值传递**，不存在真正的“引用传递”。

**值传递（Pass by Value）：传递实际值的副本，适用于基本数据类型**（`int`、`char`等），修改方法内的参数副本，不影响原变量。

```java title="基本数据类型"
public static void main(String[] args) {
    int num = 10;
    changeValue(num);
    System.out.println(num); // 输出 10（原变量未被修改）
}

public static void changeValue(int a) {
    a = 20; // 仅修改副本
}
```

![Java值传递基本类型](./java-pass-by-value-01.excalidraw)

Java 引用传递的误解：本质依旧为值传递。

**对于对象（引用类型），传递对象引用的副本（不是对象本身，是对象的地址值）**。两个引用（原引用与副本）指向同一个对象。因此，通过副本修改对象，会影响原对象。当然，修改副本的指向（如重新赋值），不会影响原引用的指向。

```java title="引用类型"
public class Person {
    String name;
    Person(String name) { this.name = name; }
}

public static void main(String[] args) {
    Person p = new Person("Alice");
    changeName(p);
    System.out.println(p.name); // 输出 "Bob"（对象内部被修改）
    
    changeReference(p);
    System.out.println(p.name); // 仍输出 "Bob"（原引用指向未变）
}

// 修改对象内部数据
public static void changeName(Person obj) {
    obj.name = "Bob"; // 副本和原引用指向同一个对象
}

// 修改副本的指向（不影响原引用）
public static void changeReference(Person obj) {
    obj = new Person("Charlie"); // 副本指向新对象，原引用仍指向旧对象
}
```

![Java引用类型值传递](./java-pass-by-value-02.excalidraw)

简而言之，Java 的参数传递为**值传递**：

- **基本类型传递“值的副本”，修改副本不影响原值；**

- **引用类型传递“引用的副本”，通过副本可修改对象内容，但无法改变原引用的指向。**

## 数据类型

> 数据类型，类型转换的方式与问题，int与long，BigDecimal与double，装箱与拆箱，Integer与int，Integer缓存

![数据类型](https://cdn.xiaolincoding.com//picgo/1715930632378-7f03a5ae-3364-41d4-88a8-428997d543dd.png)

### 八个基本数据类型

| 数据类型  | 占用大小（字节）              | 位数       | 取值范围                                                     | 默认值   | 描述                                                         |
| --------- | ----------------------------- | ---------- | ------------------------------------------------------------ | -------- | ------------------------------------------------------------ |
| `byte`    | 1                             | 8          | -128（$-2^7$） 到 127（$2^7 - 1$）                           | 0        | 是最小的整数类型，适合用于节省内存，例如在处理文件或网络流时存储小范围整数数据。 |
| `short`   | 2                             | 16         | -32768（$-2^{15}$） 到 32767（$2^{15} - 1$）                 | 0        | 较少使用，通常用于在需要节省内存且数值范围在该区间的场景。   |
| `int`     | 4                             | 32         | -2147483648（$-2^{31}$） 到 2147483647（$2^{31} - 1$）       | 0        | 最常用的整数类型，可满足大多数日常编程中整数计算的需求。     |
| `long`    | 8                             | 64         | -9223372036854775808（$-2^{63}$） 到 9223372036854775807（$2^{63} - 1$） | 0L       | 用于表示非常大的整数，当 `int` 类型无法满足需求时使用，定义时数值后需加 `L` 或 `l`。 |
| `float`   | 4                             | 32         | -3.4028235E38 到 3.4028235E38                                | 0.0f     | 单精度浮点数，用于表示小数，精度相对较低，定义时数值后需加 `F` 或 `f`。 |
| `double`  | 8                             | 64         | -1.7976931348623157E308 到 1.7976931348623157E308            | 0.0d     | 双精度浮点数，精度比 `float` 高，是 Java 中表示小数的默认类型。 |
| `char`    | 2                             | 16         | '\u0000'（0） 到 '\uffff'（65535）                           | '\u0000' | 用于表示单个字符，采用 Unicode 编码，可表示各种语言的字符。  |
| `boolean` | 无明确字节大小（理论上 1 位） | 无明确位数 | `true` 或 `false`                                            | `false`  | 用于逻辑判断，只有两个取值，常用于条件判断和循环控制等逻辑场景。 |

注意：`Float.MIN_VALUE` / `Double.MIN_VALUE` 表示的是**最小正非零值**（如 `1.4E-45`），并不是负的最小值；浮点类型的最小负值是 `-MAX_VALUE`。

注意：

- Java八种基本数据类型的字节数：1字节(byte、boolean)、 2字节(short、char)、4字节(int、float)、8字节(long、double)
- 浮点数的默认类型为double（如果需要声明一个常量为float型，则必须要在末尾加上f或F）
- 整数的默认类型为int（声明 Long 型在末尾加上l或者L）
- 八种基本数据类型的包装类：除了 char 的是 Character、int 类型的是 Integer，其他都是首字母大写
- char 类型是无符号的，不能为负，所以是0开始的

### 数据类型转换方式

#### 自动类型转换（隐式转换）

当目标类型的范围**大于**源类型时，Java 会自动将源类型转换为目标类型，不需要显式的类型转换。

例如，将`int`转换为`long`、将`float`转换为`double`等。

#### 强制类型转换（显式转换）

当目标类型的范围**小于**源类型时，需要使用强制类型转换将源类型转换为目标类型。这**可能导致数据丢失或溢出**。

例如，将`long`转换为`int`、将`double`转换为`int`等。

语法为：$目标类型\ 变量名 = (目标类型) 源类型$。

```java title="示例"
long longValue = 100L;
int intValue = (int) longValue; // 强制类型转换，可能会有数据丢失或溢出
```

#### 字符串转换

Java 提供了**将字符串表示的数据转换为其他类型数据**的方法。

例如：

- 将字符串转换为整型`int`，可以使用`Integer.parseInt()`方法；
- 将字符串转换为浮点型`double`，可以使用`Double.parseDouble()`方法等。

#### 数值之间的转换

Java 提供了一些数值类型之间的转换方法，如将整型转换为字符型、将字符型转换为整型等。

这些转换方式可以通过类型的包装类来实现，例如`Character`类、`Integer`类等提供了相应的转换方法。

### 类型转换的问题

#### 基本数据类型转换的问题

小范围数据类型赋值给大范围时，自动进行类型转换，此种转换通常是安全的。

但反过来，会发生**数据溢出或精度损失**的问题。

- **数据溢出**：

  当大范围数据类型赋值给小范围数据类型，即目标类型无法容纳原数据，就发生数据溢出；

  例如：`byte`类型取值范围`-128~127`，$$$300_{十进制}=00000001\ 00101100_{二进制}$$$，强转为 `byte`时，丢弃高位字节，保留低位即`00101100`也就是十进制的44。

- **精度损失**：

  在进行浮点数类型转换时，可能发生精度丢失。由于浮点数的表示方式不同，将一个单精度浮点数(`float`)转换为双精度浮点数(`double`)时，精度可能会损失，如果 double 转换为 int 也会发生精度损失的问题。

#### 对象引用转换的问题

向上转型是自动进行且安全的，如：

```java
class Animal {}
class Dog extends Animal {}

Dog dog = new Dog();
Animal animal = dog; // 自动向上转型
```

但向下转型需要手动进行，且存在风险。

如果父类对象实际上并不是目标子类的实例，在转型时就会抛出异常`ClassCastException`：

```java
Animal animal = new Animal();
Dog dog = (Dog) animal; // 运行时抛出ClassCastException
```

原因在于：Java 的对象在运行时会记录其真实类型，当进行向下转型时，Java 会检查对象的实际类型是否与目标类型兼容。如果不兼容，就会抛出`ClassCastException`。

解决方式：需要使用 `instanceof` 检查：

```java
if (animal instanceof Dog) {
    Dog dog = (Dog) animal; // 只有确认animal是Dog的实例时才进行转型
}
```

### BigDecimal与double

**金额这类要求十进制计算准确的场景，一般使用 BigDecimal，因为double不能精确表示很多十进制小数**。

double 使用二进制浮点数表示数值，无法用有限位数准确表示 0.1，0.2这些数，只能保存近似值，导致计算时可能出现误差。

BigDecimal 可以理解为用一个任意精度整数和一个scale来表示十进制数，比如1.23可以表示为123乘以10的-2次方。这样可以准确保存十进制数值，并按指定规则进行运算。

#### BidDecimal 注意事项

1. **创建对象时避免直接传double**：

   `new BigDecimal(0.1)`会把 double 已经存在的近似值转换成 BigDecimal，不能得到精确十进制 0.1，所以一般使用字符串构造；

   如果数据本来就是 double，可以使用 `BigDecimal.valueOf()`，它会通过 double 的字符串表示来构造。

   但`valueOf`不能修复之前浮点运算产生的误差，比如先算`0.1 + 0.2`再传进去，得到的仍然是`0.30000000000000004`。

   所以金额最好从输入和存储环节就使用明确的十进制表示。

2. **除法需要考虑舍入规则**：

   BigDecimal 并不代表所有计算都能得到有限位数的精确结果。比如1除以3，如果要求精确结果，又没有指定舍入规则，就会抛出`ArithmeticException`。保留几位小数、采用哪种舍入规则，需要根据业务约定。

   ```java
   BigDecimal result = BigDecimal.ONE.divide(
       new BigDecimal("3"), 2, RoundingMode.HALF_UP
   );
   System.out.println(result); // 0.33，保留两位小数，按HALF_UP舍入
   ```

3. **比较数值时区分equals和compareTo**：

   equals会同时比较数值和scale，而compareTo只比较数值大小：

   ```java
   BigDecimal x = new BigDecimal("1.0");
   BigDecimal y = new BigDecimal("1.00");
   
   System.out.println(x.equals(y));       // false，scale不同
   System.out.println(x.compareTo(y));   // 0，数值相等
   ```

   所以，如果只是判断金额数值是否相等，一般使用`compareTo(...) == 0`。

   另外，BigDecimal是不可变对象，add、subtract等方法返回的是计算结果，需要接住返回值。

### 装箱与拆箱

装箱（Boxing）和拆箱（Unboxing）是将**基本数据类型和对应的包装类之间进行转换**的过程。

```java
Integer i = 10;  //装箱
int n = i;   //拆箱
```

#### 自动装箱

自动装箱主要发生在两种情况，一种是**赋值时**，另一种是在**方法调用时**。

1. 赋值时：最常见的一种情况，在Java 1.5以前我们需要手动地进行转换，而现在所有的转换都是由编译器来完成。

   ```java
   //before autoboxing
   Integer iObject = Integer.valueOf(3);
   int iPrimitive = iObject.intValue();
   
   //after java5
   Integer iObject = 3; //autoboxing - primitive to wrapper conversion
   int iPrimitive = iObject; //unboxing - object to primitive conversion
   ```

2. 方法调用时：在方法调用时，可以传入原始数据值或者对象，同样编译器会帮我们进行转换。

   ```java
   public static Integer show(Integer iParam){
      System.out.println("autoboxing example - method invocation i: " + iParam);
      return iParam;
   }
   
   //autoboxing and unboxing in method invocation
   show(3); //autoboxing
   int result = show(3); //unboxing because return type of method is Integer
   ```

   show方法接受Integer对象作为参数，当调用`show(3)`时，会将int值转换成对应的Integer对象，这就是自动装箱；show方法返回Integer对象，而`int result = show(3);`中result为int类型，所以这时候发生自动拆箱操作，将show方法的返回的Integer对象转换成int值。

**弊端**：在一个循环中进行自动装箱操作的情况，如下面的例子就会创建多余的对象，影响程序的性能。

```java
Integer sum = 0; 
for(int i=1000; i<5000; i++) { sum+=i; } 
```

`sum = sum + i`，`+`这个操作符不适用于Integer对象，首先sum进行自动拆箱操作，进行数值相加操作，最后发生自动装箱操作转换成Integer对象。其内部变化如下：

```java
int result = sum.intValue() + i; 
Integer sum = Integer.valueOf(result); 
```

由于这里声明的 sum 为 Integer 类型，自动装箱实际上由编译器替换为 `Integer.valueOf(...)` 调用，命中 `IntegerCache`（默认 -128~127）时会复用缓存对象，但本例中循环值都已超出缓存范围，因此会创建将近 4000 个 Integer 对象，降低程序性能并加重 GC 负担。

因此，在编程时需要注意：正确声明变量类型，避免因为自动装箱引起性能问题

> 另外，`new Integer(int)` 自 JDK 9 起已被 `@Deprecated`，应统一使用 `Integer.valueOf(int)` 或直接自动装箱

### Integer与int

#### Integer的作用

Integer是int类型的包装类，就是把一个int值包装成对象。**最主要的作用，是让整数也能用在需要对象的地方。**

1. **泛型和集合中的应用**

   Java中的**泛型类型参数不能直接使用基本数据类型**，所以，当把整数放进ArrayList、HashMap这些集合里时，就需要用到Integer。

2. **表示没有值的情况**

   Integer可以用`null`表示“没有值”，而int不能；但要注意：**Integer为null时不能自动拆箱，否则会抛出`NullPointerException`**。

3. **提供处理整数的方法**

   比如字符串转整数、整数转字符串、进制转换等，且都是静态方法，**调用它们不需要先创建Integer对象**。

   ```java
   int num = Integer.parseInt("123");       // 字符串转int
   String str = Integer.toString(123);      // int转字符串
   String hex = Integer.toHexString(255);   // 转十六进制，结果为"ff"
   ```

#### Integer vs. int

| 对比维度    | int（基本类型）              | Integer（包装类，引用类型）                                  |
| ----------- | ---------------------------- | ------------------------------------------------------------ |
| 类型归属    | 基本数据类型                 | 引用类型，是 `int` 的包装类                                  |
| 实例化      | 无需 new，直接定义使用       | 本质是对象，需要实例化；Java5 + 支持自动装箱，不用手动 new   |
| 默认值      | 0                            | null                                                         |
| 内存 & 性能 | 直接存数值，开销小，运算更快 | 对象存储，有对象头额外内存开销，速度弱于 int                 |
| 装箱拆箱    | -                            | 支持**自动装箱（int → Integer）、自动拆箱（Integer → int）** |
| 空指针风险  | -                            | 值为 `null` 时进行自动拆箱，直接抛出 `NullPointerException`  |
| 适用场景    | 普通数值运算、局部变量       | 泛型、集合（List/Map 不能放基本类型）、需要支持空值标识、作为对象传参 |

#### int类型保留的原因

包装类是引用类型，对象的引用和对象本身分开存储；对于基本类型数据，变量对应的内存块直接存储数据本身。

因此，基本类型数据在读写效率方面，比包装类高效。

此外，在64位JVM上，在开启引用压缩的情况下，一个Integer对象占用16个字节的内存空间，而一个int类型数据只占用4字节的内存空间，前者对空间的占用是后者的4倍。

总而言之，**不管是读写效率，还是存储效率，基本类型都比包装类高效**。

#### Integer缓存

Integer内部有一个**`IntegerCache`**，用来缓存一部分常用整数对应的Integer对象。

**通过Integer.valueOf创建这些数值的对象时，会直接复用缓存，而不是每次都创建新对象。**

Integer.valueOf至少会缓存-128到127。HotSpot默认的缓存范围也是-128到127，缓存上限可以通过JVM参数调整。

自动装箱会调用Integer.valueOf，所以也会用到缓存：

```java
Integer a = 127;
Integer b = 127;
System.out.println(a == b); // true，复用了同一个缓存对象

Integer c = 128;
Integer d = 128;
System.out.println(c == d); // 默认缓存范围下为false
System.out.println(c.equals(d)); // true，比较的是整数值
```

如果显式使用`new Integer(...)`，则会创建新对象，不会复用IntegerCache。这个构造方法从Java 9开始已被标记为过时，**正常创建Integer应当使用`Integer.valueOf()`或者自动装箱**。

一个易混淆情况的说明，Integer与int的比较：

```java
Integer num = 128;
System.out.println(num == 128); // true，num先拆箱，再比较int值
```

但若 num 为 null，则该比较在自动拆箱时会抛出 `NullPointerException`。实际开发中，**比较两个Integer的数值一般使用`equals`**，需要兼容 null  时则可使用 `Objects.equals`。

Integer缓存的主要目的是<u>减少常用小整数的重复对象分配，节省内存</u>。

## 面向对象

> OOP定义及其三大特性，Java中的多态体现与作用，面向对象编程六大设计原则，重写与重载，抽象类与普通类，抽象类与接口，静态变量与静态方法，非静态内部类与静态内部类……

### 如何理解OOP？

面向对象是一种编程范式，它**将现实世界中的事物抽象为对象**，对象具有属性（称为字段或属性）和行为（称为方法）。面向对象编程的设计思想是以对象为中心，通过对象之间的交互来完成程序的功能，具有灵活性和可扩展性，通过封装和继承可以更好地应对需求变化。

Java面向对象的三大特性包括：**封装、继承、多态**：

- **封装**：指将对象的属性（数据）和行为（方法）结合在一起，对外隐藏对象的内部细节，仅通过对象提供的接口与外界交互。封装的目的是增强安全性和简化编程，使得对象更加独立。
- **继承**：是一种可以使得子类自动共享父类数据结构和方法的机制。它是代码复用的重要手段，通过继承可以建立类与类之间的层次关系，使得结构更加清晰。
- **多态**：指允许不同类的对象对同一消息作出响应。即同一个接口，使用不同的实例而执行不同操作。多态性可以分为编译时多态（重载）和运行时多态（重写）。它使得程序具有良好的灵活性和扩展性。

### 多态体现在哪些方面？

- **方法重载：**
  - 指**同一类中可以有多个同名方法**，它们**具有不同的参数列表**（参数类型、数量或顺序不同）。虽然方法名相同，但根据传入的参数不同，编译器会在编译时确定调用哪个方法。
  - 示例：对于一个 `add` 方法，可以定义为 `add(int a, int b)` 和 `add(double a, double b)`。
- **方法重写：**
  - 指**子类能够提供对父类中同名方法的具体实现**。在运行时，JVM会根据对象的实际类型确定调用哪个版本的方法。这是实现多态的主要方式。
  - 示例：在一个动物类中，定义一个 `sound` 方法，子类 `Dog` 可以重写该方法以实现 `bark`，而 `Cat` 可以实现 `meow`。
- **接口与实现：**
  - 多态也体现在接口的使用上，多个类可以实现同一个接口，并且用接口类型的引用来调用这些类的方法。这使得程序在面对不同具体实现时保持一贯的调用方式。
  - 示例：多个类（如 `Dog`, `Cat`）都实现了一个 `Animal` 接口，当用 `Animal` 类型的引用来调用 `makeSound` 方法时，会触发对应的实现。
- **向上转型和向下转型：**
  - 在Java中，可以使用父类类型的引用指向子类对象，这是向上转型。通过这种方式，可以在运行时期采用不同的子类实现。
  - 向下转型是将父类引用转回其子类类型，但在执行前需要确认引用实际指向的对象类型以避免 `ClassCastException`。

### 多态解决了什么问题？（多态的作用）

多态可以**提高代码的扩展性和复用性**，是很多设计模式、设计原则、编程技巧的代码实现基础。比如策略模式、基于接口而非实现编程、依赖倒置原则、里式替换原则、利用多态去掉冗长的 if-else 语句等等。

### 面向对象的设计原则有哪些？

面向对象编程中的六大原则：

- **单一职责原则（SRP）**：一个类应该只有一个引起它变化的原因，也就是**一个类只承担一项职责**。 
  例子：员工类只负责维护员工基础信息，不兼任薪资计算、考勤统计这类无关职责，职责变更互不干扰。
- **开放封闭原则（OCP）**：软件实体（类、方法、模块等）应当**对扩展开放，对修改关闭**。 
  例子：定义图形抽象接口，新增圆形、三角形时新增实现类，不需要改动原有图形接口和已有业务代码。
- **里氏替换原则（LSP）**：**子类对象应当可以替换所有父类对象**，替换后原有程序行为符合预期。 
  例子：现实中正方形属于矩形，但矩形支持宽、高独立修改；若正方形继承矩形，修改宽时高同步变化，原有操作矩形的代码运行结果异常，这就是违反该原则。
- **接口隔离原则（ISP）**：客户端不应当依赖它不需要的接口，**接口要小而专一**，避免臃肿大接口。 
  例子：不要把飞行、游泳、进食全部放在同一个动物接口，拆分出多个细粒度接口，类只实现自身具备能力的接口，不用空实现无关方法。
- **依赖倒置原则（DIP）**：**高层模块不依赖低层模块，二者都依赖抽象；抽象不依赖细节，细节依赖抽象**。 
  例子：业务服务层不直接 new MySQL 实现类，而是依赖数据访问抽象接口，通过注入不同实现切换数据库，无需修改上层业务代码。
- **最少知识原则（迪米特法则，LoD）**：**一个对象应当对其他对象保持最少了解，只和自己的直接朋友通信**。 
  例子：A 类需要 C 的数据，不要让 A 越过 B 直接访问 B 内部的 C 对象，由 B 提供方法封装查询，降低对象之间的耦合。

### 重载与重写

**重载是同名方法的参数列表不同；重写是子类重新实现父类的方法。**它们最大的区别，是方法选择发生的时机不同。

#### Overloading

```java
class Calculator {
    public int add(int a, int b) {
        return a + b;
    }

    public double add(double a, double b) {
        return a + b;
    }
}
// `add(1, 2)`匹配int参数的方法，
// `add(1.0, 2.0)`匹配double参数的方法
```

重载**可发生在同一个类中，也可涉及继承得到的方法**。方法名相同，但参数列表（参数类型、数量与顺序）不同，**编译器**会根据调用时的参数与声明类型选择对应方法。

> 注意：**不能只靠返回类型不同来重载方法**。如果方法名和参数列表相同，只修改返回类型，编译器会认为方法重复。

#### Overriding

重写**发生在继承关系中**。子类对父类可被重写的实例方法提供新的实现，方法名和参数列表保持一致。调用时，**JVM** 会根据对象的实际类型执行对应的实现。

```java
class Parent {
    public Number getValue() {
        return 1;
    }
}

class Child extends Parent {
    @Override
    public Integer getValue() {
        return 2;
    }
}
```

```java
Parent obj = new Child();
System.out.println(obj.getValue()); // 输出2，执行的是Child的方法
```

这里子类返回Integer，父类返回Number，也是合法的重写，因为Integer是Number的子类，这叫**协变返回类型**。

更精确的说，协变返回类型（Covariant Return Type），指**子类重写父类方法时，允许子类方法的返回类型是父类方法返回类型的子类型。**该特性从从 Java 5开始支持。

**重写的限制**：

- 返回类型如果是基本类型或者void，要与父类一致；如果是引用类型，可以与父类相同，也可以是父类返回类型的子类型。

- 访问权限不能比父类更严格，比如父类是public，子类不能改成protected。

- 不能新增父类方法没有声明的受检异常，也不能把受检异常的范围扩大，但可以不抛或者抛更具体的受检异常。

- final方法不能重写，private方法不被子类继承；static方法属于类，子类的同名同参数静态方法属于隐藏，不是重写。

  ```java title="static例子" collapse={2-21}
  class Animal {
      public static void sound() {
          System.out.println("Animal");
      }
  }
  
  class Dog extends Animal {
      public static void sound() {
          System.out.println("Dog");
      }
  }
  
  // 类名直接调用
  Animal.sound(); // Animal
  Dog.sound();    // Dog
  
  // 用引用调用静态方法（不推荐，但语法允许）
  Animal a = new Dog();
  a.sound(); // 输出 Animal！不是 Dog
  // 这里 a 的引用类型是 Animal，虽然实际对象是 Dog，但静态方法是隐藏（hide），不是重写，不会触发多态。
  // 编译器直接根据引用类型绑定静态方法，和 `new` 出来的对象是谁无关。
  ```

`@Override`不是重写成立的必要条件，但建议加上，让编译器帮我们检查方法是否真的重写成功，避免把参数写错后变成了重载。

总的来说，重载主要是**在编译时**确定调用哪个签名的方法，而重写是**在运行时**确定这个方法执行哪个类的实现。

### 抽象类与普通类

抽象类使用 `abstract` 修饰，它和普通类核心差异整理如下：

| 对比维度 | 普通类                                          | 抽象类（abstract class）                                     |
| -------- | ----------------------------------------------- | ------------------------------------------------------------ |
| 实例化   | 可以直接 new 实例化对象                         | **不能直接实例化**，仅能被子类继承                           |
| 方法形态 | 所有方法都必须有具体实现                        | 既可以有带实现的普通方法，也可以包含**没有方法体的抽象方法** |
| 继承规则 | 单继承（extends），可实现多个接口（implements） | 同样单继承（extends），可实现多个接口（implements），继承规则和普通类一致 |
| 定位用途 | 独立完整实体，可直接拿来创建对象使用            | 作为模板基类，用来定义子类通用规范，交由子类去扩展实现抽象方法 |

> 注意：如果抽象类里面**没有写任何抽象方法**，依然是抽象类，照样不能实例化；只要类里面存在抽象方法，这个类就必须声明为 abstract。

### 抽象类与接口

#### 两者的特点：

- 抽象类用于**描述类的共同特性和行为**，可以有成员变量、构造方法和具体方法。适用于**有明显继承关系**的场景。
- 接口用于**定义行为规范**，可以多实现，只能有常量和抽象方法（Java 8 以后可以有默认方法和静态方法）。适用于**定义类的能力或功能**。

#### 两者的区别：

| 对比维度          | 抽象类（abstract class）                                     | 接口（interface）                                            |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 继承 / 实现关键字 | 使用 `extends` 继承                                          | 使用 `implements` 实现                                       |
| 多实现限制        | 一个类只能继承**一个**抽象类（单继承）                       | 一个类可以**同时实现多个接口**，间接实现多重继承             |
| 方法形态          | 可以有抽象方法（无实现），也可以有普通实例方法、静态方法，都支持写方法体 | Java 8 前：只有 public abstract **抽象方法**；Java8+：支持 **default、static** 带体方法；Java9+：支持 **private** 私有辅助方法 |
| 访问权限          | 成员默认是包访问权限（default）；抽象方法不能被 private、static、synchronized、native 等修饰 | 抽象方法默认 `public abstract`；default/static 方法默认 public；Java9 可定义 private 方法 |
| 成员变量          | 可以定义实例变量、静态变量，变量可以修改                     | 只能是常量，默认 `public static final`，必须初始化、不可修改 |

### 抽象类能被 final 修饰吗？

**不能**。Java中抽象类用来被继承，而 final 修饰符用于禁止类被继承或方法被重写，所以abstract与final互斥，不可同时使用。

### 静态变量与静态方法

在 Java 中，**静态变量和静态方法是与类本身关联**，而不是与类的实例（对象）关联。它们**在内存中只存在一份**，可以被类的所有实例共享。

#### 静态变量

静态变量（也称为类变量）是在类中使用`static`关键字声明的变量。它们属于类而不是任何具体的对象。主要的特点：

- **共享性**：所有该类的实例共享同一个静态变量。如果一个实例修改了静态变量的值，其他实例也会看到这个更改。
- **初始化**：静态变量在类被加载时初始化，只会对其进行一次分配内存。
- **访问方式**：静态变量可以直接通过类名访问，也可以通过实例访问，但推荐使用类名。

#### 静态方法

静态方法是在类中使用`static`关键字声明的方法。类似于静态变量，静态方法也属于类，而不是任何具体的对象。主要的特点：

- **无实例依赖**：静态方法可以在没有创建类实例的情况下调用。对于静态方法来说，不能直接访问非静态的成员变量或方法，因为静态方法没有上下文的实例。
- **访问静态成员**：静态方法可以直接调用其他静态变量和静态方法，但不能直接访问非静态成员。
- **多态性**：静态方法不支持重写（Override），但可以被隐藏（Hide）。

#### 使用场景

- **静态变量**：常用于**需要在所有对象间共享的数据**，如计数器、常量等。
- **静态方法**：常用于助手方法（utility methods）、获取类级别的信息或者是没有依赖于实例的数据处理。

### 非静态内部类和静态内部类

| 对比项         | 非静态内部类（成员内部类）                                   | 静态内部类（静态嵌套类）                                     |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 依赖关系       | 依赖外部类实例                                               | 不依赖外部类实例                                             |
| 实例化方式     | 必须先创建外部类实例，再创建内部类对象：`Outer outer = new Outer();``Outer.Inner inner = outer.new Inner();` | 可直接独立实例化：`Outer.StaticInner inner = new Outer.StaticInner();` |
| 访问外部类成员 | 可直接访问外部类静态、实例成员（含私有）                     | 只能直接访问外部类静态成员；访问外部类实例成员，必须拿到外部类实例引用 |
| 定义静态成员   | Java 16 之前，不能定义静态成员；Java16 + 放宽                | 可以正常定义静态变量、静态方法                               |
| 隐含引用       | 持有外部类的隐式引用`Outer.this`                             | 没有外部类的隐式引用                                         |
| 使用场景       | 需要和外部实例强绑定、回调、封装实例关联逻辑                 | 工具类、辅助数据类（如 Builder、DTO），不绑定外部实例        |

> 豆包解释：[Java非静态与静态内部类详解](https://www.doubao.com/thread/xdhhHi4KXxHmBvA8p) 

#### 非静态内部类可以直接访问外部方法，编译器是怎么做到的？

```java
public class Outer {
    private void outerMethod() {
        System.out.println("外部类实例方法");
    }

    // 非静态成员内部类
    class Inner {
        public void innerFunc() {
            // 表面：直接调用外部方法
            outerMethod();
            // 编译器实际改写为：Outer.this.outerMethod();
        }
    }

    public static void main(String[] args) {
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();
        inner.innerFunc();
    }
}
```

非静态内部类可以直接访问外部类的实例方法、实例变量，底层核心原理：**编译器会为非静态内部类隐式维护一个指向外部类实例的引用**。

在编译阶段，编译器会做两件关键事情：

1. 给非静态内部类自动添加一个成员变量，用来保存外部类实例的引用（也就是我们代码里隐式的 `Outer.this`，字节码里名字是 `this$0`）；
2. 改写非静态内部类的构造方法，**默认把外部类实例作为参数传入构造器**，在内部类对象创建的时候，把外部实例引用赋值给这个隐式成员。

当你在内部类中直接调用外部类的实例方法时，编译器会把这条调用语句改写，通过这个提前存好的外部实例引用去发起方法调用。这就是我们看起来 “不用拿到外部对象，就能直接访问外部实例成员” 的本质。

> 补充区分：静态内部类不会生成这个隐式外部引用，因此无法直接访问外部类的实例成员，必须手动传入外部类对象引用。

>  ⚠这个隐式引用 `this$0` 是强引用。如果内部类对象长期存活，外部类实例就无法被 GC 回收，很容易出现内存泄漏。

进一步看看，编译后会生成两个 class 文件：`Outer.class`、`Outer$Inner.class`。而反编译 `Outer$Inner.class`：

```java
// 反编译结果
class Outer$Inner {
  // 编译器自动合成的字段：保存外部类实例的强引用 this$0
  final Outer this$0;

  // 编译器改写后的构造方法，自动接收外部类实例 Outer
  Outer$Inner(Outer this$0) {
    this.this$0 = this$0;
  }

  public void innerFunc() {
    // 这里不是凭空调用，是通过 this$0 调用外部方法
    this.this$0.outerMethod();
  }
}
```

## 关键字

> final，static

### final

final主要用来修饰类、方法和变量，分别表示**不能继承、不能重写、不能再次赋值**。

#### 修饰类

final修饰的类不能被继承，比如String就是final类。这样可以避免子类重写方法，改变这个类原本的行为。

不过，**类被final修饰，不代表它的对象就一定不可变**。如果类里还有可以修改字段的方法，对象的内容仍然可以改变。

#### 修饰方法

final修饰的方法不能被子类重写，但可以正常被继承和调用，也可以定义不同参数列表的同名方法，也就是重载。

比如Object的getClass方法就是final方法，子类不能通过重写改变它返回对象实际类型的行为。

#### 修饰变量

final变量只能被赋值一次。局部变量必须在使用前完成赋值；final实例字段可以在声明、实例初始化块或者构造方法中赋值，但必须保证构造完成时已经赋值，而且不能重复赋值。

对于基本类型，不能再改变变量保存的值；对于引用类型，不能再让变量指向另一个对象，但对象内部的数据可能仍然可以修改：

```java
final int num = 10;
// num = 20; // 编译不通过

final StringBuilder builder = new StringBuilder("Hello");
builder.append(" World"); // 可以，修改的是对象内部的内容
// builder = new StringBuilder(); // 编译不通过，不能重新赋值
```

另外，final变量不一定都是编译期常量。只有基本类型或者String类型的final变量，并且使用常量表达式初始化，才是Java所说的常量变量。比如`final int num = 10`是，但`final int num = getNum()`不是。

#### 为什么String是不可变的？

String不可变不是只靠类上的final。它还把内部存储封装起来，不提供修改自身内容的公开方法，构造和对外传递数据时也会避免把可修改的内部存储直接暴露出去。final类主要是防止子类通过继承改变这些行为。

所以，设计不可变对象时，需要同时考虑字段、可变成员的防御性拷贝和对外接口，不能只给类或者引用加一个final就认为完成了。

### static

`static` 关键字主要用于修饰类的成员（变量、方法、代码块）和内部类，其核心作用是**将成员与类本身关联，而非与类的实例（对象）关联**。

#### 1、修饰变量

被 `static` 修饰的变量属于类本身，而非类的某个实例。所有对象共享同一份静态变量，内存中只存在一份副本。可以通过 `类名.变量名` 直接访问，无需创建对象（也可通过对象访问，但不推荐）。

通常用于存储所有对象共享的数据，如常量、计数器等。

#### 2、修饰方法

静态方法属于类，不属于任何实例，因此静态方法**不能直接访问类中的非静态成员（变量 / 方法）**（因为非静态成员依赖于对象存在），但可以访问静态成员。通过 `类名.方法名` 直接调用，无需创建对象。

通常用于工具类方法（如 `Math.random()`）、工厂方法等，不需要依赖对象状态即可完成操作。

#### 3、修饰代码块

静态代码块在**类初始化阶段**（即执行 `<clinit>` 时）执行，且只执行一次（优于对象构造方法），用于初始化静态变量或执行类级别的预处理操作。

JVM 的类生命周期为：加载 → 链接（验证、准备、解析）→ 初始化，静态代码块属于"初始化"阶段而非"加载"阶段。

多个静态代码块按定义顺序执行，且先于非静态代码块和构造方法。

#### 4、修饰内部类

静态内部类不依赖于外部类的实例，可以独立存在，**不能直接访问外部类的非静态成员**（需通过外部类实例访问）。

当内部类与外部类的实例无关时使用，避免内部类持有外部类的引用导致的内存泄漏。

## 拷贝问题（深/浅）

> 深拷贝与浅拷贝的区别，实现深拷贝的三种方法

### 区别

![示例](https://cdn.xiaolincoding.com//picgo/1720683675376-c5af6668-4538-479f-84e8-42d4143ab101.webp)

- **浅拷贝**指：<u>只复制对象本身和其内部的值类型字段，但不会复制对象内部的引用类型字段</u>。换句话说，浅拷贝只是创建一个新的对象，然后将原对象的字段值复制到新对象中，但如果原对象内部有引用类型的字段，只是将引用复制到新对象中，两个对象指向的是同一个引用对象。
- **深拷贝**指：<u>在复制对象的同时，将对象内部的所有引用类型字段的内容也复制一份，而不是共享引用</u>。换句话说，深拷贝会递归复制对象内部所有引用类型的字段，生成一个全新的对象以及其内部的所有对象。

### 实现深拷贝的三种方法

#### 实现 Cloneable 接口并重写 clone() 方法

这种方法要求对象及其所有引用类型字段**都实现 Cloneable 接口**，并且重写 clone() 方法。在 clone() 方法中，通过递归克隆引用类型字段来实现深拷贝。

```java
class MyClass implements Cloneable {
    private String field1;
    private NestedClass nestedObject;

    @Override
    protected Object clone() throws CloneNotSupportedException {
        MyClass cloned = (MyClass) super.clone();
        cloned.nestedObject = (NestedClass) nestedObject.clone(); // 深拷贝内部的引用对象
        return cloned;
    }
}

class NestedClass implements Cloneable {
    private int nestedField;

    @Override
    protected Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```

#### 使用序列化和反序列化

通过将对象序列化为字节流，再从字节流反序列化为对象来实现深拷贝。要求对象及其所有引用类型字段**都实现 Serializable 接口**。

```java
import java.io.*;

class MyClass implements Serializable {
    private String field1;
    private NestedClass nestedObject;

    public MyClass deepCopy() {
        try {
            ByteArrayOutputStream bos = new ByteArrayOutputStream();
            ObjectOutputStream oos = new ObjectOutputStream(bos);
            oos.writeObject(this);
            oos.flush();
            oos.close();

            ByteArrayInputStream bis = new ByteArrayInputStream(bos.toByteArray());
            ObjectInputStream ois = new ObjectInputStream(bis);
            return (MyClass) ois.readObject();
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
            return null;
        }
    }
}

class NestedClass implements Serializable {
    private int nestedField;
}
```

#### 手动递归复制

针对特定对象结构，手动递归复制对象及其引用类型字段。适用于对象结构复杂度不高的情况。

```java
class MyClass {
    private String field1;
    private NestedClass nestedObject;

    public MyClass deepCopy() {
        MyClass copy = new MyClass();
        copy.setField1(this.field1);
        copy.setNestedObject(this.nestedObject.deepCopy());
        return copy;
    }
}

class NestedClass {
    private int nestedField;

    public NestedClass deepCopy() {
        NestedClass copy = new NestedClass();
        copy.setNestedField(this.nestedField);
        return copy;
    }
}
```

## 泛型

### 什么是泛型？

泛型就是在定义类、接口或者方法时，先用一个类型参数来表示具体的数据类型，等使用时再指定。比如`List<String>`，就是告诉编译器，这个集合里存放的是String。

### 为什么需要泛型？

**泛型主要解决两个问题：一是复用代码，二是把类型检查提前到编译阶段。**

### 泛型在运行时还在吗？

Java泛型主要通过**类型擦除**来实现。编译时会进行类型检查，生成字节码时，会把类型参数替换成它的上界，没有指定上界时就替换成Object，并在必要的位置插入类型转换。

![泛型-编译期检查，运行时擦除](https://cdn.xiaolincoding.com/xiaolinnote/interview/images/java/f6e84160_generic-type-erasure.png)

类型擦除不代表所有泛型信息都消失了。类、字段和方法声明中的部分泛型信息会保存在class文件的Signature属性中，可以通过反射读取。但不能仅凭一个普通的`new ArrayList<String>()`对象，就直接获知它的类型参数是String。

还有两个常见的注意点：

- **泛型类型参数只能使用引用类型**，不能写`List<int>`，要写`List<Integer>`。
- Integer虽然是Number的子类，但`List<Integer>`不是`List<Number>`的子类。**如果方法要接收不同数值类型的列表，可以根据读写需求使用通配符**，比如`List<? extends Number>`用于读取Number，`List<? super Integer>`允许写入Integer。

![泛型通配符：读和写的边界](https://cdn.xiaolincoding.com/xiaolinnote/interview/images/java/0a04ba71_generic-wildcards.png)

## 对象

> 创建对象的方式，new出来的对象的回收时机，获取四有对象的方式

### Java创建对象的方式

| 方式             | 核心原理       | 是否调用构造器？       | 特点与应用场景                              |
| :--------------- | :------------- | :--------------------- | :------------------------------------------ |
| **`new` 关键字** | JVM 指令       | **是**                 | 最标准、最常用，紧密耦合                    |
| **反射**         | 运行时类信息   | **是** (`Constructor`) | 灵活，解耦，用于框架                        |
| **`clone()`**    | 复制现有对象   | **否**                 | 基于原型创建副本，需实现 `Cloneable`        |
| **反序列化**     | 从字节流恢复   | **否**                 | 用于持久化和网络通信，需实现 `Serializable` |
| **工厂模式**     | 方法封装 `new` | **是** (在方法内)      | 解耦，隐藏创建逻辑，控制实例                |

#### 1、使用new关键字

这是最常见、最基础的创建对象方式。通过调用类的构造器来实例化对象。

```java
// 定义一个类
public class Person {
    private String name;
    
    public Person() {} // 默认构造器
    public Person(String name) { // 带参构造器
        this.name = name;
    }
    
    public void sayHello() {
        System.out.println("Hello, " + name);
    }
}

// 使用 new 创建对象
public class Main {
    public static void main(String[] args) {
        Person person1 = new Person(); // 调用无参构造
        Person person2 = new Person("Alice"); // 调用有参构造
        
        person2.sayHello(); // 输出: Hello, Alice
    }
}
```

优点是简单、直接、明确。缺点是紧密耦合，必须知道具体的类名。

#### 2、使用Class类的newInstance()方法

通过 Java 的反射 API，在运行时动态地创建对象。这种方式不需要在编译时知道具体的类。

```java
MyClass obj = (MyClass) Class.forName("com.example.MyClass").getDeclaredConstructor().newInstance();
```

应用场景：框架设计（如 Spring 的 IOC 容器）、动态代理等。

**注意**：`Class.newInstance()` 在 JDK 9 后被标记为过时，因为它只能调用无参公有构造器，且会抛出所有受检异常。推荐使用 `Constructor.newInstance()`，更强大也更灵活。

##### 使用Constructor类的newInstance()方法

同样是通过反射机制，可以使用Constructor类的newInstance()方法创建对象。

```java
Constructor<MyClass> constructor = MyClass.class.getConstructor();
MyClass obj = constructor.newInstance();
```

#### 3、使用clone()方法

通过实现 `Cloneable` 接口并重写 `Object` 类的 `clone()` 方法，可以基于一个现有对象（原型）创建一个新的副本对象。

```java
// 实现 Cloneable 接口
public class Person implements Cloneable {
    private String name;
    
    // ... 构造器和其他方法 ...
    
    @Override
    protected Object clone() throws CloneNotSupportedException {
        return super.clone(); // 浅拷贝
    }
}

public class Main {
    public static void main(String[] args) {
        Person original = new Person("Charlie");
        try {
            Person copy = (Person) original.clone(); // 创建副本
            copy.sayHello(); // 输出: Hello, Charlie
        } catch (CloneNotSupportedException e) {
            e.printStackTrace();
        }
    }
}
```

`Object.clone()` 默认是浅拷贝，对于引用类型的字段，复制的是引用地址，而不是引用的对象本身。如果需要深拷贝，必须在 `clone()` 方法中手动对引用对象进行克隆。

#### 4、使用反序列化

通过 `ObjectInputStream` 从一个字节流（通常是文件或网络）中重建一个对象。

```java
import java.io.*;

// 必须实现 Serializable 接口
public class Person implements Serializable {
    private String name;
    // ... 构造器和其他方法 ...
}

public class Main {
    public static void main(String[] args) {
        Person personToSave = new Person("David");
        
        // 序列化对象到文件
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("person.dat"))) {
            oos.writeObject(personToSave);
        } catch (IOException e) {
            e.printStackTrace();
        }
        
        // 从文件反序列化对象
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("person.dat"))) {
            Person restoredPerson = (Person) ois.readObject(); // 创建新对象
            restoredPerson.sayHello(); // 输出: Hello, David
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

特点是不会调用类的任何构造器，类必须实现 `java.io.Serializable` 接口。

#### 5、使用工厂模式

这是一种设计模式，不直接使用 `new`，而是通过一个方法来返回对象实例。`getInstance()`、`valueOf()` 等都是常见的工厂方法。

```java
public class Person {
    private String name;
    
    private Person(String name) { // 构造器可以是私有的
        this.name = name;
    }
    
    // 静态工厂方法
    public static Person createPerson(String name) {
        // 这里可以做一些额外的逻辑，比如缓存、日志、返回子类实例等
        return new Person(name);
    }
}

public class Main {
    public static void main(String[] args) {
        // 不是用 new，而是用工厂方法创建
        Person person = Person.createPerson("Eva");
        person.sayHello();
    }
}
```

优点是将对象的创建与使用分离，降低耦合，还可以隐藏创建对象的复杂逻辑（如池化技术、缓存）。

Java 标准库中的例子：`Integer.valueOf(int)`，`Calendar.getInstance()`。

### new创建的对象何时回收？

通过new创建的对象，一般由垃圾回收器负责回收。**判断它能不能被回收，主要看它是否还可达；至于什么时候实际回收，由GC的执行时机决定。**

#### 如何判断对象还在不在使用？

HotSpot主要通过可达性分析判断对象是否存活。从GC Roots出发，沿着引用关系寻找对象，如果某个对象已经不能通过强引用链到达，就通常可以作为垃圾回收的候选对象。软引用、弱引用等特殊引用还会按各自规则处理。

常见的GC Roots包括活动线程栈中的引用、已加载类的静态字段引用，以及JNI全局引用等。

所以，**把一个变量设为null，只是断开这一条引用，不代表对象马上就会被回收**。如果它还被静态变量、集合或者其他对象引用，就可能一直存活。

#### 两个对象互相引用，会不会无法回收？

不会仅仅因为循环引用就无法回收。比如A引用B，B也引用A，但从GC Roots出发已经无法到达它们，那么这两个对象仍然可以被回收。这也是可达性分析和简单引用计数的区别。

#### 对象不可达后，什么时候实际回收？

不一定马上回收，要看什么时候触发GC，以及这次GC是否处理对象所在的区域。内存分配压力、堆使用情况、垃圾回收器的策略等，都会影响回收时机。

调用`System.gc()`也只是请求JVM尝试进行垃圾回收，不保证某个对象会立刻被回收，因此不能依赖它控制资源释放。

此外，垃圾回收主要负责对象占用的内存；

文件、数据库连接、Socket这些资源应该通过close或者try-with-resources及时释放。
不要依赖finalize，它的执行时机没有保证，也不能保证一定执行；这个机制已经过时，Java 18起被标记为待移除。

### 如何获取私有对象？

在 Java 中，私有对象通常指的是类中被声明为 `private` 的成员变量或方法。

可以通过下面两种方式来间接获取私有对象：

1. 使用公共访问器方法（getter 方法）
2. 反射机制

## 反射

> 反射的定义、原理以及应用场景

### 反射是什么？

反射：**在程序运行时获取类的结构信息，并动态创建对象、调用方法或者访问字段的机制**。

> 比如编译时没有写死要调用哪个类，而是在运行时读取配置，再根据类名找到这个类，就可以用到反射。

Java反射主要围绕Class对象展开，通过它可以获取构造方法、方法、字段等信息：

- **Constructor**：用于调用构造方法，创建对象。
- **Method**：用于获取方法信息，并通过invoke调用方法。
- **Field**：用于读取或者修改字段值。

#### 反射能随意修改私有成员吗？

不能说完全没有限制。`getMethod`主要获取public方法，包括继承的方法；`getDeclaredMethod`可以获取当前类声明的方法，包括private方法，但不包含继承来的方法。**能获取方法信息，不代表就有权限调用它。**

访问私有成员时，通常需要通过`setAccessible(true)`尝试关闭语言层面的访问检查，但仍然受到权限和模块封装的限制。Java 9引入模块系统后，如果目标包没有向调用方开放，可能无法启用访问。final字段的修改也有额外限制，不能认为反射能任意修改所有字段。

#### 反射有什么代价？

反射把部分检查推迟到了运行时，类名、方法名写错，或者参数不匹配，都可能到运行时才报错。它也增加了访问检查、动态调用等成本，具体性能取决于JDK版本和使用方式，不能简单说一定慢多少倍。

所以，反射适合框架、通用工具这些需要动态处理类型的场景，普通业务代码如果能直接调用，一般优先直接调用。频繁使用时，可以缓存Class、Method等信息，减少重复查找。

### 反射的应用场景

#### 1. 动态加载数据库驱动

反射的价值在于：程序可以在运行时根据类名字符串加载类，而不必在编译期写死。

例如，项目底层可能使用 MySQL，也可能使用 Oracle。假设有两个连接类 `com.chaos.java.mysqlConnection` 和 `com.chaos.java.oracleConnection`，就可以根据实际配置选择加载哪一个。

使用 JDBC 连接数据库时，常用 `Class.forName()` 通过反射加载驱动：

```java
// 加载 MySQL 驱动
Class.forName("com.mysql.cj.jdbc.Driver");
```

如果换成 Oracle，只需把参数换成 Oracle 对应的驱动类名。这样，更换数据库时主要改配置或类名，而不必修改加载逻辑。

#### 2. 根据配置文件加载类

Spring IOC 动态加载和管理 Bean，就大量依赖反射。

Spring 通过 XML 或 properties 配置 Bean 时，大致过程是：

1. 将 XML 或 properties 配置文件加载到内存；
2. 解析配置内容，得到 Bean 对应的类名和属性信息；
3. 使用反射，根据类名字符串获取对应的 `Class` 实例；
4. 创建对象，并动态设置属性。

这样，Spring 就能根据配置决定加载哪些 Bean、如何创建和装配它们，程序也更灵活、更易扩展。

## 注解

> 注解的原理、注解解析的原理、作用域、元注解等

### 注解的原理

注解本质是一个继承 `Annotation` 的**特殊接口**，其**具体实现类是Java运行时生成的动态代理类**。

通过反射获取注解时，返回的是Java运行时生成的动态代理对象。
通过代理对象**调用自定义注解的方法，会最终调用AnnotationInvocationHandler的invoke方法**。
**该方法会从memberValues这个Map中索引出对应的值**。
**而memberValues的来源是Java常量池**。

### 元注解

| 元注解        | 作用                                                   |
| :------------ | :----------------------------------------------------- |
| `@Target`     | 声明这个注解可以用在哪些位置（类、方法、字段、参数等） |
| `@Retention`  | 声明这个注解保留到哪个阶段（源码、字节码、运行时）     |
| `@Documented` | 声明这个注解是否出现在 Javadoc 中                      |
| `@Inherited`  | 声明子类是否自动继承父类上的该注解                     |
| `@Repeatable` | 声明同一个位置能否重复使用该注解（Java 8+）            |

### 注解解析的底层实现

注解本质为特殊接口，继承自 `java.lang.annotation.Annotation` 接口，**所以注解也叫声明式接口**。

例如：定义一个简单注解，

```java
public @interface MyAnnotation {
    String value();
}
```

编译后，Java 编译器会将其转换为一个继承 Annotation 的接口，并生成对应的字节码文件。

根据**注解的作用范围**，Java 注解分类为：

- **源码级别注解** ：仅存在于源码中，编译后不会保留（`@Retention(RetentionPolicy.SOURCE)`）。
- **类文件级别注解** ：保留在 `.class` 文件中，但运行时不可见（`@Retention(RetentionPolicy.CLASS)`）。
- **运行时注解** ：保留在 `.class` 文件中，并且可以通过反射在运行时访问（`@Retention(RetentionPolicy.RUNTIME)`）。

显然，只有<u>**运行时注解**可以通过**反射**机制进行**解析**</u>。

当注解被标记为 `RUNTIME` 时，Java 编译器会在生成的 `.class` 文件中保存注解信息。这些信息存储在字节码的属性表（Attribute Table）中，具体包括以下内容：

- **RuntimeVisibleAnnotations** ：存储运行时可见的注解信息。
- **RuntimeInvisibleAnnotations** ：存储运行时不可见的注解信息。
- **RuntimeVisibleParameterAnnotations** 和 **RuntimeInvisibleParameterAnnotations** ：存储方法参数上的注解信息。

通过工具（如 `javap -v`）可以查看 `.class` 文件中的注解信息。

**注解的解析主要依赖于 Java 的反射机制。**解析注解的基本流程如下：

1. 获取注册信息：通过反射 API 可获取类、方法、字段等元素上的注解。如：

   ```java
   Class<?> clazz = MyClass.class;
   MyAnnotation annotation = clazz.getAnnotation(MyAnnotation.class);
   if (annotation != null) {
       System.out.println(annotation.value());
   }
   ```

2. 底层原理：反射机制的核心类是 `java.lang.reflect.AnnotatedElement`，它**是所有可以被注解修饰的元素（如 `Class`、`Method`、`Field` 等）的父接口**。该接口提供了以下方法：

   - `getAnnotation(Class<T> annotationClass)`：获取指定类型的注解。
   - `getAnnotations()`：获取所有注解。
   - `isAnnotationPresent(Class<? extends Annotation> annotationClass)`：判断是否包含指定注解。

   这些方法本身由**纯 Java 实现**，并不是 native 方法。
   以 `Class.getAnnotation(...)` 为例，其内部会先触发注解数据的延迟解析：通过 `AnnotationParser.parseAnnotations(...)` 读取 JVM 在类加载阶段从 class 文件属性表（`RuntimeVisibleAnnotations` 等）中抽取并传回的**原始字节**，**反序列化**成 `Map<Class<? extends Annotation>, Annotation>`，最终以**动态代理对象**（`AnnotationInvocationHandler`）的形式返回给调用方。

JVM 在类加载阶段确实会解析 `.class` 文件中的注解信息，但这部分工作对应的 native 接口位于底层的常量池与属性表读取，而不是 `getAnnotation` 这一层 API。

![反射读取注解：从字节码到代理对象](https://cdn.xiaolincoding.com/xiaolinnote/interview/images/java/d033e77a_annotation-proxy-parsing.png)

因此，**注解解析的底层实现主要依赖于 Java 的反射机制和字节码文件的存储**。通过 `@Retention` 元注解可以控制注解的保留策略，当使用 `RetentionPolicy.RUNTIME` 时，可以在运行时通过反射 API 来解析注解信息。在 JVM 层面，会从字节码文件中读取注解信息，并创建注解的代理对象来获取注解的属性值。

### 注解的作用域

**注解的作用域（Scope）**指的是**注解可以应用在哪些程序元素上**，由**元注解 `@Target` 配合 `ElementType` 枚举来指定**。在 Java 21 中，`ElementType` 共有 12 种取值：

1. `TYPE`：类、接口、枚举、注解类型
2. `FIELD`：字段（包括枚举常量）
3. `METHOD`：方法
4. `PARAMETER`：方法或构造器的参数
5. `CONSTRUCTOR`：构造方法
6. `LOCAL_VARIABLE`：局部变量
7. `ANNOTATION_TYPE`：注解类型本身（即元注解）
8. `PACKAGE`：包（写在 `package-info.java` 中）
9. `TYPE_PARAMETER`：类型参数声明（Java 8 新增，用于泛型形参上）
10. `TYPE_USE`：任何使用类型的地方（Java 8 新增，常用于配合 Checker Framework 做类型检查）
11. `MODULE`：模块（Java 9 模块系统引入）
12. `RECORD_COMPONENT`：记录类组件（Java 16 引入 record 时新增）

其中最常用的是 `TYPE`、`FIELD`、`METHOD`、`PARAMETER` 这几种。如果定义注解时不显式指定 `@Target`，那么该注解默认可以用于上述除 `TYPE_PARAMETER` 和 `TYPE_USE` 之外的所有位置。

## 异常

> 异常体系，异常处理……

![异常体系](https://cdn.xiaolincoding.com//picgo/1720683900898-1d0ce69d-4b5d-41a6-a5df-022e42f8f4c5.webp)
Java 的异常体系主要基于 `Throwable` 及其子类。

`Throwable` 有两个重要的子类：`Error` 和 `Exception`，它们分别代表了不同类型的异常情况：

1. **`Error` (错误)**： 表示**运行环境的错误**，错误是**程序无法处理的严重问题**，如虚拟机错误、动态链接库失效等。程序不应该尝试捕获这类错误。例如，`OutOfMemoryError`、`StackOverflowError` 等。
2. **`Exception` (异常)**： 表示**程序本身可以处理的异常情况**。异常分为两大类：
   - **非运行时异常（受检异常，Checked Exception）**： 这类异常**在编译时就必须被捕获或者声明抛出**。它们通常是外部错误，如文件不存在 (`FileNotFoundException`)、类未找到 (`ClassNotFoundException`) 等。非运行时异常强制程序员处理这些可能出现的问题，增强了程序的健壮性。
   - **运行时异常（非受检异常，Unchecked Exception 或 RuntimeException）**： 这类异常特指 `RuntimeException` 及其子类。它与 `Error` 一起构成了 Java 中的**非受检异常**家族。运行时异常**由程序逻辑错误导致**，如空指针访问 (`NullPointerException`)、数组越界 (`ArrayIndexOutOfBoundsException`) 等。运行时异常是不需要在编译时强制捕获或声明的。

### Java 的异常处理

#### try-catch：捕获并处理异常

try中放可能抛出异常的代码，catch匹配对应的异常类型。
发生异常后，try中异常位置后面的代码不会继续执行，而是跳到匹配的catch。

如果有多个catch，应该<u>把具体的异常类型放在前面，范围大的放在后面</u>，避免父类异常把子类异常提前接住。没有匹配的catch，异常就继续向调用方传播。

#### throw和throws：抛出与声明

throw用在**方法体**里，主动抛出一个异常对象；

throws用在**方法声明**上，说明这个方法可能把哪些异常交给调用方。

#### finally：执行清理逻辑

正常进入try之后，不管是正常结束、抛出异常，还是执行return，**通常**都会执行finally。但不能说它在所有情况下都一定执行，比如JVM直接退出、进程被强制终止，或者代码一直没有离开try，finally就可能无法执行。

此外注意，**不要在finally里写return**，因为它可能覆盖try、catch中的返回值，甚至把原本应该传播的异常吞掉。

#### try-with-resources：自动关闭资源

对于文件流、数据库连接等实现了**`AutoCloseable`接口**的资源，可以使用try-with-resources。离开try时会自动调用close，比自己在finally里写关闭逻辑更方便。

```java
try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
    System.out.println(reader.readLine());
} catch (IOException e) {
    throw new IllegalStateException("读取文件失败", e);
}
```

**若声明了多个资源，会按声明的相反顺序关闭**。
如果try中的业务代码和close都抛出异常，业务异常会保留为主异常，关闭异常作为suppressed异常附加上去，可以通过getSuppressed查看。

实际开发中，异常处理还要避免空catch。能够处理就给出明确的恢复逻辑，不能处理就向上抛出，包装异常时保留原始cause，方便定位问题。

### try catch中的语句运行情况

try块中的代码将按顺序执行，如果抛出异常，将在catch块中进行匹配和处理，然后程序将继续执行catch块之后的代码。如果没有匹配的catch块，异常将被传递给上一层调用的方法。

### try{return “a”} finally{return “b”}这条语句返回啥

finally块中的return语句会**覆盖**try块中的return返回，因此，该语句将返回"b"。

## Object

> 类内方法，==与equals，equals与hashcode，string常用方法，String与StringBuffer与StringBuilder

### Object类内方法

Object 类是所有类的超类，默认提供 **11 个核心方法**，主要用于：对象比较、哈希、字符串表示、线程同步等。

#### equals

默认实现是比较两个对象的内存地址，效果等同 `==`。但实际开发中常需要俺对象内容比较，此时就需要重写 `equals`，比如：

```java
class User {
    private int id;
    private String name;

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        User user = (User) obj;
        return id == user.id;
    }
}
```

#### hashCode

hashCode，与equals配套，若 equals 重写则 hashCode 亦然。原因在于：Java约定如果两个对象 equals 返回 ture，它们的 hashCode 必须相等；若 hashCode 不相等，则 equals 一定返回 false。

若只重写 equals 不重写 hashCode，会导致对象在 HashMap/HashSet 等集合中无法正确存储。比如：两个 id 相同的 User 对象，equals 返回 true，但 hashCode 不同，会被当成两个不同元素存入集合。重写示例：

```java
@Override
public int hashCode() {
    return Integer.hashCode(id);
}
```

#### toString

默认返回`类名加@加对象的哈希码十六进制表示`，比如：`User@1b6d3586`，可读性差。实际开发中重写它是为了返回对象的具体信息，方便日志打印和调试。例如：

```java
@Override
public String toString() {
    return "User{id=" + id + ", name=" + name + "}";
}
```

#### getClass

**返回对象运行时的实际类对象**，和编译时类型可能不同，并且此方法不能重写。

比如：父类 Animal 的子类 Dog，`Animal animal = new Dog`，animal.getClass 返回的是 Dog 的类对象，常用于反射场景，比如通过 getClass 获取类的属性和方法。

```java
Animal animal = new Dog();
Class<?> clazz = animal.getClass();
System.out.println(clazz.getName()); // 输出Dog
```

#### clone

用于创建对象的浅拷贝。

**默认是浅拷贝**意味着：如果对象有引用类型属性，拷贝后的对象和原对象会共享该引用属性。

使用 clone 需要让类实现 Cloneable 接口，否则会抛出 `CloneNotSupportedException`。

```java
class Product implements Cloneable {
    private String name;
    private double price;

    @Override
    protected Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```

#### notify/notifyAll

都是**用于多线程同步**，和 **synchronized 配合使用**，作用是**唤醒等待当前对象锁的线程**。

notify 是随机唤醒一个等待线程；
notifyAll 是唤醒所有等待线程；比如生产者消费者模式中，生产者生产完数据后调用 notifyAll，唤醒等待的消费者线程。

#### wait

wait 方法有三个重载，作用是**让当前持有对象锁的线程释放锁并进入等待状态**，直到被 notify/notifyAll 唤醒或者等待时间到期。同样需要在 synchronized 同步块或方法中使用，否则会抛 `IllegalMonitorStateException`，比如：

```java
synchronized (lockObj) {
    while (条件不满足) {
        lockObj.wait(1000); // 等待1秒，超时自动唤醒
    }
    // 执行业务逻辑
}
```

#### finalize

是对象被垃圾回收器回收前会调用的方法，默认是空实现。但现在**基本不推荐使用**，因为它的执行时机不确定，可能很久才执行甚至不执行，而且可能导致对象复活，影响垃圾回收效率。Java9 之后已经标记为过时，替代方案是使用 try with resources 或者 PhantomReference 来处理资源释放

### == 与 equals

#### `==`

1. 比较基本数据类型，直接比数值
2. 比较对象（引用类型），比较地址是否相同，即：两个变量是否指向内存中同一个对象

此外，这里有一个面试陷阱，**字符串常量池**问题：

```java
String c = "hello";
String d = "hello";

System.out.println(c == d);  // 输出 true
```

原因在于：直接使用双引号创建字符串，JVM去“字符串常量池”，若池子中已有`hello`，则复用，所以地址自然一样，故`==`返回`true`。

#### equals

作为 Object 类里定义的一个方法，所有Java对象继承了它。**默认行为同`==`**，也是比地址。

关键在于，许多常用类（String、Integer……）都**重写**了此方法，使得不再比较地址，而是比较对象里面实际存储的值是否相等。

### hashcode 与 equals

**equals用来判断两个对象是否相等，hashCode用来帮助哈希集合快速定位对象**。

- 如果两个对象通过equals比较为true，那么它们的hashCode必须相同。
- 如果两个对象的hashCode相同，equals不一定为true，因为不同对象也可能发生哈希冲突。
- 如果参与equals比较的信息没有改变，那么同一个对象在一次程序运行期间，多次调用hashCode应该得到相同的结果。

重写 equals 也必须重写 hashCode 原因在于：HashMap/HashSet判断对象的方式；
以 HashMap 为例，查找一个 key，会根据 key 的 hashCode 计算机哈希值，通过它计算得到桶下标，找到桶后，先比较保存的 hash，再用 `==` 或 `equals` 判断是不是同一个 key。

所以，只重写 equals 不重写 hashCode，两个业务上相等的对象可能产生不同的哈希值，导致存在过这个key，换一个相等的对象却查不到。

此外，**对象作为HashMap的key之后，不要修改参与equals和hashCode计算的字段**。否则，存入时计算的哈希值和查找时计算的哈希值可能不一致，也会出现查不到的问题。

### String 常用方法

- **获取长度**：`int length()`：返回字符串的长度（字符个数）。例：`"abc".length()` → 3
- **判断内容**：`boolean equals(Object obj)`：比较两个字符串的内容是否完全相同（区分大小写）。例：`"abc".equals("ABC")` → false
- **截取子串：**`String substring(int beginIndex)`：从指定索引开始截取到末尾。例：`"hello".substring(2)` → "llo"
- **去除空格：**`String trim()`：去除字符串首尾的空白字符（空格、制表符等）。例：`" abc ".trim()` → "abc"
- **替换内容：**`String replace(char oldChar, char newChar)`：替换所有指定字符。例：`"aaa".replace('a', 'b')` → "bbb"
- **判断空字符串：**`boolean isEmpty()`：判断字符串长度是否为 0（注意：`null` 调用会报错，需先判空）。

### String、StringBuffer、StringBuilder

三者都可用于处理字符串，主要区别在于**内容是否可变、是否支持多线程共享，以及适合什么场景**。

| 特性         | String                     | StringBuilder      | StringBuffer                         |
| ------------ | -------------------------- | ------------------ | ------------------------------------ |
| 内容是否可变 | 不可变                     | 可变               | 可变                                 |
| 线程安全性   | 内容可安全共享             | 不提供同步保护     | 方法提供同步保护，组合操作需另行判断 |
| 适用场景     | 字符串存储、传递和少量拼接 | 单个线程内频繁拼接 | 多线程共享同一个可变字符串实例       |

> **应用是多线程的，不代表就必须使用StringBuffer**。比如Web请求中的局部StringBuilder，每个请求各用各的实例，没有共享，通常就不需要StringBuffer。

## 新特性

> Java8主要新特性（Lambda，Stream API，CompletableFuture…），Java21主要新特性

### Java8

| **特性名称**                 | **描述**                                                     | **示例或说明**                                               |
| ---------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Lambda 表达式**            | 简化匿名内部类，支持函数式编程                               | `(a, b) -> a + b` 代替匿名类实现接口                         |
| **函数式接口**               | 仅含一个抽象方法的接口，可用 `@FunctionalInterface` 注解标记 | `Runnable`, `Comparator`, 或自定义接口 `@FunctionalInterface interface MyFunc { void run(); }` |
| **Stream API**               | 提供链式操作处理集合数据，支持并行处理                       | `list.stream().filter(x -> x > 0).collect(Collectors.toList())` |
| **Optional 类**              | 封装可能为 `null` 的对象，减少空指针异常                     | `Optional.ofNullable(value).orElse("default")`               |
| **方法引用**                 | 简化 Lambda 表达式，直接引用现有方法                         | `System.out::println` 等价于 `x -> System.out.println(x)`    |
| **接口的默认方法与静态方法** | 接口可定义默认实现和静态方法，增强扩展性                     | `interface A { default void print() { System.out.println("默认方法"); } }` |
| **并行数组排序**             | 使用多线程加速数组排序                                       | `Arrays.parallelSort(array)`                                 |
| **重复注解**                 | 允许同一位置多次使用相同注解                                 | `@Repeatable` 注解配合容器注解使用                           |
| **类型注解**                 | 注解可应用于更多位置（如泛型、异常等）                       | `List<@NonNull String> list`                                 |
| **CompletableFuture**        | 增强异步编程能力，支持链式调用和组合操作                     | `CompletableFuture.supplyAsync(() -> "result").thenAccept(System.out::println)` |

### Java21

**新语言特性：**

- **Switch 语句的模式匹配（JEP 441）**：它允许在`switch`的`case`标签中使用模式匹配，使操作更加灵活和类型安全，减少了样板代码和潜在错误。例如，对于不同类型的账户类，可以在`switch`语句中直接根据账户类型的模式来获取相应的余额，如`case SavingsAccount sa -> result = sa.getSavings();`
- **记录模式（Record Patterns，JEP 440）**：将模式匹配扩展到记录类（record），允许在 `instanceof` 或 `switch` 中直接对 record 进行解构。例如：`if (obj instanceof Point(int x, int y)) { ... }`，可以直接把 `Point` 记录的组件解构到 `x`、`y` 变量中。
- **字符串模板（预览版，JEP 430）**：提供了一种更可读、更易维护的方式来构建复杂字符串，支持在字符串字面量中直接嵌入表达式。需要通过模板处理器（如 `STR`）调用，嵌入表达式使用 `\{...}` 语法。例如，以前可能需要使用 `"hello " + name + ", welcome!"` 这样的方式拼接字符串，Java 21 中可以写成 `STR."hello \{name}, welcome!"`。注意：该特性在 JDK 23 中已被撤回以待重新设计。

**新并发特性方面：**

- **虚拟线程**：这是 Java 21 引入的一种轻量级并发的新选择。它的栈在堆上动态分配，运行时挂载到平台载体线程（carrier thread）上执行，挂起时栈被卸载到堆中，因此可以创建大量虚拟线程而不消耗大量内存，显著提升了 **I/O 密集型**应用的吞吐量和响应速度。可以使用静态构建方法、构建器或 `ExecutorService` 来创建和使用虚拟线程。
- **Scoped Values（范围值）**：提供了一种在线程间共享不可变数据的新方式，避免使用传统的线程局部存储，促进了更好的封装性和线程安全，可用于在不通过方法参数传递的情况下，传递上下文信息，如用户会话或配置设置。

## 序列化

> 背景，如何实现

### 如何把一个对象从一个 JVM 转移到另一个 JVM？

#### 使用序列化与反序列化

将对象序列化为字节流，并将其发送到另一个 JVM，然后在另一个 JVM 中反序列化字节流恢复对象。可通过 Java 的 ObjectOutputStream 和 ObjectInputStream 来实现。

#### 使用消息传递机制

利用消息传递机制，比如使用消息队列（如 RabbitMQ、Kafka）或者通过网络套接字进行通信，将对象从一个 JVM 发送到另一个。这需要自定义协议来序列化对象并在另一个 JVM 中反序列化。

#### 使用远程方法调用（RPC）

可使用远程方法调用框架，如 gRPC，来实现对象在不同 JVM 之间的传输。远程方法调用可以让你在分布式系统中调用远程 JVM 上的对象的方法。

#### 使用共享数据库或缓存

将对象存储在共享数据库（如 MySQL、PostgreSQL）或共享缓存（如 Redis）中，让不同的 JVM 可以访问这些共享数据。这种方法适用于需要共享数据但不需要直接传输对象的场景。

### 如何自己实现序列化与反序列化？

我会先定义一套对象和字节流之间的协议，而不是直接把字段拼起来。第一版明确支持基本类型、字符串、列表和简单对象；整数约定字节序，字符串约定 UTF-8 和字节长度，并区分 `null` 和空串。

字节流分为消息头和消息体：消息头放魔数、版本、消息体长度和类型标识；消息体按“字段编号、字段类型、数据长度、字段数据”组织。字段编号固定，方便后续字段顺序调整和版本兼容。

序列化时按协议写字段；反序列化时先校验消息头，再按编号和类型解析并创建对象。如果走 TCP，还要按长度处理粘包和半包。版本兼容上，新字段用新编号，旧版本按长度跳过不认识的字段，新版本对缺失字段用默认值，删除的编号不复用。

另外要处理循环引用：支持对象图就给对象编号并写引用编号，不支持就检测后报错。反序列化还要限制消息大小、字符串长度、集合大小和嵌套深度，类型标识只能映射到白名单类型，不能按输入任意加载类。

实际项目中如果没有特殊要求，优先用成熟方案：跨语言和性能优先考虑 Protobuf，可读性优先考虑 JSON。

### 将对象转为二进制字节流具体操作？

像序列化和反序列化，这类可逆操作无论是何机制，都会有对应的**处理与解析协议**，例如：加密/解密、TCP的粘包/拆包。序列化机制通过序列化协议进行处理，与class文件类似，它定义了序列化后的字节流格式，然后对此格式进行操作生成符合格式的字节流或讲字节流解析为对象。

在Java中通过**序列化对象流**来完成序列化和反序列化：

- **`ObjectOutputStream`**：通过`writeObject()`方法做序列化操作。
- **`ObjectInputStream`**：通过`readObject()`方法做反序列化操作。

**只有实现了Serializable或Externalizable接口的类的对象才能被序列化**，否则抛出异常。

实现对象序列化：

1. 让类实现Serializable接口：

```java
import java.io.Serializable;

public class MyClass implements Serializable {
    // class code
}
```

2. 创建输出流并写入对象：

```java
import java.io.FileOutputStream;
import java.io.ObjectOutputStream;

MyClass obj = new MyClass();
try {
    FileOutputStream fileOut = new FileOutputStream("object.ser");
    ObjectOutputStream out = new ObjectOutputStream(fileOut);
    out.writeObject(obj);
    out.close();
    fileOut.close();
} catch (IOException e) {
    e.printStackTrace();
}
```

实现对象反序列化：

- 创建输入流并读取对象：

```java
import java.io.FileInputStream;
import java.io.ObjectInputStream;

MyClass newObj = null;
try {
    FileInputStream fileIn = new FileInputStream("object.ser");
    ObjectInputStream in = new ObjectInputStream(fileIn);
    newObj = (MyClass) in.readObject();
    in.close();
    fileIn.close();
} catch (IOException | ClassNotFoundException e) {
    e.printStackTrace();
}
```

通过以上步骤，对象 obj 会被序列化并写入到文件 "object.ser" 中，然后通过反序列化操作，从文件中读取字节流并恢复为对象 newObj。这种方式可以方便地将对象转换为字节流用于持久化存储、网络传输等操作。需要注意的是，要确保类实现了 Serializable 接口，并且所有需要序列化的（即非 `static`、非 `transient`）成员变量都是 Serializable 的才能被正确序列化；被 `transient` 或 `static` 修饰的字段不会参与默认序列化。

## 设计模式

> volatile和sychronized实现单例模式，代理模式与适配器模式，责任链模式及其使用场景，策略模式与责任链模式及其场景

### volatile和sychronized实现单例模式

```java
public class SingleTon {

    // volatile 关键字修饰变量 防止指令重排序
    private static volatile SingleTon instance = null;
    private SingleTon(){}
     
    public static  SingleTon getInstance(){
        if(instance == null){
            //同步代码块 只有在第一次获取对象的时候会执行到 ，第二次及以后访问时 instance变量均非null故不会往下执行了 直接返回啦
            synchronized(SingleTon.class){
                if(instance == null){ // 拿到锁后再次确认，防止重复创建
                    instance = new SingleTon();
                }
            }
        }
        return instance;
    }
}
```

正确的双重检查锁定模式需要使用 volatile。volatile主要包含两个功能。

- **保证可见性**。使用 volatile 定义的变量，将会保证对所有线程的可见性。
- **禁止指令重排序优化**。

由于 volatile 禁止对象创建时指令之间重排序，所以其他线程不会访问到一个未初始化的对象，从而保证安全性。

### 代理模式 vs. 适配器模式

- **目的不同**：代理模式主要关注控制对对象的访问，而适配器模式则用于接口转换，使不兼容的类能够一起工作。
- **结构不同**：代理模式一般包含抽象主题、真实主题和代理三个角色，适配器模式包含目标接口、适配器和被适配者三个角色。
- **应用场景不同**：代理模式常用于添加额外功能或控制对对象的访问，适配器模式常用于让不兼容的接口协同工作。

## I/O

>NIO

### Java 如何实现网络IO高并发编程？

使用 Java NIO，一种同步非阻塞的I/O模型，也是I/O多路复用的基础。

### BIO, NIO, AIO

- BIO（blocking IO）：传统的 java.io 包，基于流模型实现，交互的方式是同步、阻塞方式，也就是说在读入输入流或者输出流时，在读写动作完成之前，线程会一直阻塞在那里，它们之间的调用是可靠的线性顺序。优点是代码比较简单、直观；缺点是 IO 的效率和扩展性很低，容易成为应用性能瓶颈。
- NIO（non-blocking IO） ：Java 1.4 引入的 java.nio 包，提供了 Channel、Selector、Buffer 等新的抽象，可以构建多路复用的、同步非阻塞 IO 程序，同时提供了更接近操作系统底层高性能的数据操作方式。
- AIO（Asynchronous IO） ：也称 NIO.2，是 Java 1.7 引入的，对 NIO 的扩展，提供了异步非阻塞的 IO 操作方式，所以人们叫它 AIO（Asynchronous IO）。异步 IO 是基于事件和回调机制实现的，也就是应用操作之后会直接返回，不会阻塞在那里，当后台处理完成，操作系统会通知相应的线程进行后续的操作。

### NIO 如何实现？

### 那些框架使用了 NIO？

**Netty**，它在Java NIO之上封装了网络通信能力，我们不用自己写Selector循环、维护连接状态，就能实现网络服务。



## 其他

### 一个类想自定义排序规则，如何实现？

可以使用Comparable接口来实现。首先在类中实现Comparable接口，并重写compareTo方法，然后在compareTo方法中实现想要的排序逻辑。然后在需要对该类的对象列表进行排序的地方，使用Collections.sort()方法对列表进行排序即可。

举例：

```java
public class Student implements Comparable<Student> {
    private int id;
    private int score;

    // 构造方法和其他属性、方法省略

    @Override
    public int compareTo(Student other) {
        if (this.score != other.score) {
            return Integer.compare(other.score, this.score); // 按照分数降序排序
        } else {
            return Integer.compare(this.id, other.id); // 如果分数相同，则按照学号升序排序
        }
    }
}
```

```java
List<Student> students = new ArrayList<>();
// 添加学生对象到列表中
Collections.sort(students);
```

### Native 方法

native方法是一种特殊类型的方法，它允许Java代码调用外部的本地代码，即用C、C++或其他语言编写的代码。

native关键字是Java语言中的一种声明，用于标记一个方法的实现将在外部定义。

要实现native方法，需要完成以下步骤：

1. **生成 JNI 头文件**：使用 `javac -h <dir>` 选项从你的 Java 类生成 C/C++ 的头文件，这个头文件包含了所有 native 方法的原型（注意：旧的独立工具 `javah` 自 Java 9 起被废弃，Java 10 已正式移除，应改用 `javac -h`）。
2. **编写本地代码**：使用C/C++编写本地方法的实现，并确保方法签名与生成的头文件中的原型匹配。
3. **编译本地代码**：将C/C++代码编译成动态链接库（DLL，在Windows上），共享库（SO，在Linux上）
4. **加载本地库**：在Java程序中，使用System.loadLibrary()方法来加载你编译好的本地库，这样JVM就能找到并调用native方法的实现了。

### Java 进程如何与操作系统交互？

Java 程序运行在 JVM 上，而 JVM 就是一个操作系统进程，所以Java跟操作系统的交互本质上是通过JVM这个中间层来完成的。
