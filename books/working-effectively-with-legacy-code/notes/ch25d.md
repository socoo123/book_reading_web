# 第 25 章｜在哪里换掉依赖？（技法 13–16）

要让测试不碰外部设备，有时一行调用代码都不用改，只须换掉测试程序链接的库。有时却要让同一程序里的两个对象、甚至同一对象的两次调用，各自选用不同的协作者。前三项技法的分界是**谁在什么时候做选择**；第四项问的是另一件事：如果计算只需要几个值，何必把整个对象带进测试？

## 链接替换（Link Substitution，印刷 pp. 377–378）

`account_deposit(amount)` 是一个普通的 C 函数调用。测试准备好另一份存款函数，并不会使这行代码自动调用它。Feathers 的做法是让测试库提供**同名、同签名**的定义；构建测试可执行文件时选它，不选生产定义。调用方可以沿用原来的目标文件。接缝在那次外部调用，**启用点在测试目标的链接配置**，不在运行到这一行的时候。这正是[第 4 章 CAD 绘图调用](ch04.md)可以不改源码就换画笔的原因。

原例的替代函数并不真的存款，而是向一张共享调用表追加一条记录，标出“存款”和实参金额。若多个替代函数都记到这张表，就可以断言先做了什么、后做了什么。空实现只能隔离外部动作，不能区分“存两次 10”和“存一次 20”；只查总额也不能。用全局表时，各用例要从空记录开始。库若像绘图设备那样主要接收命令、客户很少依赖返回值，这个办法尤其省事；若客户的下一步取决于上一步查询结果，替代库还得兑现相应的返回协议。

只替换确实经外部符号解析的调用；若调用已内联或在源文件内绑定，单换一个库未必有用。生产与替代定义最好共用声明，符号同名不等于参数或返回值一定兼容。作者推荐的是替换外部 C 库，并明确说自己未试过对 C++ 类这样做；Java 的近似做法是让测试类路径为同一全限定名选中另一份兼容的类，而不是覆写一个方法。与[第 19 章的函数指针表](ch19.md)相比，链接替换不用逐个改调用点，但在同一个普通静态链接目标里，不能让两个调用点各自绑定这个符号的不同定义。与[上一页的静态 setter](ch25c.md)相比，这里也没有一项要在测试结束后设回去的运行时配置；需要分清的是测试产物与发布产物。

## 构造器参数化（Parameterize Constructor，印刷 pp. 379–382）

`MailChecker` 的客户原来只给一个检查间隔。构造器把间隔存好，却也自行 `new MailReceiver()`；测试想控制后续收信，用旧入口构造时就已经错过了选择点。在[第 9 章的邮件分发器](ch09.md)里，这种时机差别更明显：服务连接和注册就发生在构造期间，等构造完再换字段太迟。

书中增加一个同时接收 `MailReceiver` 和间隔的构造器。这个入口把传入的接收器存入字段，不再另造一个，也保留原来的间隔初始化。原先只收间隔的构造器则负责创建真正的接收器，再用 `this(new MailReceiver(), checkPeriodSeconds)` 转到新入口。**保留两种创建方式，只保留一份初始化逻辑。** 旧客户不必改；测试可以同时创建两个检查器，各自保存不同接收器，既不共享设置，也不用事后恢复。前提是传入类型确实能提供所需的替代行为；增加一个仍在内部被 `new` 覆盖的参数毫无用处。

代价是原来藏在类里的依赖类型出现在构造签名上，新的生产客户也可能依赖它。p. 382 还比较了 C++ 的默认实参：把 `new EquipmentDispatcher` 写进 `AssemblyPoint` 的构造声明，的确能少写一个重载，但求值要见到 `EquipmentDispatcher` 的完整定义；原本声明一个指针只需前置声明，现在头文件要带进另一份头文件。**首印 p. 382 步骤 3 有方向笔误：**前一分句说旧构造器调用旧构造器；按 p. 381 的完成例，应是旧入口创建默认对象后调用**新**入口，不是自己调用自己。

## 方法参数化（Parameterize Method，印刷 pp. 383–384）

C++ 的 `TestCase::run()` 原本在每次运行时删除先前的 `m_result`，新建 `TestResult`，然后执行准备、测试和收尾。测试若要接住某一次运行的失败，应当在**那次调用**上指定接收结果的对象，不必为了换接收者重造整个 `TestCase`。书中让 `run(TestResult *result)` 把传入指针存为 `m_result`，让测试体使用它、让失败分支向它报告；无参 `run()` 只创建默认 `TestResult` 并转发。旧客户仍是每次运行得到新结果，而不是构造 `TestCase` 时建好一份，以后反复使用。与构造器参数化的差别在**何时能选**，并不意味着方法形参一定不会被保存。

这里有两个不能照抄的细节。**首印 p. 383 第一段无参清单**在 `catch` 里写 `result->addFailure`，这段里没有名为 `result` 的形参；按所示字段应向 `m_result` 报告。其次，每次调用还会 `delete m_result`：传入的指针并非只借用到返回为止。若把栈对象地址传进去，下次就可能非法删除；若再次传回当前保存的同一指针，就会先删再用。移植这段代码时，应先定清谁拥有、谁销毁结果，不能把测试方便传入的任何指针都当作可接管的对象。

这个入口也会把 `TestResult` 暴露给更多客户。重载不易辨认时，书中建议新入口可取名 `runWithTestResult`；若根本不想公开这个参数，可比较[提取并覆写工厂方法](ch25b.md)：把创建放在可覆写的方法里，让测试子类选择，普通客户仍只见 `run()`。这两种办法都能替换内部创建，但只有传参能让持有同一对象的客户逐次显式选择。

## 改用基本值传参（Primitivize Parameter，印刷 pp. 385–387）

音乐编排工具要判断一段音型放不放得进序列的空隙。理想入口是 `Sequence::hasGapFor(pattern)`，但造 `Sequence` 会牵出领域对象和持久化框架；改传一组 `Event` 仍甩不掉构建依赖。**关键发现不是“可以传整数”，而是这项判断只读各事件的时长。** 这与[第 2 章的 responder 只需要发票 ID、不需要整个 servlet](ch02.md)是同一个问题。

书中先用两个 `vector<unsigned int>` 表示原序列与音型的时长，在夹具里直接测自由函数 `SequenceHasGapFor`；所示的一个正例是原序列 `[1, 0, 0]` 配音型 `[1, 2]`，预期能放下。书里没有给出完整的空隙判定算法，不能据此断言“比较两个总时长”就是规则。然后才接回领域入口：`Sequence::hasGapFor` 分别从自己和 `pattern` 取得时长副本，把两者交给自由函数。与方法参数化不同，这里不是给某项服务选一个替身，而是让真正的判断在不创建领域对象的情况下运行。

绿色的自由函数测试没有覆盖“从哪个对象、按什么顺序读出了哪些时长”。为取得这点隔离，表示细节离开了类、数据被复制、行为散在类外，原有持久化依赖也还在。p. 386 的 `getDurationsCopy() const` 清单还用 `vector<Event>::iterator` 遍历；若 `events` 是普通非 `mutable` 成员，应使用 `const_iterator` 或让编译器推导，不能从常量容器取得可写迭代器。Feathers 把这项技法当作愿意回来补救时的权宜之计，不是把领域接口永久拆成整数袋。待原类能进夹具，补测取值与委托，把计算收回类中；若空隙查找已长成独立职责，也可沿着[第 6 章的萌芽类](ch06.md)形成 `GapFinder`。

### 本站小实验：同一个分拣口，谁决定亮什么灯？

以下是原创 C++11 实验。包裹宽度**恰好等于**货架限宽时亮绿灯。`fits` 的测试不需要造包裹；货架在建分拣口时选定；面板可以只为一次检查更换；不传面板时，外部符号 `lamp` 的实现则由链接决定。把下面的代码存为 `gate.cpp`：

```cpp
#include <cassert>

extern "C" void lamp(int green);
struct Parcel { unsigned width; };
struct Rack { unsigned limit; };
struct Panel { void (*show)(int); };

bool fits(unsigned width, unsigned limit) { return width <= limit; }

class Gate {
    Rack rack;
public:
    Gate() : Gate(Rack{4}) {}
    explicit Gate(Rack selected) : rack(selected) {}
    void check(const Parcel& parcel) const { check(parcel, Panel{lamp}); }
    void check(const Parcel& parcel, Panel panel) const {
        panel.show(fits(parcel.width, rack.limit));
    }
};

int main() {
    assert(fits(4, 4) && !fits(5, 4));
    const Parcel box{4};
    Gate{}.check(box);
    Gate narrow(Rack{3});
    static int observed = -1;
    narrow.check(box, Panel{[](int green) { observed = green; }});
    assert(observed == 0);
    narrow.check(box);
}
```

在存放 `gate.cpp` 的空工作目录执行。两个 C 文件只是同一个外部符号的两种定义，演示版生产面板也只打印，不操作设备：

```sh
printf '%s\n' '#include <stdio.h>' 'void lamp(int green) { puts(green ? "lamp green" : "lamp red"); }' > panel.c
printf '%s\n' '#include <stdio.h>' 'void lamp(int green) { puts(green ? "trace 1" : "trace 0"); }' > trace.c
c++ -std=c++11 -c gate.cpp -o gate.o
cc -c panel.c -o panel.o
cc -c trace.c -o trace.o
c++ gate.o panel.o -o gate-panel && ./gate-panel
c++ gate.o trace.o -o gate-trace && ./gate-trace
```

第一份程序依次打印 `lamp green`、`lamp red`；第二份依次打印 `trace 1`、`trace 0`。同一个 `gate.o` 没有重编。三次检查却各只打印两行：中间那次由传入的记录面板接住了红灯，最后一次仍走默认面板。若误把限宽比较写成 `<`，恰好等宽的断言会失败；若带参方法仍使用默认面板，`observed` 就停在 `-1`。这几个观察分别核对了规则和接线，不能证明真实设备会亮灯。

## 来源与边界

底本：Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印，第 25 章 *Dependency-Breaking Techniques*，印刷 pp. 377–387（PDF 页序 400–410）。存款记录、邮件接收器、测试结果与音乐序列均为对应节的书例，并非同一程序的连续改造。对指针所有权、常量迭代器的说明与分拣口实验是本站分析；没有据一个音乐正例补写原书未给出的算法。印刷 p. 388 起为 *Pull Up Feature*，不在本页范围内。
