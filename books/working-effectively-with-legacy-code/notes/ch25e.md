# 第 25 章｜上移特性、下移依赖与替换调用目标（技法 17–20）

排班器的测试只想算空档时间，却得先面对数据库。该搬走计算，还是搬走数据库访问？两种做法都能让测试跑到同一份计算上，但生产代码的创建点要不要改，答案不同。后两项技法不搬算法，而是改变调用目标的选法：给一个共享函数指针赋值，能同时影响多个客户；覆写某个收银对象的取值方法，却不用改全店的库存来源。

## 上移特性（Pull Up Feature，印刷 pp. 388–391）

先划出要测的那一组行为。书中的 Java `Scheduler` 既能更新排班，又能用 `getDeadtime()` 计算空档。更新时的 `validate` 要访问数据库；计算会读排班项列表、判断项目是否共享、取得时长，却**既不直接、也不间接调用数据库**。可借[第 20 章的特征草图](ch20.md)从计算方法向外追：别因为同属一个类就把验证也搬走，反过来也别漏掉辅助方法实际使用的字段。如果沿调用链最终还是要查库，仅仅换个父类放计算并不能隔离它。

作者新建抽象父类 `SchedulingServices`，把**要测的方法、它用的辅助方法和那一份 `items`** 上移，原生产类 `Scheduler` 改为继承它，保留更新、验证和数据库依赖。按原签名搬，利用编译器找缺少的引用；搬完要让生产类真正继承同一实现，不能在上下两层各留一个同名字段或一份计算。生产端仍创建 `Scheduler`。测试则创建另一个子类 `TestingSchedulingServices`：它只提供放入排班项的入口，然后调用**继承来的** `getDeadtime()`。书中加一个基本排班项后期望结果为 `2`；这条断言不经过 `Scheduler.validate`，也不证明更新排班有效。

父类标为抽象，是为了表明它不应独立实例化，并不是说计算方法也要变成抽象方法。这样的父类可能只是为测试暂时聚在一起的一组服务，不一定是好的长期职责；有了保护，仍可让 `Scheduler` 把验证委托给独立对象。首印 pp. 389–390 摘录中，计算调用 `clockTime()`，展示的辅助方法却叫 `getClockTime()`；实际搬移时须核准名字与签名。测试子类还直接对 `items` 调 `add`，完整夹具须先初始化列表，不能把节选当成完整类。

## 下移依赖（Push Down Dependency，印刷 pp. 392–395）

这次**留下要测的判断，搬走需要特定环境的实现**。C++ 的 `OffMarketTradeValidator::isValid` 检查交易日期、目的地和时段，再调用 `showMessage()`，最后返回标志位。后者不只显示提示：它调用 Windows 消息框，在重试分支还可能显示提交对话框、撤销上一次提交并改写标志；中止也能把标志改回假。和[第 10 章点一下就弹出真实窗口的处理器](ch10.md)一样，要先分清“规则作了什么判断”和“界面最后怎样处置”。若测试程序连 UI 库都不能链接，只在测试子类覆写方法、却把依赖 UI 的定义仍编进所需目标文件，不一定能构建成功。

原类 `OffMarketTradeValidator` 变成抽象类：保留交易、标志和 `isValid` 的实现，把 `showMessage` 留成受保护的纯虚操作。新生产子类 `WindowsOffMarketTradeValidator` 接走 UI 实现和相应依赖；生产创建点现在要造这个具体类。测试只链接规则所需的代码，实例化与 Windows 版**平级**的 `TestingOffMarketTradeValidator`，把 `showMessage` 覆写为空。用两个初始标志均为假的新对象，分别喂入满足三项条件的交易和目的地不合格的交易，预期一真一假；若漏掉目的地检查，第二个结果就会错。这是本站据书中判断设计的对照，测的是**没有交互修改判定时**的规则，不是重试、中止或撤销。将来可以把重试的业务决定提回可测的一侧，只让对话框调用留在界面对象中。

**首印 C++ 片段不能直接拼起来。** p. 393 的 `if` 条件少一个右括号；`isValid() const` 又给非 `mutable` 的 `flag` 赋值，并调用非 `const` 的 `showMessage()`。修整时先核对 `TradeValidator` 的真实接口：若该操作本来就修改验证器且契约允许，应使声明与实现一致地采用非 `const` 签名。两个具体子类还要把 `Trade&` 交给基类构造器，不能假设存在无参基类构造器。这些是清单的接线问题，不是为了让测试通过就该删掉的业务条件。

## 用函数指针替换函数（Replace Function with Function Pointer，印刷 pp. 396–398）

过程式 C 程序把接收的数据包记录送到在线数据库。想测调用方传了哪条记录、哪个接收时间，不想真的入库。原书把原 `db_store` 函数的声明和定义一起改名为 `db_store_production`；把 **`db_store` 这个旧名字留给签名兼容的函数指针变量**。生产环境在第一次使用前让它指向原实现，测试则可装入记录参数的函数。重新编译后，普通调用 `db_store(record, time)` 写法未变，执行时却是调用指针当时指向的函数。不再需要为换假函数而重拆库；但只要生产接线仍引用真实现，指针本身不会替你消除那项链接依赖。

**范围由指针变量放在哪里决定。** p. 396 的 `base_operations` 是作为参数传入的函数表：两次调用可以传不同的表，不用改别人的设置；[第 19 章的贷款计息](ch19.md)就是这种做法。pp. 397–398 的 `db_store` 却是一个共享槽位：改一次，所有随后**读取同一变量**的调用者都跟着变；先前复制出来的函数指针不会被改写，直接调用 `db_store_production` 的路径也不经过它。这不同于链接时选定一个函数定义。p. 398 所说的编译期改造是指不必切换链接方案，不是说运行时不能重新赋值。

**多源文件 C 程序的落点。** p. 397 在头文件里直接写函数指针变量，没有 `extern`；把这种暂定定义放进多个翻译单元，会造成重复定义问题。可先用 `typedef` 给精确匹配的指针类型命名为 `StoreFn`，头文件只放 `extern StoreFn db_store;`，由一个 `.c` 文件定义 `StoreFn db_store = db_store_production;`。旧的函数名与新的变量名不能并存为同作用域的两个声明；旧客户也须重编，不能拿原先调用函数符号的目标文件当成已迁移。p. 396 的热身片段另有两处明显不一致：示出的是 `maximize` 却赋了 `default_maximize`，`base` 声明为指针却以点号访问成员；后者应使用 `->`。

### 本站小实验：换一条运费规则，哪个入口跟着变？

下面的 C 程序不访问数据库。报价和结算是两个独立入口，各自在调用时读取同一个运费指针。把它存为 `postage.c`，运行 `cc -std=c17 -Wall -Wextra -pedantic postage.c -o postage && ./postage`。

```c
#include <assert.h>
#include <stdio.h>

typedef int (*Postage)(int kg);
static int regular(int kg) { return 3 * kg; }
static int express(int kg) { return 5 * kg + 1; }
static Postage postage = regular;

static int preview(int kg) { return postage(kg); }
static int checkout(int goods, int kg) { return goods + postage(kg); }

int main(void) {
    Postage saved = postage;
    assert(preview(2) == 6 && checkout(20, 3) == 29);
    postage = express;
    assert(preview(2) == 11 && checkout(20, 3) == 36);
    assert(saved(2) == 6);
    postage = saved;
    assert(preview(2) == 6 && checkout(20, 3) == 29);
    puts("报价和结算一起切换，旧指针仍用原费率");
}
```

若结算绕过指针直接调用 `regular`，切换后的结算就是 `29` 而不是 `36`，第二组断言会失败。这里的 `static` 限制的是变量名在别的源文件中的可见性，不是每个调用者有一份变量。顺序执行时要在用例之间恢复槽位；若两个用例并行改它，事后恢复也阻止不了执行中互相干扰。在 C 中无同步地跨线程读写它还会构成数据竞争。需要同时使用不同运费时，宜分别传入各自的规则，而不是争用同一槽位。

## 用取值方法替换全局引用（Replace Global Reference with Getter，印刷 pp. 399–400）

Java 的 `RegisterSale.addItem` 根据条码向 `Inventory.getInventory()` 查询商品，再把结果放进本次销售的条目里。写成静态方法调用而非读全局变量，并没让库存的来源由收银对象选择。和[第 9 章构造器自行取得许可证仓库](ch09.md)一样，测试手里虽有替身，旧路径却不会向它要东西。

在**使用者 `RegisterSale`** 上加受保护、可覆写的实例方法 `getInventory()`，其默认实现仍返回 `Inventory.getInventory()`；把该类内原先直取全局库存的地方都改经这个方法。`TestingRegisterSale` 覆写它，交出自己持有的 `FakeInventory`；后者负责从条码给出测试商品。书中为了派生假库存，把单例的私有构造器放宽为 `protected`。如果具体库存类型本身也妨碍构造，可再提取只含所需查询的接口。这里没有给单例赋新值，也没有把原本每次查询的操作改成惰性缓存。

最小的辨别法是让假库把指定条码对应到一个只在测试中存在的商品，在 `TestingRegisterSale` 上调用继承来的 **`addItem`**，然后检查销售条目中确实有那个商品。只断言 getter 返回假库，发现不了 `addItem` 漏改、仍走静态查询。这个替换只管经过该接收对象的 getter 的调用；同时存在的普通 `RegisterSale` 依然查原库存。需要改的是这一次销售的来源，不是让所有收银对象一起换库。

## 来源与边界

底本：Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印，第 25 章 *Dependency-Breaking Techniques*，印刷 pp. 388–400（PDF 页序 411–423）。排班空档、Windows 交易验证器、过程式函数表与数据包入库、收银查库存分别来自这四节，并非一条连续的重构链。清单中的签名、成员访问和声明问题按上述首印页码标出；交易的正反样本、运费实验、库存断言与并发说明为本站讲解。p. 401 开始的 *Subclass and Override Method* 不在本页范围内。
