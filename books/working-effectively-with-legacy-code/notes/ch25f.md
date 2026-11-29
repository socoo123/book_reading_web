# 第 25 章｜替换何时生效（技法 21–24）

测试明明造了一个不会连硬件的子类，为什么刚创建对象就连上了硬件？判断替换是否管用，要沿着调用顺序问两件事：**第一次不想要的动作发生前，谁已经选定了实现？这个选择还会影响哪些对象？** 下面四节换的分别是接收对象上的方法、某个对象持有的部件、编译进类型的部件，以及整个类对一个方法名的解释。

## 子类化并覆写方法（Subclass and Override Method，印刷 pp. 401–403）

`MessageForwarder` 的公开操作会调用私有方法 `createForwardMessage`。后者拿邮件会话创建 `MimeMessage`，填写地址、主题和正文。若要测的是消息能否转交到下一站，没必要为了构造消息而打开真实会话。Feathers 把这个已有的 Java 方法从 `private` 改成 `protected`，让 `TestingMessageForwarder` 覆写它，返回根据输入构造的 `FakeMessage`。**测试要创建这个子类，却仍要调用继承来的公开操作**；生产仍创建 `MessageForwarder`。决定走哪一份方法体的是调用时的接收对象，而不是当前是否在跑测试。

选能达到目的的最小一组已有方法。覆写可以隔开外设，也可以记录参数：[第 10 章的命令处理器](ch10.md)让测试子类接住显示文字，真正解析命令、拼出文字的代码仍在运行。反过来，假如需求是“转发时保留主题”，把整个 `createForwardMessage` 换成自己填好主题的假消息，恰好绕过了该验证的代码。图 25.6 用透明纸叠在账户代码上说明这种选择：盖住存款日志，不盖住余额更新。若两者还没分成方法，抽取本身也是一次需要保护的改动，不宜只为测试便利就大拆方法。

**首印 p. 403 的可见性口诀要按语言读。** Java 的 `private` 不参与覆写，`final` 禁止覆写，`static` 不是这个实例分派点；书例改成 `protected` 可让包外子类覆写，但同包子类也能覆写包可见的实例方法，并非一律至少要 `protected`。C++ 则要求基类提供虚函数，`private virtual` 也能被派生类覆写；用 `override` 可让编译器发现签名没对上。即便签名对上了，构造中的调用仍有另一条边界。

## 取代实例变量（Supersede Instance Variable，印刷 pp. 404–407）

书里先用 C++ 的 `Pager` 出一道判断题。它在构造器里调用虚方法 `formConnection()`，也在 `sendMessage()` 里调用同一方法。创建 `TestingPager` 时，正在执行 `Pager` 构造器，对正在构造的自身作虚调用，选中的是 `Pager::formConnection`，**不是**更派生的空实现；等构造完成，从继承来的 `sendMessage()` 发起的调用才走测试版。不是“C++ 构造器不能调用虚函数”，而是此时不能越过正在构造的这一层。p. 405 正文的 `Page::formConnection` 指前页的 `Pager::formConnection`。Java 此时可以进入子类覆写，但子类字段可能尚未初始化，也不能把它当成任意使用子类状态的机会。

`Pager` 说明**覆写来不及**，并不是说事后换个字段就能取消这次硬件访问。技法的正例是另一类 `BlendingPen`：构造器通过 `ParameterFactory` 建立 `m_param`，给它加入三种选择，并设置初始选项。测试能接受这个初始化，只想观察画笔**以后的**请求。于是先正常造笔，再调用专用的 `supersedeParameter`，让该笔的 `m_param` 指向记录器，最后才调用要测的操作。若该操作通过 `m_param` 发出一次请求，记录器只应看到这一次；不应期待它收到构造时的三次 `addChoice`。如果后续行为需要那些选项，必须给替身准备相应状态。

书中的替换口先 `delete` 旧指针指向的对象，再保存新指针。这要求先弄清所有权：旧对象能否由这支笔销毁，别的成员或外部客户是否仍引用它，新对象以后由谁释放？直接把旧地址传回去，或把栈上对象交给一个稍后会 `delete` 它的所有者，都不成立。`supersede` 这个少见前缀便于排查生产代码有没有误用；它不是鼓励给每个部件都加公共 setter。与修改全局工厂不同，它只换这一支笔，而且只影响随后从这个字段取得对象的调用。

[第 9 章的画布光标](ch09.md)适合这样权衡：内部装配很绕，旧部件可以安全建立，只须观察后来的绘制。若旧部件直到构造后才用，可考虑[提取并覆写 getter](ch25b.md)，延迟到第一次使用再选择；若真实连接在构造时就不可接受，应让构造器从一开始收到替代依赖。两者都不同于先接受构造副作用，再换部件。

## 模板重定义（Template Redefinition，印刷 pp. 408–411）

[第 3 章的网桥](ch03.md)不该为了验证路由就非得接上设备。这里的 C++ `AsyncReceptionPort` 有同类困难：接收循环要测试分段逻辑，套接字却是一个按值存放的 `CSocket` 成员，测试手里拿一只假套接字也放不进去。

作者把端口改名为类模板 `AsyncReceptionPortImpl<SOCKET>`，把那个成员的类型换成 `SOCKET`，让模板实现对实例化处可见。生产用 `typedef` 把 `AsyncReceptionPortImpl<CSocket>` 命名为原来的 `AsyncReceptionPort`；测试则实例化 `AsyncReceptionPortImpl<FakeSocket>`。假类型只须支持这段代码实际用到的构造和 `receive` 操作，不必继承 `CSocket`。**在编译时选择模板实参，得到的是不同类型**：两者可在同一进程并存，却不能把已造好的生产端口临时切到测试类型。别名保住了普通客户源码中的旧名字；它不保证原有 `class AsyncReceptionPort;` 前置声明仍合法，也不保证二进制兼容。

代价和原问题相反：省了虚分派和运行时装配，却通常要把原在 `.cpp` 里的方法体放进头文件，客户可能因实现改动而重新编译。书中更看好一种本已模板化的场合：`CollaborationManager` 原来让测试选联系人类型，却固定持有 `ContactManager<联系人类型>`；把模板参数改为**管理器类型本身**，测试才能替换真正挡路的成员。不宜只为替换一段方法体就凭空找个无关的类型参数。

**首印 pp. 408、409 有一处会改变结果的疏漏。** 两份循环都印作 `if (n = m_segmentSize - 1)`，这是赋值。假设共有三段，整段 4 字节，末段 2 字节：第一轮便把 `n` 改成 2，条件为真，只请求 2 字节，随后递增到 3 退出。若要判断“当前是末段”，应为 `==`，相应记录是 `[4, 4, 2]`。更换成员类型本身不会修好循环；接手真实代码时要把记录现状与批准修错分开。

**本站小实验：只数总量和逐段记录有何不同？** 下面另用分段器表达“末段用剩余长度”的约定，不是原书清单。两种部件不共享基类，也不进行网络操作。存为 `segments.cpp`，运行 `c++ -std=c++17 segments.cpp -o segments && ./segments`；预期正常退出，无输出。

```cpp
#include <array>
#include <cassert>
#include <cstddef>

struct Meter {
    int total = 0;
    void take(int size) { total += size; }
};
struct Trace {
    std::array<int, 3> sizes{};
    std::size_t count = 0;
    void take(int size) { sizes.at(count++) = size; }
};

template<class Sink> struct SplitterImpl {
    Sink sink;
    void split(int count, int full, int last) {
        for (int i = 0; i < count; ++i)
            sink.take(i == count - 1 ? last : full);
    }
};
using Splitter = SplitterImpl<Meter>;

int main() {
    Splitter ordinary;
    SplitterImpl<Trace> probe;
    ordinary.split(3, 4, 2);
    probe.split(3, 4, 2);
    assert(ordinary.sink.total == 10);
    assert((probe.sink.sizes == std::array<int, 3>{4, 4, 2}));
}
```

两边运行同一段分段逻辑。如果误把短段放在最前，`[2, 4, 4]` 的总量仍是 10，第一条断言抓不住；第二条可以。它验证的是按什么次序请求多少字节，不是套接字能否真的收到数据。

## 文本重定义（Text Redefinition，印刷 pp. 412–413）

Ruby 原例先 `require` 定义 `Account` 的文件，然后在测试文件中再次写 `class Account`，只重新定义 `report_deposit`，让它不发报告。`deposit` 仍由原类实现，照样更新余额并调用这个名字。这里既没复制整个类，也没创建测试子类：**执行到新的定义时，同一个类的方法变了**。之后通常会查找到这个类上该方法的调用都受影响，包括已经创建的账户。把重定义写在某个测试文件里，并不会把效力限制在这一个文件或这一条用例内。

**本站小实验：已有的对象也会变吗？** 同一段票号生成逻辑，只换前缀。把代码存为 `ticket.rb`，单独运行 `ruby ticket.rb`，预期依次输出 `P7 T7`、`R7 R7 T7`。

```ruby
class Ticket
  def prefix; "P"; end
  def label(n); "#{prefix}#{n}"; end
end
class TestTicket < Ticket
  def prefix; "T"; end
end

old = Ticket.new
local = TestTicket.new
puts [old.label(7), local.label(7)].join(" ")

class Ticket
  def prefix; "R"; end
end
puts [old.label(7), Ticket.new.label(7), local.label(7)].join(" ")
```

第一行只有测试子类用 `T`。第二行中，旧票和新票都用 `R`，说明改的是类定义而不是下一次构造；测试子类仍用 `T`，因为查找先命中它自己的方法。如果另一条测试期待 `P7`，不能指望上条测试返回就自动还原。最简单的隔离是像示例一样用独立进程；即使保存旧定义、结束时再恢复，同进程里并发执行的其他测试也可能在恢复前看到新定义。

作者还指向[第 4 章的 C/C++ 预处理接缝](ch04.md)。那里也是替换文本，但在**编译以前**由构建选项和宏的可见范围决定哪份文本进入翻译单元；它不会把一个已运行进程里的类改掉。不要把 Ruby 的加载顺序、C++ 的模板实例化和预处理宏视为同一个启用点。

## 来源与边界

底本：Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印，第 25 章 *Dependency-Breaking Techniques*，印刷 pp. 401–413（PDF 页序 424–436）。邮件转发器、寻呼机与画笔、接收端口与联系人管理器、Ruby 账户均为各节书例。分段断言、票号实验及所有权和进程隔离的推演由本站另写。印刷 p. 414 为空白页；p. 415 起进入附录 *Refactoring*，其中的 *Extract Method* 不是本目录的第 25 种依赖打破技法。

语言规则核对（2026-11-29）：[C++ 标准草案，构造与析构期间的虚调用](https://eel.is/c++draft/class.cdtor#4)；[Java 语言规范 §8.4.8.1，实例方法覆写](https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.4.8.1)；[Ruby 文档，定义与重新打开类](https://docs.ruby-lang.org/en/master/syntax/modules_and_classes_rdoc.html#defining-a-class)。
