# 第 25 章｜绕开构造与覆写调用（技法 5–8）

要测一条校验规则，真的需要造出整个工作流吗？要阻止一次外部调用，真的需要替换整个工作流吗？这两问指向不同的改法：**暴露静态方法，是让测试直接执行真实规则；提取并覆写，是让真实流程继续走，只替换其中一步。** 如果要换的是构造器里创建的协作者，还要问一句：原来什么时候创建它，这个时刻能不能改？

## 暴露静态方法（Expose Static Method，pp. 345–347）

Java 类 `RSCWorkflow` 很难放进夹具，但需求只是给 `validate(Packet)` 增加一条校验条件。p. 345 所示的原判断检查三个拒收理由：发起方的字符串内容等于 `MIA`、长度超过 `MAX_LENGTH`、校验和无效。它调用的是**传入的包**的方法，不需要当前工作流的实例。看起来校验更该属于 `Packet`，但现在就搬家，会在没有测试时同时变更接收者和调用方式。[第 10 章的症状](ch10.md)正是：想单测的方法并不需要宿主，可测试偏偏卡在造宿主这一步。

先写一条直接调用 `RSCWorkflow.validatePacket(packet)` 的测试。把原方法体原样提到这个新静态入口，保留形参、返回约定和 `InvalidFlowException`；旧实例方法 `validate(packet)` 仍在原位，只负责委派。编译时若发现新方法还得用 `this`，就重新检查这项状态究竟属于谁，别把每个工作流私有的数据改成全局共享的数据。能单独调用之后，先锁住原行为：其余条件正常时，长度**等于**上限不应触发这条长度检查，超过才触发；再为新规则写用例。

首印 p. 346 的提取后清单并非等价改写：字符串内容比较变成了 `==`，长度条件变成 `<=`，校验和条件也丢了取反。读这两页应保留 p. 345 的判断，而不是把这三处差异算作“新增条件”。静态入口解决的是**可调用**，并不保证没有全局读写，更不能由 Java 测试子类覆写；即使用实例表达式去调一个静态方法，也不会因此按实例分派。只需同包测试能访问时，不必扩大成公共 API。

## 提取并覆写调用（Extract and Override Call，pp. 348–349）

`PageLayout.rebindStyles()` 把 `StyleMaster.formStyles(template, id)` 的返回值写进自己的 `styles`。这次要保留的是 `rebindStyles()` 的其他工作，不想执行的是其中这**一次**静态调用。与[第 22 章商品面板要筛选、但不想操作真实列表框](ch22.md)一样，不要把待测的整个方法都覆写掉。

在 `PageLayout` 上提取一个可覆写的 `protected` **实例**方法 `formStyles(template, id)`，沿用参数类型、次序和返回类型。它的生产实现只做一件事：带着这两个实参转调 `StyleMaster.formStyles` 并原样返回结果。让原赋值改为 `styles = formStyles(template, id)`。现在测试照常运行 `rebindStyles()`，但对象是 `TestingPageLayout`，这个新调用会分派到子类。书中的覆写返回空列表，因为眼下那条路径用不到任何样式；如果目的改成观察参数，覆写可以记下收到的模板和 ID，再由测试核对。

**换掉的是自己类上的实例方法，不是 `StyleMaster` 上的静态方法。** 若要验证的恰是 `StyleMaster` 怎样生成样式，返回空列表就绕过了被测行为；若同一对象上有许多次不同调用都要替换，逐个造这种转发方法也不合算，应考虑一次换掉接收这些调用的对象。

## 提取并覆写工厂方法（Extract and Override Factory Method，pp. 350–351）

`WorkflowEngine` 的 Java 构造器读配置，创建 `ModelReader` 和 `XMLStore`，再把它们交给 `TransactionManager`，保存为 `tm`。要换的是事务管理器，可是等 `new WorkflowEngine()` 返回再改字段，配置已经读过，两件真部件也已经造过。[第 9 章的水彩面板](ch09.md)还有一层类似的困难：部件的装配需要构造器刚创建的其他对象，不适合让每个调用方都学会整套装配。

把**整段创建工作**移入可覆写的 `makeTransactionManager()`，原构造器在原位置做 `this.tm = makeTransactionManager()`。不要把读配置、建 reader 或 store 留在调用之前。生产实例仍在构造时得到原管理器；`TestWorkflowEngine` 的覆写直接返回 `new FakeTransactionManager()`。检验接线要走引擎原有的入口，看使用管理器的工作是否落到替身上；单独调用工厂、断言它会返回替身，不能证明构造器保存并使用了这一个。

**保留创建时刻，不等于构造期间什么都能做。** Java 基类构造器调用可覆写方法时可以进入测试子类的实现，这时子类自己的字段初始化器和构造器主体还没执行。书中覆写当场创建替身；若改成返回子类字段里“预先”备好的替身，读到的可能还是 `null`。C++ 则不同：在基类构造器里对正在构造的这个对象作虚调用，不会分派到更派生的测试类；仅仅加上 `virtual`，拦不住此时发生的真实创建。若必须在构造期间使用协作者，要在用它之前就提供可控对象，不能指望事后补换。

## 提取并覆写取值方法（Extract and Override Getter，pp. 352–355）

作者换用 C++ 重看 `WorkflowEngine`，关键前提是：构造器原本**只创建并保存**管理器，不立刻拿它做别的工作。让每个构造器把 `tm` 初始化为空，把创建 reader、store、管理器的整段工作挪进一个可覆写的 getter。生产 getter 第一次看到空值才创建并缓存，随后都返回同一对象。除了 getter／资源管理代码，其余使用管理器的地方都要由直接读 `tm` 改成调用 getter。若漏掉一处，那一路既可能读到空指针，也不会经过测试覆写。

`TestWorkflowEngine` 的 getter 返回自己持有的 `FakeTransactionManager`。测试让引擎执行 `run()`，再从那一份替身读取事务计数；书中这个用例期望 `0`，不是在验证真实存储。整个引擎已经构造完，`run()` 中的虚调用这时能找到派生实现。对比[第 9 章的邮件分发器](ch09.md)：它在构造期间就要连接、登记自身。如果要求对象一造好就完成登记，把登记也拖到第一次发信才做，不是保持行为的提取。

![事务管理器的创建时刻：工厂在构造时创建，惰性 getter 在首次使用时创建](../diagrams/exports/ch25-creation-time.svg)

从未用到管理器的引擎，工厂版仍付出创建成本，惰性版可以一次都不创建。如果初始化会因配置错误抛异常，前者在构造引擎时就失败，后者可能等第一次业务调用才失败；若配置在这期间会变，连读到的值也可能不同。

首印的 C++ 片段不能原样当成可覆写实现：p. 353 声明叫 `getTransaction() const`，没有标 `virtual`；类外定义却叫 `getTransactionManager() const`，缺 `WorkflowEngine::`，且试图给非 `mutable` 的指针成员赋值；p. 354 子类的方法又没有 `const`。一种一致的写法是基类声明非 `const` 的 `virtual TransactionManager* getTransactionManager()`，类外定义加 `WorkflowEngine::`，子类同签名并标 `override`。另外，生产缓存若拥有堆上的对象，就由其所有者释放；测试 getter 返回的是派生对象内部成员的地址，不能套用删除堆对象的做法。简单的“判空再创建”也不是线程同步：若同一引擎会被多线程首次访问，必须另行保证初始化和发布安全。

### 本站练习：票价是在售票台开门时定，还是卖第一张票时定？

以下是本站原创的单线程 Java 示例。`posted` 代替可变的挂牌单价，便于精确安排一次改价；没有票务服务或打印机依赖。用 JDK 11 或以上把代码保存为 `FareDemo.java`，运行 `java -ea FareDemo.java`（`-ea` 开启断言）。

```java
class FareDemo {
    static int posted = 3;
    static class Tariff {
        final int unit;
        Tariff(int unit) { this.unit = unit; }
        int fee(int zones) { return feeFor(zones, unit); }
        static int feeFor(int zones, int unit) { return zones * unit; }
    }

    static class Desk {
        final Tariff tariff;
        Desk() { tariff = makeTariff(); }
        Tariff makeTariff() { return new Tariff(posted); }
        void sell(int zones) { printTicket(tariff.fee(zones)); }
        void printTicket(int amount) { System.out.println(amount); }
    }

    static class LazyDesk {
        private Tariff cached;
        Tariff tariff() {
            if (cached == null) cached = new Tariff(posted);
            return cached;
        }
        int quote(int zones) { return tariff().fee(zones); }
    }

    public static void main(String[] args) {
        assert Tariff.feeFor(2, 3) == 6;
        var desk = new Desk();
        var lazy = new LazyDesk();
        var probe = new Desk() {
            int printed;
            @Override Tariff makeTariff() { return new Tariff(11); }
            @Override void printTicket(int amount) { printed = amount; }
        };
        var fixed = new LazyDesk() {
            final Tariff known = new Tariff(1);
            @Override Tariff tariff() { return known; }
        };
        posted = 5;
        desk.sell(2);                    // 输出 6：开门时已取单价 3
        probe.sell(2);
        assert probe.printed == 22;      // 真正的 sell，用测试票价，只记录不打印
        assert lazy.quote(2) == 10;      // 首次使用取到新单价 5
        posted = 7;
        assert lazy.quote(2) == 10;      // 复用首次取到的票价
        assert fixed.quote(2) == 2;      // 所有业务访问都经过 getter
    }
}
```

预期只有正式 `desk.sell(2)` 打印一行 `6`。静态测试不建售票台；`probe` 则必须建一个实例，`sell` 的真实计算才能把 `22` 交给被覆写的打印调用。若让惰性 getter 每次都按挂牌价重建，第二次 `lazy.quote(2)` 就会得到 `14` 而不是 `10`。这条断言区分的是“首次使用时取一次”和“每次都取”，不是泛泛地证明两种实现都能卖票。

## 来源与边界

底本：Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印，第 25 章 *Dependency-Breaking Techniques*，印刷 pp. 345–355（PDF 第 368–378 页）；p. 356 起已是下一项。本页的包校验、页面样式和两种工作流引擎来自书中；首印清单差异按所列页逐处说明。创建时刻对照图、故障与改价的推演、售票台程序均为本站讲解，并非作者的测试结果。构造时分派可对照[《Java 语言规范》§12.5，例 12.5-2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html#jls-12.5)和 [C++ 工作草案 N4950，\[class.cdtor\]/4](https://timsong-cpp.github.io/cppwp/n4950/class.cdtor#4)；Java 练习不模拟 C++ 的构造期分派或指针所有权。
