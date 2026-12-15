# 一、DDD 是什么

DDD（Domain-Driven Design），即**领域驱动设计**，是一种以业务领域为中心，通过建立领域模型来指导软件设计和代码实现的软件设计方法。

我们可以从三个层面理解 DDD。


| 层面     | DDD 的含义                                 |
| -------- | ------------------------------------------ |
| 思想层面 | 以业务知识和业务规则驱动软件设计           |
| 架构层面 | 根据业务划分系统边界，管理复杂度和依赖关系 |
| 编程层面 | 将业务数据和业务行为封装在合适的领域对象中 |

码如云作者提出了一个非常接地气的观点，DDD 可以理解为面向对象编程的进阶。

这个观点非常适合程序员入门，但完整的 DDD 还包括业务知识的提炼、团队协作、模型边界和模型演进。[码如云文档中心](https://docs.mryqr.com/ddd-introduction/?utm_source=chatgpt.com)

## 1.1 从代码理解 DDD

假设有这样一个业务需求。

> 成员修改手机号后，必须同时将手机号标记为已识别。

### 第一种实现方式：事务脚本

```java
public void changeMobile(String id, String mobile) {
    jdbcTemplate.update(
        "UPDATE member SET mobile=?, mobile_identified=true WHERE id=?",
        mobile, id
    );
}
```

业务规则直接体现在 SQL 中，业务逻辑与数据库操作混合在一起。

### 第二种实现方式：贫血模型

```java
public void changeMobile(String id, String mobile) {

    Member member = repository.byId(id);

    member.setMobile(mobile);
    member.setMobileIdentified(true);

    repository.save(member);
}
```

虽然有了对象，但 `Member` 只是一个数据容器。

调用者必须知道修改手机号时，还要同步修改另一个字段。将来增加管理员修改手机号的功能时，开发人员可能遗漏这个步骤。

### 第三种实现方式：富领域模型

```java
public class Member {

    private String mobile;
    private boolean mobileIdentified;

    public void changeMobile(String newMobile) {
        this.mobile = newMobile;
        this.mobileIdentified = true;
    }
}
```

外部调用方式变为：

```java
public void changeMobile(String id, String mobile) {

    Member member = repository.byId(id);

    member.changeMobile(mobile);

    repository.save(member);
}
```

此时，`Member` 自己知道如何正确地修改手机号。

以上是根据文章案例简化后的代码。真实产品还需要处理密码、验证码、号码占用等问题。[码如云文档中心](https://docs.mryqr.com/ddd-introduction/?utm_source=chatgpt.com)

这三种方式的核心区别如下。


| 对比维度     | 事务脚本 | 贫血模型     | 富领域模型   |
| ------------ | -------- | ------------ | ------------ |
| 设计中心     | 处理过程 | 数据结构     | 业务模型     |
| 数据存放     | 数据库   | 对象         | 对象         |
| 业务行为     | 脚本     | 外部 Service | 领域对象     |
| 规则维护者   | 调用过程 | 调用者       | 领域对象自身 |
| 封装程度     | 低       | 较低         | 高           |
| 业务表达能力 | 较弱     | 一般         | 强           |

**DDD 最重要的变化之一，就是重新分配了业务逻辑的职责，让最了解业务数据的对象负责维护相关业务规则。**

---

# 二、DDD 的目标是什么？

DDD 的根本目标是：

**控制软件系统的业务复杂度，使软件能够准确表达业务，并能够随着业务的变化持续演进。**

具体可以拆分成以下六个目标。

## 2.1 分离业务复杂度和技术复杂度

一个软件系统通常面临两类复杂度。


| 业务复杂度           | 技术复杂度         |
| -------------------- | ------------------ |
| 订单如何计算折扣     | 如何操作数据库     |
| 成员手机号能否重复   | 如何实现 HTTP 接口 |
| 表单能否重复审批     | 如何发送消息       |
| 库存是否允许扣减     | 如何实现缓存       |
| 分组管理员必须是成员 | 如何管理数据库事务 |

DDD 希望通过领域模型封装业务复杂度，通过基础设施处理技术复杂度，使两者可以相对独立地演进。

## 2.2 提高业务代码的内聚性

将紧密相关的数据和行为放在一起。

例如：

- 订单负责维护订单金额。
- 成员负责修改自己的手机号。
- 分组负责维护成员与管理员的关系。
- 表单提交负责判断自己是否可以被审批。

## 2.3 降低模块之间的耦合

通过限界上下文、聚合边界、资源库接口和领域事件等机制，控制不同业务模块之间的依赖。

## 2.4 保证业务数据的一致性

例如：

- 修改订单项时，订单总价必须随之变化。
- 已经完成审批的提交不能再次审批。
- 分组管理员必须同时也是分组成员。

DDD 将这些必须始终得到维护的约束称为**不变条件（Invariant）**。

## 2.5 消除业务与代码之间的理解偏差

业务人员说的是审批、提交、退款、发货，代码中也应当能找到对应的概念和行为。

```java
submission.approve();
order.cancel();
order.ship();
member.activate();
```

通过统一的业务语言，让需求、设计、代码和测试能够相互对应。

## 2.6 降低长期维护和演进成本

当业务规则变化时，开发人员能够迅速找到负责该规则的领域对象，在相对集中的位置完成修改。

这些目标贯穿码如云整个 DDD 系列，也是领域模型与整洁架构结合的重要原因。[码如云文档中心](https://docs.mryqr.com/ddd-in-plain-words/?utm_source=chatgpt.com)

---

# 三、DDD 的整体知识体系

理解 DDD，首先要建立一张完整的概念地图。

```mermaid
flowchart TD
    DDD["DDD 领域驱动设计"]
    DDD --> S["战略设计"]
    DDD --> T["战术设计"]

    S --> D["领域与子域"]
    S --> U["通用语言"]
    S --> B["限界上下文"]
    S --> C["上下文映射"]

    D --> D1["核心域"]
    D --> D2["支撑域"]
    D --> D3["通用域"]

    B --> M["领域模型"]
    U --> M
    T --> M

    M --> A["聚合"]
    M --> DS["领域服务"]
    M --> F["工厂"]
    M --> E["领域事件"]

    A --> AR["聚合根"]
    A --> EN["内部实体"]
    A --> VO["值对象"]

    AR --> I["维护不变条件"]

    AS["应用服务"] -->|协调| M
    AS -->|调用| R["资源库接口"]
    R -->|存取| A
    INF["基础设施"] -->|实现| R
```

需要注意，这张图表达的是概念之间的组织和协作关系，其中包含从属、调用、实现等多种关系。

DDD 最主要的两个设计层次如下。


| 对比维度 | 战略设计                     | 战术设计                       |
| -------- | ---------------------------- | ------------------------------ |
| 英文     | Strategic Design             | Tactical Design                |
| 观察范围 | 整个业务系统                 | 具体业务模型                   |
| 关注问题 | 系统应该如何划分             | 模块内部应该如何实现           |
| 主要工作 | 业务分析、边界划分、模型协作 | 对象建模、行为封装、规则维护   |
| 主要产物 | 子域、限界上下文、上下文映射 | 聚合、实体、值对象、领域服务等 |

可以简单理解为：

**战略设计决定业务边界，战术设计决定边界内部的对象与职责。领域模型将二者连接起来。**

---

# 四、战略设计 Strategic Design

战略设计是 DDD 的宏观设计部分。

它需要回答几个重要问题。

- 我们正在解决什么业务问题？
- 哪些业务最有价值？
- 系统应该划分为哪些业务模块？
- 每个模块使用什么样的业务模型？
- 不同模块应该如何协作？

## 4.1 领域 Domain

领域是软件所涉及的业务知识、业务活动和业务问题的范围。

例如：


| 软件系统     | 所属领域     |
| ------------ | ------------ |
| 淘宝         | 电子商务     |
| 银行系统     | 金融业务     |
| 医院管理系统 | 医疗管理     |
| 物流系统     | 运输与配送   |
| 码如云       | 一物一码管理 |

领域是整个 DDD 设计的起点。

## 4.2 子域 Subdomain

一个复杂的领域可以进一步划分为多个相对独立的业务问题，这些业务问题就是子域。

以电商系统为例：

```mermaid
flowchart TD
    A["电子商务领域"]
    A --> B["交易相关"]
    A --> C["商品相关"]
    A --> D["履约相关"]
    A --> E["用户相关"]

    B --> B1["订单子域"]
    B --> B2["支付子域"]
    C --> C1["商品子域"]
    C --> C2["定价子域"]
    D --> D1["库存子域"]
    D --> D2["物流子域"]
    E --> E1["会员子域"]
    E --> E2["身份认证子域"]
```

根据业务价值，子域又可以分成三类。

### 核心域 Core Domain

决定产品核心竞争力的业务。

例如：

- 推荐平台的推荐算法。
- 搜索引擎的搜索能力。
- 交易平台的交易撮合。

核心域值得投入最多的业务分析、建模和开发资源。

### 支撑域 Supporting Subdomain

为核心业务提供必要支撑，同时具有一定的企业特殊性。

例如某个电商平台的内部结算、运营管理、定制化会员管理。

### 通用域 Generic Subdomain

多个行业都存在，并且已经有成熟解决方案的业务能力。

例如常规身份认证、邮件发送和文件存储。


| 类型   | 核心特点     | 设计策略           |
| ------ | ------------ | ------------------ |
| 核心域 | 决定竞争力   | 重点投入、精细建模 |
| 支撑域 | 支撑核心业务 | 按需定制           |
| 通用域 | 普遍存在     | 优先复用成熟方案   |

同一个业务能力在不同产品中的分类可能完全不同。[码如云文档中心](https://docs.mryqr.com/ddd-strategic-design/?utm_source=chatgpt.com)

## 4.3 通用语言 Ubiquitous Language

又称统一语言。

它指领域专家、产品经理、开发人员和测试人员在特定业务上下文中共同使用的一套业务语言。

例如：


| 业务语言   | 代码表达                  |
| ---------- | ------------------------- |
| 成员       | `Member`                  |
| 分组       | `Group`                   |
| 表单提交   | `Submission`              |
| 审批提交   | `submission.approve()`    |
| 激活成员   | `member.activate()`       |
| 提交已审批 | `SubmissionApprovedEvent` |

通用语言不仅包含名词，还包含动词、业务规则和约束。

例如“已经审批的提交不能再次审批”，这也是通用语言的重要组成部分。

## 4.4 限界上下文 Bounded Context

这是 DDD 战略设计中最重要的概念之一。

**限界上下文是一套领域模型及其业务语言能够保持明确、一致含义的适用范围。**

例如电商系统中的订单。


| 属性     | 交易上下文中的订单 | 物流上下文中的订单 |
| -------- | ------------------ | ------------------ |
| 订单编号 | 关注               | 关注               |
| 商品价格 | 关注               | 通常不关注         |
| 优惠金额 | 关注               | 通常不关注         |
| 包裹重量 | 通常不关注         | 关注               |
| 包裹体积 | 通常不关注         | 关注               |
| 配送状态 | 部分关注           | 重点关注           |

虽然业务人员都称其为订单，但它们解决的问题不同，因此完全可以建立两个不同的 `Order` 模型。

这就是限界上下文存在的意义。

### 码如云的实际划分

码如云使用单体架构，通过 Java 包划分出三个顶层限界上下文。[码如云文档中心](https://docs.mryqr.com/ddd-strategic-design/?utm_source=chatgpt.com)


| 上下文         | 包名          | 职责                                   |
| -------------- | ------------- | -------------------------------------- |
| 核心上下文     | `core`        | 应用、实例、成员、分组、提交等核心业务 |
| 后台管理上下文 | `management`  | 客户关系、投诉、订单管理等后台运营     |
| 集成上下文     | `integration` | 第三方系统和 API 集成                  |

### 子域、限界上下文、模块、微服务的区别

这是非常容易混淆的一组概念。


| 概念       | 划分依据                     |
| ---------- | ---------------------------- |
| 子域       | 业务问题和业务能力           |
| 限界上下文 | 业务语言与领域模型的适用范围 |
| 模块       | 代码的组织及职责边界         |
| 微服务     | 软件的独立运行与部署边界     |

它们可以相互对应，但没有强制的一一对应关系。

DDD 完全适用于单体应用。

## 4.5 上下文映射 Context Map

这是对码如云战略设计文章的进一步补充。

当系统存在多个限界上下文时，还需要定义这些上下文之间怎样协作、依赖和交换数据。

常见的上下文关系如下。[Mar 2015.docx](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf?utm_source=chatgpt.com#page=1)


| 概念                             | 含义                                     |
| -------------------------------- | ---------------------------------------- |
| 合作关系 Partnership             | 两个团队共同规划和演进                   |
| 共享内核 Shared Kernel           | 两个上下文共享一小部分模型               |
| 客户方与供应方 Customer/Supplier | 上游根据下游需求提供能力                 |
| 遵奉者 Conformist                | 下游直接接受上游的模型                   |
| 防腐层 ACL                       | 通过转换层保护自身领域模型               |
| 开放主机服务 OHS                 | 为多个外部消费者提供统一接口             |
| 发布语言 Published Language      | 定义公共的数据交换语言                   |
| 各行其道 Separate Ways           | 双方独立解决问题，避免不必要的集成       |
| 大泥球 Big Ball of Mud           | 边界混乱、依赖复杂的系统，需要识别和隔离 |

其中，防腐层在实际工程中特别有价值。

例如接入第三方支付平台时，可以通过防腐层将第三方支付状态转换为自己系统中的支付状态，避免第三方模型侵入核心业务。

---

# 五、战术设计 Tactical Design

完成业务边界划分后，就需要考虑每个上下文内部应该如何组织业务代码。

这就是战术设计所解决的问题。

## 5.1 领域模型 Domain Model

**领域模型是对特定业务领域中重要概念、业务关系、业务行为和业务规则的抽象表达。**

一个完整的领域模型通常包含：

- 业务概念。
- 业务数据。
- 业务行为。
- 对象之间的关系。
- 业务规则。
- 业务约束。
- 业务事件。

以订单为例。


| 类别     | 内容                         |
| -------- | ---------------------------- |
| 业务概念 | 订单、订单项、金额           |
| 业务数据 | 订单编号、商品数量、订单状态 |
| 业务行为 | 下单、支付、取消、发货       |
| 业务关系 | 一个订单包含多个订单项       |
| 业务规则 | 已取消订单不能支付           |
| 不变条件 | 订单总金额必须与计算规则相符 |
| 领域事件 | 订单已创建、订单已支付       |

领域模型是整个 DDD 的核心。

## 5.2 领域对象 Domain Object

领域对象是领域模型在程序中的具体表现。

```java
public class Order {

    private OrderStatus status;

    public void pay() {
        if (status != OrderStatus.CREATED) {
            throw new IllegalStateException();
        }

        status = OrderStatus.PAID;
    }
}
```

这里的 `Order` 既有状态，也有维护自身状态的业务行为。

需要区分三个概念：


| 概念     | 含义                             |
| -------- | -------------------------------- |
| 领域     | 现实中的业务知识和问题范围       |
| 领域模型 | 对业务知识进行选择和抽象后的模型 |
| 领域对象 | 模型中具体概念的程序表达         |

---

# 六、聚合与聚合根

这是 DDD 战术设计中最值得深入理解的部分。

## 6.1 聚合 Aggregate

聚合是由一个或多个具有紧密业务关系的领域对象组成的整体，负责维护一定范围内的业务一致性。

例如一个订单聚合：

```mermaid
flowchart TD
    subgraph AG["订单聚合"]
        O["Order 订单聚合根"]
        O --> I1["OrderItem 订单项实体"]
        O --> I2["OrderItem 订单项实体"]
        O --> M["Money 金额值对象"]
        O --> A["Address 地址值对象"]
    end

    O -.->|customerId| C["Customer 客户聚合"]
    I1 -.->|productId| P["Product 商品聚合"]
```

聚合内部可以包含：

- 一个聚合根。
- 零个或多个内部实体。
- 零个或多个值对象。

一个聚合也可以只有一个聚合根。

**聚合最重要的意义是划定业务一致性边界。** [martinfowler.com](https://martinfowler.com/bliki/DDD_Aggregate.html?utm_source=chatgpt.com)

## 6.2 聚合根 Aggregate Root

聚合根是聚合中负责对外提供业务操作、维护整个聚合一致性的实体。

例如：


| 聚合         | 聚合根     | 内部对象                     |
| ------------ | ---------- | ---------------------------- |
| 订单聚合     | Order      | OrderItem、Money             |
| 应用聚合     | App        | Page                         |
| 分组聚合     | Group      | 成员 ID 集合、管理员 ID 集合 |
| 表单提交聚合 | Submission | SubmissionApproval           |

外部调用者应当通过聚合根完成对聚合内部状态的修改。

```java
order.addItem(productId, quantity);
order.removeItem(itemId);
order.cancel();
```

应当避免：

```java
order.getItems().add(item);
order.setTotalPrice(price);
order.setStatus(CANCELLED);
```

后者允许外部绕过聚合内部的业务规则。

## 6.3 不变条件 Invariant

不变条件是一个聚合在完成业务操作之后，必须始终满足的业务约束。

码如云文章中有一个非常典型的例子。

> 分组管理员必须同时也是分组成员。

简化后的实现：

```java
public class Group {

    private Setstring members = new HashSet<>();
    private Setstring managers = new HashSet<>();

    public void addManager(String memberId) {
        members.add(memberId);
        managers.add(memberId);
    }
}
```

这里真正的业务规则可以用集合关系表示。

\[
Managers \subseteq Members
\]

这个规则还意味着，当移除一个成员时，如果该成员同时是管理员，就需要拒绝移除或者同步撤销管理员身份，具体取决于业务要求。

这正是通过不变条件反向发现业务规则的价值。[码如云文档中心](https://docs.mryqr.com/ddd-aggregate-root-and-repository/?utm_source=chatgpt.com)

## 6.4 聚合根的五大设计原则

根据码如云第六篇文章，可以归纳为以下五条。


| 原则             | 含义                           |
| ---------------- | ------------------------------ |
| 内聚性原则       | 密切相关的数据和行为放在一起   |
| 对外黑盒原则     | 外界通过业务方法操作聚合       |
| 不变条件原则     | 聚合负责维护自身合法性         |
| ID 引用原则      | 不同聚合优先通过 ID 建立联系   |
| 基础设施无关原则 | 聚合尽量独立于数据库和技术框架 |

## 6.5 如何判断聚合边界？

这是比理解聚合定义更加重要的问题。

设计时可以问自己：

1. 哪些数据必须在一次业务操作中保持一致？
2. 哪些对象具有独立的生命周期？
3. 哪些对象可以被独立修改？
4. 哪些对象之间允许暂时不一致？
5. 如果拆开保存，会不会出现业务上无法接受的状态？

例如订单和订单项需要共同维护订单金额，通常属于同一个聚合。

订单和客户有独立生命周期，通常是两个聚合，通过 `customerId` 关联。

---

# 七、实体与值对象

## 7.1 实体 Entity

实体是具有业务身份、身份连续性和生命周期的领域对象。

```java
public class Member {

    private String id;
    private String name;
    private String mobile;
}
```

即使成员姓名、手机号都发生了变化，只要业务身份没有改变，他仍然是原来的成员。

实体关注的是**它究竟是哪一个对象**。

## 7.2 值对象 Value Object

值对象通过其所包含的属性值表达业务含义，通常没有独立的业务身份，并且应尽量保持不可变。

例如：

```java
public record Money(
    BigDecimal amount,
    String currency
) {

    public Money add(Money other) {

        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException();
        }

        return new Money(
            amount.add(other.amount),
            currency
        );
    }
}
```

两个具有相同业务金额和币种的 Money 可以相互替换。

值对象关注的是**它表示什么值**。

## 7.3 实体和值对象的区别


| 对比维度 | 实体             | 值对象             |
| -------- | ---------------- | ------------------ |
| 核心特征 | 身份连续性       | 描述性             |
| 业务 ID  | 有               | 通常没有           |
| 相等性   | 按业务身份判断   | 按业务属性判断     |
| 可变性   | 状态可以变化     | 通常不可变         |
| 生命周期 | 独立追踪         | 通常随所属对象存在 |
| 更新方式 | 修改自身状态     | 创建新值进行替换   |
| 例子     | 成员、订单、页面 | 金额、地址、坐标   |

码如云中的 `Address`、`Geopoint` 和 `SubmissionApproval` 都是值对象。`Geopoint` 还可以提供距离计算等业务行为。[码如云文档中心](https://docs.mryqr.com/ddd-entity-and-value-object/?utm_source=chatgpt.com)

## 7.4 聚合根与实体的关系

**所有聚合根都是实体，但并非所有实体都是聚合根。**

例如：

```mermaid
flowchart TD
    A["领域对象"]
    A --> B["实体 Entity"]
    A --> C["值对象 Value Object"]
    B --> D["聚合根实体"]
    B --> E["聚合内部实体"]
    D --> F["App 应用"]
    E --> G["Page 页面"]
    C --> H["Address 地址"]
    C --> I["Money 金额"]
```

在码如云中，`App` 是聚合根，`Page` 是应用内部的实体。

`Page` 虽然拥有 ID，但其身份范围可以限定在所属的 `App` 内部。

---

# 八、工厂 Factory

工厂负责封装复杂领域对象的创建过程。

当对象的创建本身包含业务规则时，工厂就具有重要价值。

例如创建表单提交：

```java
public class SubmissionFactory {

    public Submission create(
        Page page,
        User user,
        Answers answers
    ) {
        if (!page.allowSubmission()) {
            throw new IllegalStateException();
        }

        return new Submission(
            page.getId(),
            user.getId(),
            answers
        );
    }
}
```

工厂可能负责：

- 检查对象是否允许创建。
- 生成初始业务身份。
- 初始化业务状态。
- 组装内部实体和值对象。
- 保证创建出来的聚合满足不变条件。

码如云中的 `SubmissionFactory` 在创建提交时，还会根据页面的相关规则检查是否允许重复提交。[码如云文档中心](https://docs.mryqr.com/ddd-request-process-flow/?utm_source=chatgpt.com)

简单对象使用构造函数或静态工厂方法即可，无须为每个对象建立独立的工厂类。

---

# 九、应用服务与领域服务

这是实际开发中最容易混淆的两个概念。

## 9.1 应用服务 Application Service

应用服务是领域模型对外提供业务用例的入口，负责组织和协调一次完整的业务操作。

典型职责包括：

- 接收业务命令。
- 身份与权限检查的协调。
- 管理事务边界。
- 加载聚合根。
- 调用领域对象。
- 调用领域服务。
- 保存聚合根。
- 协调日志和其他技术操作。

例如：

```java
@Transactional
public void activateMember(String memberId, User user) {

    user.checkIsTenantAdmin();

    Member member = memberRepository.byId(memberId);

    member.activate();

    memberRepository.save(member);
}
```

应用服务知道完成一次成员激活需要哪些步骤。

至于成员处于什么状态才允许激活，则由领域模型负责。

## 9.2 领域服务 Domain Service

领域服务负责处理具有业务含义，但是不适合由某一个领域对象独立完成的业务逻辑。

例如修改手机号时，需要判断手机号是否被其他成员占用。

单个 `Member` 只能知道自己的状态，无法知道所有其他成员的状态。

因此可以引入领域服务。

```java
public class MemberDomainService {

    private final MemberRepository repository;

    public void changeMobile(
        Member member,
        String mobile
    ) {
        if (mobile.equals(member.getMobile())) {
            return;
        }

        if (repository.existsByMobile(mobile)) {
            throw new IllegalStateException(
                "手机号已被占用"
            );
        }

        member.changeMobile(mobile);
    }
}
```

这里处理的是跨成员的业务规则。

码如云的实际代码还在领域服务中进行了密码检查。[码如云文档中心](https://docs.mryqr.com/ddd-application-service-and-domain-service/?utm_source=chatgpt.com)

## 9.3 应用服务与领域服务的区别


| 对比维度         | 应用服务             | 领域服务            |
| ---------------- | -------------------- | ------------------- |
| 所属层次         | 应用层               | 领域层              |
| 是否属于领域模型 | 否                   | 是                  |
| 主要职责         | 编排业务用例         | 执行业务规则        |
| 事务管理         | 通常负责             | 通常不负责          |
| 加载聚合         | 通常负责             | 按业务需要查询      |
| 保存聚合         | 码如云中由其负责     | 码如云中不负责      |
| 是否必须存在     | 通常有对应的用例入口 | 按需引入            |
| 典型类名         | MemberCommandService | MemberDomainService |

可以用三句话记住：

- **应用服务负责安排一次业务操作如何完成。**
- **领域服务负责判断多个对象之间的业务规则。**
- **聚合根负责维护自己内部的业务规则和状态。**

---

# 十、资源库 Repository

资源库也称仓储、仓库。

它负责提供聚合根的存取能力，将领域模型与具体的数据持久化技术隔离开来。

## 10.1 资源库接口

```java
public interface MemberRepository {

    Member byId(String id);

    boolean existsByMobile(String mobile);

    void save(Member member);

    void delete(Member member);
}
```

## 10.2 资源库实现

```java
public class MongoMemberRepository
        implements MemberRepository {

    private MongoTemplate mongoTemplate;

    @Override
    public Member byId(String id) {
        return mongoTemplate.findById(
            id, Member.class
        );
    }

    @Override
    public void save(Member member) {
        mongoTemplate.save(member);
    }

    // 省略其他实现
}
```

资源库通常分为两个部分。

```mermaid
flowchart TD
    A["应用服务"]
    B["领域服务"]
    C["MemberRepository 接口"]
    D["MongoMemberRepository 实现"]
    E["MongoDB"]

    A -->|依赖| C
    B -->|依赖| C
    D -->|实现| C
    D -->|操作| E

    subgraph Domain["领域层"]
        B
        C
    end

    subgraph Infrastructure["基础设施层"]
        D
        E
    end
```

这体现了依赖倒置原则。

领域层定义自己需要什么能力，基础设施层提供具体实现。

## 10.3 Repository 与 DAO 的区别


| 对比维度         | Repository     | DAO                  |
| ---------------- | -------------- | -------------------- |
| 设计视角         | 领域模型       | 数据访问             |
| 操作单位         | 聚合根         | 表、记录、数据对象等 |
| 核心目的         | 管理聚合的存取 | 封装数据库操作       |
| 接口语义         | 面向业务对象   | 面向数据操作         |
| 是否对应数据库表 | 不一定         | 通常联系更紧密       |

码如云强调在写模型中以聚合根为单位建立资源库，内部实体和值对象通常不单独拥有资源库。[码如云文档中心](https://docs.mryqr.com/ddd-aggregate-root-and-repository/?utm_source=chatgpt.com)

---

# 十一、领域事件 Domain Event

领域事件表示领域中已经发生的、具有业务意义的事实。

例如：

- 成员已创建。
- 订单已支付。
- 表单已审批。
- 商品已发货。
- 成员手机号已修改。

## 11.1 命令、事件和查询的区别


| 类型                  | 表达的含义     | 示例         |
| --------------------- | -------------- | ------------ |
| Command 命令          | 希望发生什么   | 请支付订单   |
| Domain Event 领域事件 | 已经发生了什么 | 订单已支付   |
| Query 查询            | 希望知道什么   | 查询订单详情 |

## 11.2 领域事件解决什么问题？

假设订单支付成功后，需要：

- 增加用户积分。
- 发送支付通知。
- 更新销售统计。
- 通知仓储系统。

可以通过领域事件降低这些业务之间的耦合。

```mermaid
flowchart TD
    A["支付订单"]
    A --> B["Order.pay()"]
    B --> C["订单已支付事件"]
    C --> D["积分处理器"]
    C --> E["通知处理器"]
    C --> F["统计处理器"]
    C --> G["仓储处理器"]
```

订单聚合只需要表达订单已经支付的事实，各个处理器自行决定如何响应。

## 11.3 事件的产生、发布和消费

码如云的领域事件实现非常值得学习。

```mermaid
sequenceDiagram
    participant A as 应用服务
    participant B as 聚合根
    participant C as 资源库
    participant D as 事件发布器
    participant E as 事件消费者

    A->>B: 执行业务操作
    B->>B: 更新状态并暂存事件
    A->>C: 保存聚合
    C->>C: 同一事务保存聚合和事件
    C-->>A: 提交成功
    D->>C: 读取待发布事件
    D->>E: 投递事件
    E->>E: 去重并处理
```

这一方案与事务发件箱模式（Transactional Outbox）相近。

涉及几个重要概念：


| 概念         | 含义                                   |
| ------------ | -------------------------------------- |
| 事件发布器   | 负责向外发送事件                       |
| 事件消费者   | 负责接收事件                           |
| 事件处理器   | 协调事件发生后的业务行为               |
| 最终一致性   | 允许暂时不一致，经过后续处理后达到一致 |
| 至少一次投递 | 消息可能被重复发送                     |
| 幂等性       | 重复执行不会产生额外的业务效果         |
| 事件发布表   | 记录待发送事件，支持失败重试           |

领域事件是业务概念，消息队列是可选的技术实现。码如云还专门处理了事件发布失败和重复消费的问题。[码如云文档中心](https://docs.mryqr.com/ddd-domain-events/?utm_source=chatgpt.com)

---

# 十二、CQRS 命令查询职责分离

CQRS（Command Query Responsibility Segregation）是一种经常与 DDD 配合使用的架构模式。

基本思想是将写操作与读操作分别设计。


| 写操作 Command | 读操作 Query |
| -------------- | ------------ |
| 创建订单       | 查询订单列表 |
| 修改手机号     | 查询成员详情 |
| 审批表单       | 查询审批结果 |
| 删除成员       | 搜索成员     |

## 12.1 为什么需要 CQRS

因为读写操作关注的问题存在明显差异。


| 维度       | 写操作             | 读操作       |
| ---------- | ------------------ | ------------ |
| 核心目标   | 保证业务正确       | 高效提供数据 |
| 主要逻辑   | 业务规则           | 查询和展示   |
| 模型       | 聚合、实体、值对象 | 读模型、DTO  |
| 变化原因   | 业务规则变化       | 页面需求变化 |
| 一致性要求 | 通常较高           | 根据场景决定 |

## 12.2 CQRS 的三种实现方式

码如云将其总结为三个层次。[码如云文档中心](https://docs.mryqr.com/ddd-cqrs/?utm_source=chatgpt.com)

### 第一层：流程分离

分别建立命令服务和查询服务。

```java
MemberCommandService
MemberQueryService
```

读写仍然可以使用相同的领域对象。

### 第二层：模型分离

写操作采用领域模型，读操作直接构建面向展示的读模型。

```mermaid
flowchart TD
    A["客户端"]
    A --> B["CommandService"]
    A --> C["QueryService"]

    B --> D["领域模型"]
    D --> E["Repository"]
    E --> F[("数据库")]

    C --> G["读模型查询"]
    G --> F
```

例如查询成员列表时，可以直接从数据库构建 `QListMember`，无需加载完整的 `Member` 聚合。

### 第三层：数据源分离

进一步为查询建立专门的数据存储。

```mermaid
flowchart TD
    A["写请求"] --> B["写模型"]
    B --> C[("写数据库")]
    B --> D["领域事件"]
    D --> E["读模型更新器"]
    E --> F[("读数据库")]
    G["读请求"] --> H["查询服务"]
    H --> F
```

这种方式可以针对不同读写需求进行优化，同时会引入同步延迟和一致性维护成本。

CQRS 属于可选的架构模式，DDD 项目不一定需要独立的读写数据库。[martinfowler.com](https://martinfowler.com/bliki/CQRS.html?utm_source=chatgpt.com)

---

# 十三、DDD 的分层架构

了解以上领域概念后，就可以将它们放到完整的软件架构中理解。

```mermaid
flowchart TD
    UI["用户界面、客户端、第三方系统"]

    subgraph L1["接口层"]
        C["Controller"]
        DTO["请求与响应 DTO"]
    end

    subgraph L2["应用层"]
        AS["应用服务"]
        EH["事件处理器"]
        QS["查询服务"]
    end

    subgraph L3["领域层"]
        DS["领域服务"]
        AR["聚合根"]
        EV["实体与值对象"]
        FA["工厂"]
        RI["资源库接口"]
        DE["领域事件"]
    end

    subgraph L4["基础设施层"]
        RP["资源库实现"]
        DB[("数据库")]
        MQ["消息中间件"]
    end

    UI --> C
    C --> AS
    C --> QS
    C --> DTO
    AS --> DS
    AS --> AR
    AS --> FA
    AS --> RI
    DS --> AR
    AR --> EV
    AR --> DE
    RP -->|实现| RI
    RP --> DB
    QS --> DB
    DE -.->|发布| MQ
    MQ -.-> EH
```

## 四层架构的职责


| 层次       | 英文           | 主要职责           | 包含的对象                                    |
| ---------- | -------------- | ------------------ | --------------------------------------------- |
| 接口层     | Interfaces     | 与外部世界交互     | Controller、请求响应 DTO                      |
| 应用层     | Application    | 组织业务用例       | ApplicationService、Command、EventHandler     |
| 领域层     | Domain         | 表达业务知识与规则 | Aggregate、Entity、VO、DomainService、Factory |
| 基础设施层 | Infrastructure | 提供具体技术能力   | Repository 实现、数据库、消息组件             |

其中，**领域层是整个架构的业务核心，应用层负责让领域模型完成实际的业务用例。**

整洁架构、分层架构、六边形架构都可以与 DDD 配合使用。

---

# 十四、DDD 完整请求处理流程

现在用码如云真实的修改手机号用例，将前面的所有概念串起来。

## 14.1 完整调用过程

```mermaid
sequenceDiagram
    participant C as Controller
    participant A as 应用服务
    participant R as 资源库
    participant D as 领域服务
    participant M as Member聚合根

    C->>A: 提交修改手机号命令
    A->>A: 限流和验证码检查
    A->>R: 加载当前成员
    R-->>A: 返回Member
    A->>D: 请求修改手机号
    D->>D: 检查密码
    D->>R: 查询手机号是否已被占用
    R-->>D: 返回查询结果

    alt 已被占用
        D-->>A: 拒绝修改
    else 允许修改
        D->>M: changeMobile()
        M->>M: 更新手机号和识别标记
        M->>M: 记录领域事件
        D-->>A: 操作完成
        A->>R: 保存Member
    end
```

## 14.2 每个对象究竟负责什么？


| 组件                    | 负责的工作                         |
| ----------------------- | ---------------------------------- |
| `MemberController`      | 接收 HTTP 请求                     |
| `ChangeMyMobileCommand` | 携带手机号、验证码和密码           |
| `MemberCommandService`  | 协调用例、管理事务、加载和保存成员 |
| `MemberRepository`      | 提供成员存取和手机号存在性查询     |
| `MemberDomainService`   | 根据跨成员业务规则判断是否允许修改 |
| `Member`                | 正确修改自身状态                   |
| `MobileChangedEvent`    | 描述手机号已经变更的事实           |
| `Repository` 实现       | 完成具体的数据库操作               |

这条链路是理解整个系列文章最好的切入点。[码如云文档中心](https://docs.mryqr.com/ddd-introduction/?utm_source=chatgpt.com)

另外需要补充一个实际工程问题。两个请求可能同时查询到手机号未被占用，因此严格的唯一性要求通常还需要数据库唯一约束或等效的并发控制机制。仅凭领域服务中的一次查询无法完全保证并发一致性。[MongoDB Docs](https://www.mongodb.com/docs/manual/core/index-unique/?utm_source=chatgpt.com)

---

# 十五、DDD 项目工程结构

码如云采用了一个非常值得借鉴的分包原则：

**先按照业务划分，再按照技术职责划分。**

按照文章中的工程结构，可以简化为：

```text
com.mryqr
├── core
│   ├── member
│   │   ├── MemberController.java
│   │   ├── command
│   │   │   ├── MemberCommandService.java
│   │   │   └── ChangeMyMobileCommand.java
│   │   ├── domain
│   │   │   ├── Member.java
│   │   │   ├── MemberFactory.java
│   │   │   ├── MemberRepository.java
│   │   │   ├── MemberDomainService.java
│   │   │   └── event
│   │   ├── eventhandler
│   │   ├── infrastructure
│   │   └── query
│   ├── group
│   ├── app
│   └── submission
├── management
├── integration
└── common
```

这种方式能够让开发人员打开项目后，首先看到系统包含哪些业务，再进一步了解每个业务内部的技术实现。

DDD 本身没有规定必须使用某一种工程目录结构。上述结构是码如云结合自身实践做出的选择。[码如云文档中心](https://docs.mryqr.com/ddd-project-structure/?utm_source=chatgpt.com)

## Lombok 与领域模型

作者还特别强调了 Lombok 的使用方式。


| 注解                 | 使用建议                       |
| -------------------- | ------------------------------ |
| `@Setter`            | 避免在领域对象上批量使用       |
| `@Data`              | 避免自动暴露不受约束的修改能力 |
| `@Getter`            | 可以使用，但注意可变集合的暴露 |
| `@Value`             | 适合构建不可变的值对象         |
| `@Builder`           | 适合组织复杂对象的创建参数     |
| `@NoArgsConstructor` | 根据持久化框架需要控制访问权限 |

其背后的原则是保护领域对象的封装性，确保调用者无法绕过业务行为直接破坏内部状态。[码如云文档中心](https://docs.mryqr.com/how-to-use-lombok-in-ddd/?utm_source=chatgpt.com)

---

# 十六、DDD 核心概念总表

最后，将所有主要概念归纳到一张表中，方便以后复习和实际开发时查阅。


| 层次     | 概念         | 一句话理解                         |
| -------- | ------------ | ---------------------------------- |
| 总体思想 | DDD          | 让业务知识驱动软件设计             |
| 战略设计 | 领域         | 软件所解决的业务问题范围           |
| 战略设计 | 子域         | 领域中相对独立的业务能力           |
| 战略设计 | 核心域       | 决定产品竞争力的业务               |
| 战略设计 | 支撑域       | 支撑核心业务的定制化能力           |
| 战略设计 | 通用域       | 可以复用成熟方案的能力             |
| 战略设计 | 领域专家     | 掌握真实业务知识的人               |
| 战略设计 | 通用语言     | 团队共同使用的业务语言             |
| 战略设计 | 限界上下文   | 一套业务模型的适用边界             |
| 战略设计 | 上下文映射   | 不同业务上下文之间的关系           |
| 战略设计 | 防腐层       | 隔离外部模型对内部模型的影响       |
| 模型设计 | 领域模型     | 业务知识和业务规则的抽象表达       |
| 模型设计 | 领域对象     | 业务概念在程序中的具体表达         |
| 战术设计 | 聚合         | 业务一致性的维护边界               |
| 战术设计 | 聚合根       | 聚合的对外入口和一致性维护者       |
| 战术设计 | 实体         | 通过业务身份识别的对象             |
| 战术设计 | 值对象       | 通过属性值描述的对象               |
| 战术设计 | 不变条件     | 必须始终维护的业务约束             |
| 战术设计 | 工厂         | 负责创建合法的领域对象             |
| 战术设计 | 领域服务     | 承担无法自然归属单个对象的业务规则 |
| 战术设计 | 领域事件     | 业务中已经发生的重要事实           |
| 战术设计 | 资源库       | 以聚合根为单位的存取抽象           |
| 应用层   | 应用服务     | 组织和协调完整业务用例             |
| 应用层   | 命令         | 表达希望执行的业务操作             |
| 应用层   | 查询         | 表达希望获得的数据                 |
| 应用层   | 事件处理器   | 响应事件并协调后续行为             |
| 技术实现 | DTO          | 跨边界传递数据的对象               |
| 技术实现 | 基础设施     | 数据库、消息、外部接口等技术实现   |
| 配套架构 | CQRS         | 分离读写职责                       |
| 配套架构 | 事件驱动架构 | 通过事件协调不同组件               |
| 配套架构 | 整洁架构     | 控制依赖方向，保护业务核心         |
| 配套架构 | 事件溯源     | 通过事件序列重建业务状态           |

---

# 十七、如何在自己的项目中实践 DDD

如果真正拿到一个业务需求，我建议按照以下顺序展开设计。

```mermaid
flowchart TD
    A["理解真实业务需求"]
    B["提炼业务概念和通用语言"]
    C["识别领域与子域"]
    D["划分限界上下文"]
    E["识别业务用例和业务规则"]
    F["找出必须维护的不变条件"]
    G["划分聚合并识别聚合根"]
    H["设计实体与值对象"]
    I["设计工厂和领域服务"]
    J["定义资源库与领域事件"]
    K["编写应用服务"]
    L["实现接口和基础设施"]
    M["通过测试验证模型"]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
    I --> J --> K --> L --> M
    M -.->|发现新的业务认识| B
```

其中最重要的是两个问题。

**第一个问题，业务边界在哪里？**

这个问题决定战略设计的质量。

**第二个问题，业务规则应该由谁负责维护？**

这个问题决定战术设计的质量。

---

# 十八、对这 13 篇文章的最终总结

码如云整套文章最值得吸收的内容，可以归纳为以下八条设计原则。

1. **以业务驱动设计。** 优先理解业务，再考虑数据库结构和技术框架。
2. **用边界控制复杂度。** 大范围通过限界上下文划分，小范围通过聚合划分。
3. **将数据与行为封装在一起。** 让领域对象拥有维护自身状态的能力。
4. **通过不变条件维护业务正确性。** 所有入口都必须遵守相同的业务约束。
5. **让应用服务负责协调。** 将核心业务判断交给领域模型。
6. **让基础设施依赖业务抽象。** 降低数据库、框架和中间件对业务的影响。
7. **通过领域事件降低耦合。** 让不同业务模块可以相对独立地响应变化。
8. **根据复杂度选择设计手段。** 简单业务可以保持简单，复杂核心业务值得精细建模。

同时也要注意，码如云采用的聚合根公共基类、每个聚合对应一套分包、写方法返回 `void`、独立工厂类、Lombok 使用规范等，都属于作者的工程实践选择，不能全部当作 DDD 的强制规范。

---

**如果只能用一句话来总结 DDD，我会这样描述：**

> DDD 通过深入理解业务，提炼出能够准确表达业务知识的领域模型，再通过合理的边界划分、对象封装和职责分配，将复杂的业务规则转化为结构清晰、行为明确、易于维护和持续演进的软件系统。

# 原文索引

| 编号 | 码如云文章 | 推荐回看内容 |
|---|---|---|
| 1 | [DDD 入门](https://docs.mryqr.com/ddd-introduction/) | 比较事务脚本、贫血对象和富领域对象 |
| 2 | [DDD 概念大白话](https://docs.mryqr.com/ddd-in-plain-words/) | 建立核心概念之间的联系 |
| 3 | [战略设计](https://docs.mryqr.com/ddd-strategic-design/) | 从业务语义识别模块边界 |
| 4 | [代码工程结构](https://docs.mryqr.com/ddd-project-structure/) | 了解业务优先的包结构与测试 |
| 5 | [请求处理流程](https://docs.mryqr.com/ddd-request-process-flow/) | 跟踪表单提交的创建、审批、编辑与删除 |
| 6 | [聚合根与资源库](https://docs.mryqr.com/ddd-aggregate-root-and-repository/) | 用分组案例理解不变条件和聚合存取 |
| 7 | [实体与值对象](https://docs.mryqr.com/ddd-entity-and-value-object/) | 按身份、相等性、可变性区分对象 |
| 8 | [应用服务与领域服务](https://docs.mryqr.com/ddd-application-service-and-domain-service/) | 划分用例编排与业务判断 |
| 9 | [领域事件](https://docs.mryqr.com/ddd-domain-events/) | 理解事件建模、发布、重试与幂等 |
| 10 | [CQRS](https://docs.mryqr.com/ddd-cqrs/) | 比较流程、模型、数据源三种分离 |
| 11 | [后端开发就是 CRUD？没那么简单！](https://docs.mryqr.com/backend-is-not-crud/) | 对照换号用例看从输入到落库的各项职责 |
| 12 | [整洁架构能有多整洁？](https://docs.mryqr.com/how-clean-can-clean-architecture-be/) | 理解框架隔离及成本取舍 |
| 13 | [DDD 项目中使用 Lombok 的正确姿势](https://docs.mryqr.com/how-to-use-lombok-in-ddd/) | 检查构造、相等性和可变集合暴露 |
