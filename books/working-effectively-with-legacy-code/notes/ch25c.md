# 第 25 章｜接口与静态依赖（技法 9–12）

假设测试已经准备好一个假对象，生产代码会用它吗？如果障碍是参数只接受具体类，可以提取类型：**提取实现类把旧名字留给接口，提取接口把旧名字留给实现。** 如果障碍是调用点根本不接收对象，就要找另一处选择的机会：把一个对象传给这次调用，或者改掉所有调用者共同查询的那个实例。后一种办法改的行数可能更少，影响的调用者反而更多。

## 提取实现类（Extract Implementer，印刷 pp. 356–361）

[第 7 章的表单处理器](ch07.md)只想向 `ConsultantSchedulerDB` 索取数据，不想为测试连接真库；许多客户却已把这个恰当的角色名写进了类型声明。若让旧名表示契约，这些客户不必跟着换名。要改的是**谁来实现它、谁在创建它**。

Feathers 在这里用 C++ 的 `ModelNode` 演示。先把类声明复制到 `ProductionModelNode`：内部、外部节点列表、权重和私有辅助方法都随具体实现走。原来的 `ModelNode` 只留公开操作，把 `addExteriorNode`、`colorize` 等声明改为纯虚函数；原例还给纯虚析构函数提供了定义。现在让 `ProductionModelNode` 公开继承 `ModelNode`，由它提供原有行为。持有 `ModelNode*` 的客户仍可对节点发出原来的请求，测试则可提供另一种节点。

分两次看编译反馈：先编具体实现，找出未对齐的签名；再编其他代码，原先直接创建 `ModelNode` 的地方不能创建抽象类了，应改为创建 `ProductionModelNode`。顺手检查旧头文件里哪些包含只为实现所需。**创建点仍依赖具体类型**；若它们散落各处，仅仅换掉 `new` 后面的名字并没有集中这种依赖。

名字值得保留，不等于总值得这么搬。书中另画了 Java 的 `Node → ModelNode → LinkageNode`：中间类要用父类的受保护实现，子类又要用中间类的实现。要把旧名都留下，就得从 `Node` 开始分出生产类，并把依赖原实现的子类接回正确的生产类。若目的只是给一个客户换个节点，另给接口取名通常比重排这棵继承树直接。

## 提取接口（Extract Interface，印刷 pp. 362–368）

这一次不用移动具体行为。`PaydayTransaction` 的测试要运行发薪交易，核对测试数据库里编号 12 的支票；它不想附带创建真实的 `TransactionLog`。与[第 9 章审核器只需从连接取得报告](ch09.md)一样，先问客户到底用了哪项服务，而不是问原类总共有多少个公开方法。

原书先建一个空接口 `TransactionRecorder`，让原类 `TransactionLog` 和测试类 `FakeTransactionLog` 都实现它。**旧名 `TransactionLog` 仍是原来的具体类**；只把要接受替身的参数、引用改为 `TransactionRecorder`。重新编译，`log.saveTransaction(this)` 会报错：空接口还没声明这个操作。这才把 `saveTransaction` 的签名加入接口，并让假日志接住这次调用。此处测试断言的是支票，不是日志内容，假日志不必真的保存交易。`recordError` 虽属于真日志，却不是这条路径的需要，不必为它扩大接口。重构工具也可以按所选方法提取；逐项根据编译错误补声明的好处，是能看清每一项是谁需要的。

**编译成功不保证分派没变。** 书中 C++ 的 `BondRegistry*` 实际可以指向 `PremiumRegistry`。若两类各有同名同签名的非虚 `newFixedYield`，原调用按指针的声明类型选基类版本；为抽接口而将它变成虚函数，旧调用可能悄悄改走派生类版本。遇到这种层次，可另取名字增加虚方法，由它转发给原操作，并分别核对各派生类该执行哪份行为。Java 的静态方法也不会因为接口上写了同类操作，就成为可覆盖的实例方法。

**首印清单的边界。** p. 368 说 Java 的实例方法都是虚方法，这句话不能用来判断测试子类一定能接住调用：`private` 方法不参与覆写，`final` 方法禁止覆写。第 22 章的[商品面板显示方法](ch22.md)就是反例。另一个容易照抄错的地方在 p. 366：`FakeTransactionLog` 实现接口的 `saveTransaction` 少印了 `public`，不能把接口的公开操作收窄成包内可见。

## 引入实例委托方法（Introduce Instance Delegator，印刷 pp. 369–371）

`SomeClass` 直接调用 `BankingServices.updateAccountBalance(id, sum)`。想测的是“是否为这个账户更新这笔金额”，原调用却可能真的更新余额。即使测试创建了假服务，这行代码也没有接收对象的位置。[第 14 章所说的覆写受限](ch14.md)有同样的症状；这里的有利条件是银行服务类归自己改，不必改第三方库。

作者**先保留静态方法及其方法体**。在 `BankingServices` 上另设一个可覆盖的实例方法 `updateBalance`，接受相同的账户和金额，原样转发给 `updateAccountBalance`。再让被测方法接收外部传入的 `BankingServices services`，只把需要隔离的那一处改为 `services.updateBalance(id, sum)`。生产传普通对象，仍然更新余额；测试可以传记录参数的对象，检查账户和金额，而不触发静态操作。若在被测方法里固定 `new BankingServices()`，虽然调用形式变了，测试仍选不到记录器。

旧的静态调用者不会自动经过委托，也无需为了一个测试一并迁移。等所有调用都已通过实例方法，才考虑将方法体移入实例方法并删除静态入口。若静态操作只是快速、确定的纯计算，并未挡住测试，不必为它制造替身。

## 引入静态设置方法（Introduce Static Setter，印刷 pp. 372–376）

[第 9 章的 `Facility` 构造器](ch09.md)会自行查询全局许可证仓库；测试手里有自己的仓库，并不意味着构造器会用它。这里的 C++ 原例里，`MessageRouter::route` 同样不接收路由器：它通过 `ExternalRouter::instance()->getDispatcher()` 取得派发器，非空才发送消息。要替换的是**那条查询将返回谁**，不是把 `instance()` 这个静态方法覆写掉。

`ExternalRouter` 原先在第一次查询时才创建实例。作者增加 `setTestingInstance` 来改写持有实例的静态指针；若构造器原是私有的，就放宽为 `protected`，让测试能创建 `TestingExternalRouter`。它覆写实例方法 `getDispatcher()`，交出假派发器。测试要在业务代码查询之前安装替身；同一静态槽位的后续查询都会得到它。另一例 `RouterFactory` 则每次创建新路由器：要保持“每次给新对象”的约定，就让静态工厂委托给可替换的 `RouterServer`，不是缓存一只假路由器反复返回。

**p. 375 的 Java 工厂不能原样编译。** 清单把 `RouterFactory` 写成 `implements RouterServer`，却用静态 `makeRouter` 充当接口实例方法。修正时要保留两个角色：工厂类只提供静态入口，不实现该接口；它保存的 `RouterServer` 实例才实现 `public Router makeRouter()`，返回路由器而不是提供者。设置方法应为 `static void setServer(RouterServer replacement)`，给静态字段赋值，不用 `this`；测试调用 `RouterFactory.setServer(...)`，而不是向接口调用 setter。这样改后，换掉的是负责创建的对象，生产入口仍能每次创建一只新路由器。

代价在还原。作者指出 setter 改的是所有测试都看得到的状态；若残留状态会左右下一条用例的结果，可在 `setUp` 和 `tearDown` 都恢复已知初态（书中将 `Node.count` 归零）。**恢复初态不一定是装回同一对象**：原例的 C++ setter 先 `delete _instance` 再接收新指针，不能保存被删掉的旧指针，结束时又装回去；还得确认没有使用者继续解引用它。放宽构造权限也减弱了类强制唯一性的能力。若只有一两个调用者，直接传参往往比让所有测试承担清理义务合适。即使暂用 setter，也可以逐步减少全局查询。

### 本站小实验：午后还能接单吗？

下面把两种**不同作用域**的选择放在一起对照：一条入口收参数；另一条代表仍去查询共享设置的旧客户。`Cutoff` 的生产实例把查询转发给原静态配置方法。把代码存为 `CutoffDemo.java`，用 JDK 11 或以上运行 `java -ea -Ddispatch.cutoff=17 CutoffDemo.java`（`-ea` 打开断言）。

```java
class CutoffDemo {
    static class Cutoff {
        static int configuredHour() { return Integer.getInteger("dispatch.cutoff", 17); }
        int hour() { return configuredHour(); }

        private static Cutoff current = new Cutoff();
        protected Cutoff() {}
        static Cutoff current() { return current; }
        static void setForTest(Cutoff replacement) { current = replacement; }
    }

    static boolean accepts(int hour, Cutoff cutoff) { return hour < cutoff.hour(); }
    static boolean legacyAccepts(int hour) { return accepts(hour, Cutoff.current()); }

    public static void main(String[] args) {
        Cutoff noon = new Cutoff() { @Override int hour() { return 12; } };
        Cutoff original = Cutoff.current();
        assert !accepts(13, noon);     // 只给这一次调用换了截止时间
        assert legacyAccepts(13);      // 旧客户仍取 17 点
        try {
            Cutoff.setForTest(noon);
            assert !legacyAccepts(13); // 重新查询共享入口，得到 12 点
            assert accepts(13, original); // 已经拿到的引用没有变
        } finally {
            Cutoff.setForTest(original);
        }
        assert legacyAccepts(13);
        System.out.println("13 点：局部拒单，共享设置还原后接单");
    }
}
```

这里能装回 `original`，是因为示例只改 Java 引用，没有销毁旧对象，也没有修改其内部状态。`finally` 可以在断言失败时还原，却不能防止两个并发用例在执行中覆盖同一设置；若两者必须同时运行，应给各自的调用传依赖，或给用例独立的进程。

## 来源与边界

底本：Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印，第 25 章 *Dependency-Breaking Techniques*，印刷 pp. 356–376（PDF 页序 379–399）。`ModelNode` 的两种层次、发薪交易与债券注册表、静态银行服务、路由单例及全局工厂均来自各节；这些案例互相独立，并非一次改造的四个步骤。接单实验、对缓存引用与并发清理的说明是本站推演。印刷 p. 377 已进入 *Link Substitution*，不在本页范围内。

语言规则核对（2026-11-29）：[《Java 语言规范》§8.4.8，方法的继承、覆写与隐藏](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.8)；[§8.4.3.3，final 方法](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.3.3)。
