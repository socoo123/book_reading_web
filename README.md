# 架构提升读书笔记

当前接入 **9 本书**，正文沿用 16px。在线阅读：<https://socoo123.github.io/book_reading_web/>。

首页书架每本书独占一行，按加入顺序倒序展示。新增书籍时，将卡片放在 `index.html` 的 `.shelf` 最前面，BOOK 编号继续递增，并更新书籍总数。

**第九本《Release It!（第 2 版）》**（Michael T. Nygard，The Pragmatic Bookshelf，英文第二版 P1.0，2018 年 1 月）：[概览与全书目录](books/release-it-2nd/index.html) · [七批计划与交接](books/release-it-2nd/PLAN.md)。第 01 批从[前言：监控绿灯是谁的绿灯？](books/release-it-2nd/preface.html)出发，用[第 1 章](books/release-it-2nd/chapters/ch01.html)核算每月发布停机的代价，从[航司事故](books/release-it-2nd/chapters/ch02.html)分开看数据库切换、资源泄漏、调用方等待和业务积压，再用[第 3 章](books/release-it-2nd/chapters/ch03.html)判断哪些业务应当继续、在哪一层阻断传播。 第 02 批收录[第 4 章：稳定性反模式](books/release-it-2nd/chapters/ch04.html)全部 12 个反模式；[库存与收据现场题](books/release-it-2nd/chapters/ch04.html#field-exercise)区分负载改派、线程等待与跨层业务损失。

第 03 批收录[第 5 章：稳定性模式](books/release-it-2nd/chapters/ch05.html)。十二个模式与第 4 章的现场证据双向对读；[十笔库存查询](books/release-it-2nd/chapters/ch05.html#field-exercise)练习区分实际超时与就地拒绝，[主动减载](books/release-it-2nd/chapters/ch05.html#shed-load)附原书对 TCP 复位的纠错。

第 04 批进入第二部：[黑色星期五的配送排期事故](books/release-it-2nd/chapters/ch06.html)沿线程快照找到排期瓶颈，区分救回网店和修好排期；[基础设施](books/release-it-2nd/chapters/ch07.html)解释为什么管理网能连通不能替业务入口作证；[机器上的进程](books/release-it-2nd/chapters/ch08.html)区分部署、启动和接流，说明日志该告诉值班人员谁会处理异常。

第 05 批读完第二部：[系统互连](books/release-it-2nd/chapters/ch09.html)跟踪一笔请求，区分 DNS 答案、已建连接和实际处理实例；[控制平面](books/release-it-2nd/chapters/ch10.html)沿一次报价规则变更核对发布记录、实例版本和顾客结果；[安全](books/release-it-2nd/chapters/ch11.html)把原书写作时的 OWASP 清单与 2025 正式版分开，说明即便请求来自内网，仍要验证调用者对具体资源的权限。

第 06 批收录第三部「交付系统」：[等待戈多](books/release-it-2nd/chapters/ch12.html)还原四十多人值守却未通过业务验收的一夜；[面向部署设计](books/release-it-2nd/chapters/ch13.html)用电话号码列更名解释为什么要先扩张、分批换程序、最后才收缩；[处理版本](books/release-it-2nd/chapters/ch14.html)分别检查老请求是否仍被接受、老消费者是否仍能解释新响应。

第 07 批收齐全部 17 章：[被自己的顾客挤垮](books/release-it-2nd/chapters/ch15.html)解释为什么会话数既不是顾客数，也不是订单数；[适应变化](books/release-it-2nd/chapters/ch16.html)追踪一次改动从观察到收回反馈要多久；[混沌工程](books/release-it-2nd/chapters/ch17.html)说明一次有边界的实验能为哪些结论作证。书末附本站[全书症状与证据速查](books/release-it-2nd/field-guide.html)，可从现场疑问回到对应章节。

**第八本《有效处理遗留代码》**（Michael C. Feathers，*Working Effectively with Legacy Code*，Prentice Hall PTR，2004 年 9 月首印）：[概览与全书目录](books/working-effectively-with-legacy-code/index.html) · [分批计划与交接](books/working-effectively-with-legacy-code/PLAN.md)。第 01 批收录[序、前言与引言](books/working-effectively-with-legacy-code/preface.html)及第一部全部五章：[修改软件](books/working-effectively-with-legacy-code/chapters/ch01.html)、[在反馈中工作](books/working-effectively-with-legacy-code/chapters/ch02.html)、[感知与分离](books/working-effectively-with-legacy-code/chapters/ch03.html)、[接缝模型](books/working-effectively-with-legacy-code/chapters/ch04.html)、[工具](books/working-effectively-with-legacy-code/chapters/ch05.html)。

第 02 批进入第二部：[没多少时间，但代码非改不可](books/working-effectively-with-legacy-code/chapters/ch06.html)对照四种萌芽与包装技法；[为什么改一点就要等很久？](books/working-effectively-with-legacy-code/chapters/ch07.html)用表单处理器说明哪些改动不必触发重新编译；[怎样增加功能？](books/working-effectively-with-legacy-code/chapters/ch08.html)从统计矩和邮件转发器说明何时先写失败测试，何时用测试护住设计调整。

第 03 批把“测不起来”拆成两级：[没法把这个类放进测试夹具](books/working-effectively-with-legacy-code/chapters/ch09.html)沿构造参数、隐藏依赖和全局状态找到第一个障碍；[没法在测试夹具里运行这个方法](books/working-effectively-with-legacy-code/chapters/ch10.html)从私有入口、封闭的库参数和不可观察的界面输出，判断应该改哪一处。

第 04 批从“测哪里”走到“怎么知道测对了”：[追踪一处改动的影响](books/working-effectively-with-legacy-code/chapters/ch11.html)，不把计数正确误当成索引内容正确；[为多处改动选择拦截点](books/working-effectively-with-legacy-code/chapters/ch12.html)，分清只看账单和还要看库存的条件；[用刻画测试记录旧行为](books/working-effectively-with-legacy-code/chapters/ch13.html)，用能暴露截断的输入检验重构。

第 05 批从依赖走向结构：[库依赖让修改变得困难](books/working-effectively-with-legacy-code/chapters/ch14.html)区分换供应商与测试时换实现；[应用里全是 API 调用](books/working-effectively-with-legacy-code/chapters/ch15.html)从邮件收发中找出转发规则；[看不懂代码，不敢动手](books/working-effectively-with-legacy-code/chapters/ch16.html)用清单批注和可丢弃的试改核对猜测；[看不出应用的结构](books/working-effectively-with-legacy-code/chapters/ch17.html)用系统故事和空白卡片推演新职责该由谁承担。

第 06 批沿四种维护阻力展开：[测试代码碍事了](books/working-effectively-with-legacy-code/chapters/ch18.html)分开考虑源码位置、包和交付物；[非面向对象的项目怎样安全修改？](books/working-effectively-with-legacy-code/chapters/ch19.html)比较链接时与调用时选择替身；[这个类太大了，不能让它继续长大](books/working-effectively-with-legacy-code/chapters/ch20.html)从预订的基础费和附加费划出边界；[到处都在做相同的修改](books/working-effectively-with-legacy-code/chapters/ch21.html)沿两条命令的字节输出找出共用的协议规则。

第 07 批收束第二部：[拆开巨型方法](books/working-effectively-with-legacy-code/chapters/ch22.html)比较把条件留在调用者与随动作提走的两种切法；[怎样知道没有改坏别处？](books/working-effectively-with-legacy-code/chapters/ch23.html)用继承反例区分编译反馈与行为证据；[面对旧系统，团队觉得无从下手](books/working-effectively-with-legacy-code/chapters/ch24.html)解释为什么新系统会追着旧系统的需求跑，以及维护团队能怎样为下一次修改留下可重复的反馈。

第 08 批进入第 25 章，按挡住测试的依赖查前 12 项技法：[参数、长方法与全局引用](books/working-effectively-with-legacy-code/chapters/ch25a.html)从宽参数、绘图方法和链接依赖下手；[绕开构造与覆写调用](books/working-effectively-with-legacy-code/chapters/ch25b.html)对照构造时与首次使用时创建协作者的差别；[接口与静态依赖](books/working-effectively-with-legacy-code/chapters/ch25c.html)区分局部换一个接收者与全局换一个单例。

第 09 批收齐全书：[在哪里换掉依赖？](books/working-effectively-with-legacy-code/chapters/ch25d.html)比较链接、构造与调用时传参；[上移特性、下移依赖与替换调用目标](books/working-effectively-with-legacy-code/chapters/ch25e.html)对照搬走规则与搬走平台实现；[替换何时生效](books/working-effectively-with-legacy-code/chapters/ch25f.html)区分对象、模板和文本重定义。书末含[重构附录：提取方法](books/working-effectively-with-legacy-code/chapters/appendix.html)、[18 个中英术语](books/working-effectively-with-legacy-code/chapters/glossary.html)与[全书问题及 24 项技法速查](books/working-effectively-with-legacy-code/chapters/lookup.html)。

**第七本《软件设计的哲学（第 2 版）》**（John Ousterhout，Yaknyam Press 英文第二版，2021）：[书籍概览](books/a-philosophy-of-software-design-2nd/index.html)与[分批计划与交接](books/a-philosophy-of-software-design-2nd/PLAN.md)。已收录前言、全部 22 章及书末两份索引。

- 用一次预约规则变更诊断复杂性：[前言：怎样练习设计判断](books/a-philosophy-of-software-design-2nd/preface.html)、[引言：软件设计的核心是复杂性](books/a-philosophy-of-software-design-2nd/chapters/ch01.html)、[复杂性的本质](books/a-philosophy-of-software-design-2nd/chapters/ch02.html)、[仅有可运行的代码还不够](books/a-philosophy-of-software-design-2nd/chapters/ch03.html)。
- 用文件 I/O、HTTP 请求和文本编辑器比较接口：[模块应该有深度](books/a-philosophy-of-software-design-2nd/chapters/ch04.html)、[信息隐藏与信息泄漏](books/a-philosophy-of-software-design-2nd/chapters/ch05.html)、[通用模块更有深度](books/a-philosophy-of-software-design-2nd/chapters/ch06.html)。
- 沿一次调用判断职责：[不同的层次，不同的抽象](books/a-philosophy-of-software-design-2nd/chapters/ch07.html)区分转发与分派；[把复杂性往下放](books/a-philosophy-of-software-design-2nd/chapters/ch08.html)追问谁更有条件决定重试间隔；[放在一起还是分开？](books/a-philosophy-of-software-design-2nd/chapters/ch09.html)用光标、选区与错误日志比较两种相反的选择。
- 用同一项需求检验接口：[通过定义消除错误](books/a-philosophy-of-software-design-2nd/chapters/ch10.html)区分“早已清空”和“清理失败”；[设计两次](books/a-philosophy-of-software-design-2nd/chapters/ch11.html)让按行、按字符和按区间的接口都走一遍跨行删除。
- 把代码交给下一位读者：[为什么要写注释？四种借口](books/a-philosophy-of-software-design-2nd/chapters/ch12.html)问清读者还缺什么信息；[注释应该说明从代码中看不出的事](books/a-philosophy-of-software-design-2nd/chapters/ch13.html)区分调用者需要的契约和维护者需要的理由；[选择名称](books/a-philosophy-of-software-design-2nd/chapters/ch14.html)追踪一次写错盘块的事故；[先写注释](books/a-philosophy-of-software-design-2nd/chapters/ch15.html)在写实现前用契约检验设计。
- 改完以后，交给没看过这次提交的人：[修改已有代码](books/a-philosophy-of-software-design-2nd/chapters/ch16.html)追问下一位维护者去哪里找设计理由；[一致性](books/a-philosophy-of-software-design-2nd/chapters/ch17.html)区分能复用的约定与不能抹掉的差别；[代码应当显而易见](books/a-philosophy-of-software-design-2nd/chapters/ch18.html)用 `main` 返回后程序是否退出检验读者的第一判断。
- 检验设计选择：从[软件开发趋势](books/a-philosophy-of-software-design-2nd/chapters/ch19.html)辨别测试何时能帮人改结构，沿[面向性能做设计](books/a-philosophy-of-software-design-2nd/chapters/ch20.html)的 RAMCloud 追加路径核对耗时，再用[决定什么重要](books/a-philosophy-of-software-design-2nd/chapters/ch21.html)与[结语](books/a-philosophy-of-software-design-2nd/chapters/ch22.html)把判断用回一次真实改动。
- 评审速查：[16 条设计原则](books/a-philosophy-of-software-design-2nd/chapters/principles.html)按“打算怎么改”查；[14 项设计警讯](books/a-philosophy-of-software-design-2nd/chapters/red-flags.html)按“哪里不对劲”查。

**第六本《代码大全（第 2 版）》**（Steve McConnell，Microsoft Press 英文第二版，2004）：[书籍概览与七篇目录](books/code-complete-2nd/index.html)、[前言导读](books/code-complete-2nd/preface.html)及全部 35 章已收录。

- 打好基础：[认识软件构建](books/code-complete-2nd/chapters/ch01.html)、[用隐喻理解软件开发](books/code-complete-2nd/chapters/ch02.html)、[动手之前，准备到什么程度](books/code-complete-2nd/chapters/ch03.html)、[关键构建决策](books/code-complete-2nd/chapters/ch04.html)。
- 创建高质量代码：[构建中的设计](books/code-complete-2nd/chapters/ch05.html)、[设计能工作的类](books/code-complete-2nd/chapters/ch06.html)、[高质量子程序](books/code-complete-2nd/chapters/ch07.html)、[防御式编程](books/code-complete-2nd/chapters/ch08.html)、[伪代码编程过程](books/code-complete-2nd/chapters/ch09.html)。
- 变量：[使用变量的一般问题](books/code-complete-2nd/chapters/ch10.html)、[变量名的力量](books/code-complete-2nd/chapters/ch11.html)、[基本数据类型](books/code-complete-2nd/chapters/ch12.html)、[不常用的数据类型](books/code-complete-2nd/chapters/ch13.html)。
- 语句：[组织顺序执行的代码](books/code-complete-2nd/chapters/ch14.html)、[使用条件语句](books/code-complete-2nd/chapters/ch15.html)、[控制循环](books/code-complete-2nd/chapters/ch16.html)、[不常用的控制结构](books/code-complete-2nd/chapters/ch17.html)、[表驱动方法](books/code-complete-2nd/chapters/ch18.html)、[一般控制问题](books/code-complete-2nd/chapters/ch19.html)。
- 改善代码：[软件质量全景](books/code-complete-2nd/chapters/ch20.html)、[协同构建](books/code-complete-2nd/chapters/ch21.html)、[开发者测试](books/code-complete-2nd/chapters/ch22.html)、[调试](books/code-complete-2nd/chapters/ch23.html)、[重构](books/code-complete-2nd/chapters/ch24.html)、[代码调优策略](books/code-complete-2nd/chapters/ch25.html)、[代码调优技术](books/code-complete-2nd/chapters/ch26.html)。
- 系统层面：[程序规模如何影响构建](books/code-complete-2nd/chapters/ch27.html)、[管理构建](books/code-complete-2nd/chapters/ch28.html)、[集成](books/code-complete-2nd/chapters/ch29.html)、[编程工具](books/code-complete-2nd/chapters/ch30.html)。
- 软件工艺：[布局与风格](books/code-complete-2nd/chapters/ch31.html)、[自说明代码](books/code-complete-2nd/chapters/ch32.html)、[个人品格](books/code-complete-2nd/chapters/ch33.html)、[软件工艺的主题](books/code-complete-2nd/chapters/ch34.html)、[从哪里获取更多信息](books/code-complete-2nd/chapters/ch35.html)。

全书可[按问题选读](books/code-complete-2nd/index.html#reading-routes)、查[术语对照](books/code-complete-2nd/index.html#terms)或[纠错索引](books/code-complete-2nd/index.html#errata)。底本、页界、各批核查与交付记录见[本书计划](books/code-complete-2nd/PLAN.md)；第 11 批为最后一批。

**第五本《The Staff Engineer’s Path》**（Tanya Reilly，O’Reilly 英文第一版，2022）：[引言导读](books/the-staff-engineers-path/introduction.html)与[三部九章](books/the-staff-engineers-path/index.html#chapters)已收录。可[按手头的问题选读](books/the-staff-engineers-path/index.html#reading-routes)，或查阅[术语对照](books/the-staff-engineers-path/index.html#terms)。

- 全局思考：[说清自己的职责](books/the-staff-engineers-path/chapters/ch01.html)、[读懂组织的三张地图](books/the-staff-engineers-path/chapters/ch02.html)、[形成技术方向](books/the-staff-engineers-path/chapters/ch03.html)。
- 项目执行：[分配有限时间](books/the-staff-engineers-path/chapters/ch04.html)、[带跨团队项目](books/the-staff-engineers-path/chapters/ch05.html)、[诊断停滞](books/the-staff-engineers-path/chapters/ch06.html)。
- 帮助他人成长：[看见榜样效应](books/the-staff-engineers-path/chapters/ch07.html)、[扩大正向影响](books/the-staff-engineers-path/chapters/ch08.html)、[选择下一步](books/the-staff-engineers-path/chapters/ch09.html)。底本、页序与核查记录见[本书计划](books/the-staff-engineers-path/PLAN.md)。

**第四本《Designing Data-Intensive Applications》英文第二版（2026），第5轮全书整合已完成、待验收。** [概览与目录](books/designing-data-intensive-applications-2nd/index.html)开放全部14章；[全书导航](books/designing-data-intensive-applications-2nd/guide.html)提供五条路线、术语、保证范围、案例、来源及纠错。正文保留250节、64幅章节图及原有深度，另有1幅概览图；前四轮待验收状态保留。完整安排见 [`PLAN.md`](PLAN.md)，最终交接见 [`CONTINUE.md`](CONTINUE.md)。

**第5轮已停止，无后台写作任务。** 主Agent GPT-6 Astra（`openai/gpt-6-astra`）独立完成，档位未由环境暴露；未调用子Agent、未续用前四轮会话。当前等待用户验收。原书固定路径：`/Users/zy/ai_learn/ddia_2nd/Designing_Data_Intensive_Applications_2nd_Edition.pdf`（673页，正文PDF页序＝印刷页码＋24）。

- **Just Enough Software Architecture**：第 1—5 步已验收；**第 6 步全书整合已完成，待验收**。当前收录 16／16 章，附术语、案例、来源及纠错导航；全书 PDF 固定路径见下。
- **Software Engineering at Google**：第二章至第二十五章及后记已验收；第一章补写已完成审稿验证、待验收。依据 Abseil 官方公开英文 HTML 版，已读取第 1—25 章及后记正文与脚注；与用户 PDF 的一致性尚待核对。

本站持续收录多本书，以内容充分、连贯的文章讲清核心观点、推理和案例，篇幅服从理解需要。优先自然叙述，减少反问、反驳及反复限定；用少量色块突出重点、小图解释观点或流程，来源收在文末。写作标准见 [`PLAN.md`](PLAN.md)。

第三本 **Software Architecture: The Hard Parts** 已接入书架与[概览](books/software-architecture-the-hard-parts/index.html)，**第5轮全书整合已完成，待验收**。全书15章、188节、46幅原创图、29张表、13个代码块（含说明性片段）；[全书导航](books/software-architecture-the-hard-parts/guide.html)含五条专题路径、34组术语、13项案例ADR、15章来源和12组纠错入口。正文按第 **1—4、5—8、9—12、13—15 章**分四轮制作，每名全新 **GPT-6 Astra · high**（`openai/gpt-6-astra#high`）子 Agent只负责一章，交付后均已返回、停止编辑；第5轮由主Agent独立接管整合。该书计划见[历史计划](books/software-architecture-the-hard-parts/PLAN-history.md)，轮次交接见[历史交接](books/software-architecture-the-hard-parts/CONTINUE-history.md)，前两本书的历史交接见 [`CONTINUE-history.md`](CONTINUE-history.md)。

**Hard Parts第5轮已结束。** 主Agent完成术语、案例与来源整合、最小验证及交接；该轮未调用子Agent，未续用旧内容会话。各轮待验收状态保留；当前制作计划已切换至DDIA第二版。

新书原文：`/Users/zy/Downloads/Software.Architecture.The.Hard.Parts.pdf`（462 页，已确认可读）；全文、15 章分章及前言／附录文本已提取至本书 `originals/`。版本、术语及页面约定见[本书说明](books/software-architecture-the-hard-parts/README.md)。

JESA 原文固定路径：`~/Downloads/Just Enough Software Architecture A Risk-Driven Approach.pdf`（378 页，已确认可读）。后续直接读取，无须重复上传；解析文本保存在该书 `originals/`，不进入部署产物。

## 本地预览

在本项目目录运行：

```sh
python3 -m http.server 8000
```

浏览器打开 <http://localhost:8000>。按 `Ctrl+C` 停止服务。

纯 HTML、CSS、JavaScript，无第三方依赖、安装步骤或构建步骤。静态托管时保留相对路径与目录结构即可；核心页面和导航无需 JavaScript。

## 文件结构

```text
index.html                                  # 书架首页
CONTINUE.md                                 # 当前进度与新会话提示词
.github/workflows/pages.yml                  # GitHub Pages 静态文件部署
assets/
  styles.css                                # 共享排版、组件及浅深色样式
  theme.js                                  # 主题切换按钮（跟随系统／浅色／深色）与本地保存
  reader.js                                 # 阅读页顶部进度条与侧栏目录高亮当前小节
  favicon.svg                               # 站点图标
books/just-enough-software-architecture/
  README.md                                 # 版本、原文位置、页序与核查记录
  index.html                                # 书籍概览与16章目录
  guide.html                                # 术语、跨章案例、来源与纠错导航
  notes/guide.md                            # 导航的 Markdown 内容源
  notes/ch01.md … ch16.md                    # 已收录十六章 Markdown 内容源
  chapters/ch01.html … ch16.html             # 对应静态阅读页
  diagrams/sources/                         # 可编辑图源
  diagrams/exports/                         # 网页SVG副本
  originals/                               # 官方试读PDF、全书及分章解析文本，仅本地留存
books/software-engineering-at-google/
  index.html                                # 书籍概览与已核对目录
  notes/ch01.md                             # 第一章 Markdown 内容源
  chapters/ch01.html                        # 第一章补写阅读页
  notes/ch02.md                             # 第二章图文样稿内容源
  chapters/ch02.html                        # 第二章图文样稿阅读页
  notes/ch03.md … ch06.md                    # 已验收四章 Markdown 内容源
  chapters/ch03.html … ch06.html             # 已验收四章阅读页
  notes/ch07.md … ch10.md                    # 已验收四章 Markdown 内容源
  chapters/ch07.html … ch10.html             # 已验收四章阅读页
  notes/ch11.md … ch14.md                    # 已验收四章 Markdown 内容源
  chapters/ch11.html … ch14.html             # 已验收四章阅读页
  notes/ch15.md … ch18.md                    # 已验收四章 Markdown 内容源
  chapters/ch15.html … ch18.html             # 已验收四章阅读页
  notes/ch19.md … ch22.md                    # 已验收四章 Markdown 内容源
  chapters/ch19.html … ch22.html             # 已验收四章阅读页
  notes/ch23.md … ch25.md                    # 已验收三个主体章节内容源
  chapters/ch23.html … ch25.html             # 已验收三个主体章节阅读页
  notes/afterword.md                         # 后记内容源
  chapters/afterword.html                    # 后记阅读页，不计为第26章
  chapters/reading-template.html            # 阅读布局示例，不是正式章节
  diagrams/
    README.md                               # 图源与导出约定
    sources/README.md                        # 可编辑图源目录说明
    exports/README.md                        # 网页导出资源目录说明
```

第三本书文件组织：

```text
books/software-architecture-the-hard-parts/
  README.md                  # 版本、术语、案例状态与核查交接
  index.html                 # 概览与15章完整目录
  guide.html                 # 全书路线、术语、ADR、来源、纠错与附录导航
  notes/guide.md             # 导航内容源
  notes/ch01.md … ch15.md    # 已收录十五章内容源
  chapters/ch01.html … ch15.html
  diagrams/sources/          # 可编辑解释图
  diagrams/exports/          # 网页使用的SVG副本
  originals/                 # 全文、前言、15章与附录提取文本，仅本地
```

## 阅读与验收

第四本书沿用同一目录组织：`books/designing-data-intensive-applications-2nd/`下的`notes/ch01.md`—`ch14.md`为内容源，`chapters/ch01.html`—`ch14.html`为阅读页，`notes/guide.md`／`guide.html`为全书导航；`notes/chNN-report.md`与`notes/integration-report.md`为逐章及整合核查记录。`diagrams/sources/`与`diagrams/exports/`保留图源和网页SVG；`originals/`仅本地。

- **DDIA第二版第5轮入口：[全书导航](books/designing-data-intensive-applications-2nd/guide.html)。** 12节guide含五条路线、43组术语、11行保证范围、15项案例、14章来源及16组纠错；40个跨章小节入口新增或细化。17页1,504项引用、262节与15份来源／引言MD—HTML全文、65组图源及81文件发布筛选通过；Chrome16组和14章正反导航通过，正文16px。整合前250节及历史来源保留，当前正文189,130汉字；332份基线290份不变，42份预期编辑。模型、深度复核、证据和遗留见[整合报告](books/designing-data-intensive-applications-2nd/notes/integration-report.md)。已停止待验收，未部署。

- DDIA第二版第4轮入口：[概览](books/designing-data-intensive-applications-2nd/index.html) → [第13章：流系统的哲学](books/designing-data-intensive-applications-2nd/chapters/ch13.html) → [第14章：做正确的事](books/designing-data-intensive-applications-2nd/chapters/ch14.html)。两章38节、23,218汉字、9图；主审复核端到端去重／支付恢复／读隔离，以及预测反馈、隐私与用途限制，补上FTC2026最终和解状态。16页1,137项引用、MD／HTML全文、9组图源及80文件发布筛选通过；Chrome28组与正反翻页通过。SQL／支付教学模型及概率算例通过；263份基线仅第12章三份衔接文件变更，旧稿未动。累计正文189,123汉字；第4轮完成待验收并停止，guide留第5轮。德国定价论文仅取得摘要、ACM准则按原书转述；未做真实产品集成、集群故障注入、性能测试或社会因果识别。详情见[本书说明](books/designing-data-intensive-applications-2nd/README.md)。
- DDIA第3轮历史：[第9章：分布式系统的困难](books/designing-data-intensive-applications-2nd/chapters/ch09.html) → 一致性与共识 → 批处理 → 流处理。四章84节、62,006汉字、23图；主审、14页960项引用、Chrome60组、关键教学模型及Unix／SQLite验证完成，原待验收状态保留。
- DDIA第2轮历史：[第5章：编码与演化](books/designing-data-intensive-applications-2nd/chapters/ch05.html) → 复制 → 分片 → 事务，73节、59,064汉字、19图。主审、静态／浏览器验证与关键教学例子检查已完成，原待验收状态保留。
- DDIA第1轮历史：第1—4章55节、44,863汉字、13图；主审、静态／浏览器检查与关键示例验证已完成，原待验收状态保留，详细记录见本书说明。

- Hard Parts整合入口：[Hard Parts 全书导航](books/software-architecture-the-hard-parts/guide.html) → [案例ADR](books/software-architecture-the-hard-parts/guide.html#decisions)／[纠错入口](books/software-architecture-the-hard-parts/guide.html#corrections)。第5轮仅做全书整合，保留15章188节46图；补齐第2、4、10、14章前后文链接，统一书架与概览入口。18页链接／锚点、15章正文／来源／图表／代码双端同步、目录翻页、46组SVG与63个本书发布文件筛选通过；Chrome代表页面、主题与交互、独立SVG共14项通过，正文16px。附录A跨书引用、附录B漏列第14章ADR已对照原页说明；最终Saga ADR、生产契约、完整日实现及实测结果等原书缺口保留。详细结果见[本书说明](books/software-architecture-the-hard-parts/README.md)，交接见[历史交接](books/software-architecture-the-hard-parts/CONTINUE-history.md)。
- 前一本书整合入口：[书籍概览](books/just-enough-software-architecture/index.html) → [全书导航](books/just-enough-software-architecture/guide.html)，包含 30 组术语、5 条跨章案例路径、16 章来源及纠错索引。版本、原文路径与核查记录在[本书说明](books/just-enough-software-architecture/README.md)。第 6 步已完成、待验收。
- 全书保留 16 章、178 节、36 图及既有深度，统一术语与案例口径，补齐前后章引用与导航入口。19 页静态链接、正文双端同步、目录翻页及全部图源／导出检查通过；Chrome 导航／概览 8 项、代表章节及独立 SVG 10 项通过，桌面／手机及浅深色阅读正常。具身风格释义与图书馆属性命名已按原文补核。未初始化 Git、推送或部署。
- 上一本书：[第一章补写](books/software-engineering-at-google/chapters/ch01.html)，保留原验收状态。
- 第 3—25 章及后记已验收。上批入口：[第 23 章：持续集成](books/software-engineering-at-google/chapters/ch23.html)、[第 24 章：持续交付](books/software-engineering-at-google/chapters/ch24.html)、[第 25 章：计算即服务](books/software-engineering-at-google/chapters/ch25.html)、[后记](books/software-engineering-at-google/chapters/afterword.html)。
- 上一本书的[第二章](books/software-engineering-at-google/chapters/ch02.html)继续作为深度、案例和图文风格参考；各书后续批次、全书整合及部署按计划另行授权。
- 页面视觉（2026-11-06 改版）：沿用暖色纸张底与宋体标题；书架为带作者、简介和进度的书籍卡片，每本书使用独立配色的笔记封面；导航栏吸顶，阅读页底边显示阅读进度；概览页封面随目录吸附，并提供“开始阅读”入口；翻页为上一章／下一章卡片；重点框、旁注、表格、代码、图示与文末来源区统一圆角与层次。图示 SVG 内置的底色与 `--surface` 一致，调整配色时两者需同步。
- 外观首次跟随系统；可通过页眉的三个图标按钮选择跟随系统、浅色或深色。选择保存于浏览器 `localStorage`，跨页面及刷新保留；存储不可用时仅当前页生效。JavaScript 不可用时仍由 CSS 跟随系统主题。
- 桌面专注阅读与侧目录、手机响应式与顶部目录，以及长文、补充说明、纠错、引用、代码、表格和图示占位样式。
- 键盘 Tab 焦点、“跳到主要内容”、表格和代码区域的局部滚动。
- 已制作的相邻章节互相连接；尚未制作的章节显示文字状态。

书架使用设计封面，不作为原书版本核对依据。`reading-template.html` 保留为排版示例，不计入实际章节。来源与版本缺口见 [本书说明](books/software-engineering-at-google/README.md)。

## 部署到 GitHub Pages

仓库：<https://github.com/socoo123/book_reading_web>。

站点：<https://socoo123.github.io/book_reading_web/>。

仓库 Pages 使用 **GitHub Actions**，推送 `main` 会自动运行 `.github/workflows/pages.yml` 中的 `Deploy GitHub Pages`。可在 [Actions](https://github.com/socoo123/book_reading_web/actions) 查看部署结果或手动触发。

后续更新：

```sh
git add .
git commit -m "Update reading notes"
git push
```

`.gitignore` 排除原书 `originals/`、PDF、本地编辑器配置及生成目录。笔记与可编辑图源纳入 Git 版本管理，网站仅发布下述静态资源。上文各轮验收记录中的“未部署”描述为当轮历史状态。

默认地址规则：

- 普通项目仓库：`https://<用户名>.github.io/<仓库名>/`。
- 名为 `<用户名>.github.io` 的用户站点仓库：`https://<用户名>.github.io/`。
- 组织仓库对应使用组织名；自定义域名以 Pages 设置为准。

页面及资源使用相对路径，部署时保留原有目录结构，因此支持项目子路径，无需设置域名或修改链接前缀。

工作流无需 npm 或构建工具：将根 `index.html` 与 `assets/`、`books/` 下的 HTML、CSS、JavaScript、图片及网页字体复制到临时 `_site/`，仅上传该目录。采用文件类型白名单，并跳过 `notes/`、`sources/`、`originals/` 目录；Markdown 说明、内容源、可编辑图源及 PDF 原书均不进入部署产物。后续内容源与原书资料沿用这些目录，网页使用的图示放在 `diagrams/exports/`；新增网页资源类型时再更新工作流白名单。
