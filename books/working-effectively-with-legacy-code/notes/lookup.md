# 全书速查｜按问题找章节，按英文名找技法

如果手上已经有一个改动，先用一句话说清**挡住下一步的现象**。例如“测试启动时打开了窗口”，还不是“我要做依赖注入”：窗口若在构造时打开，与点保存后才打开，切口就不同。下面先按症状定位前文章节，再列出第 25 章全部 24 项技法，链接直接到做法。也可以用浏览器页内查找搜英文技法名；不需要脚本或站外搜索。

## 改动究竟需要什么保护？（导读及第 1–8 章）

- 刚写的程序为什么也可能是遗留代码？从[序、前言与引言](../preface.html)了解本书的工作定义；到[第 1 章](ch01.md)把本次有意改变的行为与要保持的行为分开，再用[第 2 章的五步变更算法](../chapters/ch02.html#section-5)定第一步。
- 账单不会真的发信了，测试却也看不出会给谁发信：[第 3 章](ch03.md)分清感知与分离，[第 4 章](ch04.md)找到选择生产或测试实现的启用点，[第 5 章](ch05.md)再选夹具与替身。
- 今天就得交新功能，旧入口仍要工作：[第 6 章](ch06.md)判断新行为能否萌芽或包装；若每次检查都要等大半天，[第 7 章](ch07.md)追构建依赖；能构造出测试后，再按[第 8 章](ch08.md)引入新行为，并在测试保护下整理。

## 是启动不了，还是断言看不出差别？（第 9–15 章）

- `new` 都过不去，看[第 9 章](ch09.md)：先定位第一个会连接服务、加载界面或索取难造参数的动作。能建对象却调不到方法、传不进实参，或调用之后看不到效果，是[第 10 章](ch10.md)的三个不同病例。
- 知道改哪行，不知道断言写哪儿：[第 11 章](ch11.md)从一处改动沿影响向外追；要保护多处一起改的逻辑，用[第 12 章](ch12.md)找共同的观察点；找到出口后，用[第 13 章](ch13.md)挑能让错改暴露的输入，而非只确认“不抛异常”。
- 测试绕不开某个库，先用[第 14 章](ch14.md)圈出这次真要替换的操作；如果应用的规则已经淹没在 API 调用中，[第 15 章](ch15.md)用邮件转发说明如何让业务决定和工具调用分开。

## 看不懂、拆不动，还是团队已经不敢碰？（第 16–24 章）

- 看不懂**一段代码**：[第 16 章](ch16.md)在清单上标记、在可丢弃的副本上试改；看不见**整套结构**：[第 17 章](ch17.md)让人分别讲系统故事，再核对职责关系。
- 测试文件混进交付物：[第 18 章](ch18.md)分开处理测试的命名、位置与打包。系统主要由 C 函数组成：[第 19 章](ch19.md)比较换链接定义与换函数指针，不必先造一棵继承树。
- 一个类总接到不相干的需求：[第 20 章](ch20.md)找变化理由与方法使用的字段。一次格式修改要动好几处：[第 21 章](ch21.md)沿写入与长度计算找重复。一个方法跨越许多分支、眼下又没测试：[第 22 章](ch22.md)找小切口；若已有保护，直接看[附录：提取方法](appendix.md)。
- 编译成功，仍担心行为悄悄变了：[第 23 章](ch23.md)用小步编辑、编译反馈与结对缩小盲区。替换系统遥遥无期，旧系统还得做需求：[第 24 章](ch24.md)讨论如何通过一起解决一个真实难点恢复信心。

## 第 25 章技法索引：哪一处选择权不在测试手上？

以下编号按印刷顺序，页码是**技法起页**。同一种症状往往有不止一种解法：优先选能保护这次修改、又最少改变其他调用者的切口，而不是从 01 依次尝试到 24。

### 参数、长方法与全局引用

| 技法（起页） | 从哪种阻力进入 |
| --- | --- |
| [01 · Adapt Parameter](../chapters/ch25a.html#adapt-parameter)（326） | 难造的库参数很宽，客户只用其中一小部分；让窄接口表达这点需要。 |
| [02 · Break Out Method Object](../chapters/ch25a.html#break-out-method-object)（330） | 长方法跨段使用许多局部量；让一次执行拥有自己的对象，再从里面拆小方法。 |
| [03 · Definition Completion](../chapters/ch25a.html#definition-completion)（337） | 头文件已有声明，测试链接却缺定义；为测试目标提供所需定义。 |
| [04 · Encapsulate Global References](../chapters/ch25a.html#encapsulate-global-references)（339） | 操作散落在几份全局数据周围；先把相关访问收进对象，再决定在哪里替换它。 |

### 绕开构造与覆写调用

| 技法（起页） | 从哪种阻力进入 |
| --- | --- |
| [05 · Expose Static Method](../chapters/ch25b.html#expose-static-method)（345） | 目标计算不靠实例状态，创建宿主却很重；给计算一个不必构造宿主的入口。 |
| [06 · Extract and Override Call](../chapters/ch25b.html#extract-and-override-call)（348） | 业务中夹了一次不想执行的调用；先包成能覆写的方法，只截这一步。 |
| [07 · Extract and Override Factory Method](../chapters/ch25b.html#extract-and-override-factory-method)（350） | 需要在创建协作者时换实现；先确认那个时刻允许分派给测试版本。 |
| [08 · Extract and Override Getter](../chapters/ch25b.html#extract-and-override-getter)（352） | 把协作者的取得收进一个可换入口；若改为首次使用才创建，还须核对创建的时机。 |

### 接口与静态依赖

| 技法（起页） | 从哪种阻力进入 |
| --- | --- |
| [09 · Extract Implementer](../chapters/ch25c.html#extract-implementer)（356） | 要让旧类型名留给契约；把具体行为搬到新的实现类。 |
| [10 · Extract Interface](../chapters/ch25c.html#extract-interface)（362） | 要让旧类与旧名不动；提取客户实际需要的操作，让客户接受接口。 |
| [11 · Introduce Instance Delegator](../chapters/ch25c.html#introduce-instance-delegator)（369） | 静态调用没法靠换接收者拦住；在当前链路里引入可替换的实例委托。 |
| [12 · Introduce Static Setter](../chapters/ch25c.html#introduce-static-setter)（372） | 调用者都从同一处取实例；替换共享入口前，先确定还会影响谁以及如何恢复。 |

### 链接与参数：何时把依赖交进来？

| 技法（起页） | 从哪种阻力进入 |
| --- | --- |
| [13 · Link Substitution](../chapters/ch25d.html#link-substitution)（377） | 调用散落但已有链接接缝；由测试目标选择替代实现，不改每个调用点。 |
| [14 · Parameterize Constructor](../chapters/ch25d.html#parameterize-constructor)（379） | 构造时就选定协作者；让测试在构造前备好它，旧入口仍给生产默认值。 |
| [15 · Parameterize Method](../chapters/ch25d.html#parameterize-method)（383） | 是每次执行方法时才创建；让调用者为这一次执行提供对象。 |
| [16 · Primitivize Parameter](../chapters/ch25d.html#primitivize-parameter)（385） | 整个领域对象暂时进不了测试；只用简单值实现新计算，明确转换层还没测。 |

### 类层次、函数指针与全局读取

| 技法（起页） | 从哪种阻力进入 |
| --- | --- |
| [17 · Pull Up Feature](../chapters/ch25e.html#pull-up-feature)（388） | 想测的一簇行为能脱离原类；往上搬这一簇，让难处留在原类。 |
| [18 · Push Down Dependency](../chapters/ch25e.html#push-down-dependency)（392） | 只有少数实现依赖平台；往下搬这些实现，让测试复用原类中的规则。 |
| [19 · Replace Function with Function Pointer](../chapters/ch25e.html#replace-function-with-function-pointer)（396） | C 调用固定到外部函数；用类型相符的指针选择实现，留意初始化与共享范围。 |
| [20 · Replace Global Reference with Getter](../chapters/ch25e.html#replace-global-reference-with-getter)（399） | 只想让一个客户不再取真单例；让这个客户经可覆写的 getter 读取，不改全局入口。 |

### 覆写、实例变量与重定义

| 技法（起页） | 从哪种阻力进入 |
| --- | --- |
| [21 · Subclass and Override Method](../chapters/ch25f.html#subclass-and-override-method)（401） | 难处已集中在一个方法里；用测试子类替换那段行为，不要连待测规则也覆写掉。 |
| [22 · Supersede Instance Variable](../chapters/ch25f.html#supersede-instance-variable)（404） | 对象能完成构造，但随后必须换掉内部协作者；事后替换不能撤销构造副作用。 |
| [23 · Template Redefinition](../chapters/ch25f.html#template-redefinition)（408） | C++ 协作者的具体类型被写死；让测试用替代类型实例化同一个模板。 |
| [24 · Text Redefinition](../chapters/ch25f.html#text-redefinition)（412） | 可以让同名方法改用另一份定义；先确认替换会不会泄漏到同进程的其他测试。 |

## 书末材料与查找示例

**一个具体走法：** 销售登记会按条码查询全局库存，但测试只想核对当前这笔销售。先从[第 9 章的全局依赖](../chapters/ch09.html#section-5)理解为什么改共享入口会影响别的客户，再比较[技法 12：换共享实例](../chapters/ch25c.html#introduce-static-setter)与[技法 20：只换这个客户读到的实例](../chapters/ch25e.html#replace-global-reference-with-getter)。若后一条足够，就不必让其他销售登记也跟着换库存。

能调用原入口，却不知道怎么算安全提取，读[重构附录](appendix.md)；想区分 effect sketch 和 feature sketch，或找作者对 unit test 的口径，读[中英术语表](glossary.md)。原书 Index 在印刷 pp. 423–434，适合拿着纸书按英文词头查人物、类名和页码；这里按本站阅读任务编排，不是原索引的翻译或转载。

## 来源与边界

依据 Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印的目录、各章、第 25 章技法题头及书末材料。技法英文名、顺序和起页对应原版；问题分组、比较与阅读路线是本站整理。回到[全书目录](../index.html#chapters)可按原书顺序阅读。
