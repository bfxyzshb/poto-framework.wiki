# poto框架介绍及使用
## 介绍
- poto实现CQRS读写分离以及对DDD中聚合根对关系型数据库操作的约束框架
   - 支持command命令总线 和 event事件总线
   - 支持对聚合根约束
### 案例介绍
 - 业务：订单存在多个子订单以及订单配送地址。
 - 首先DDD领域模型是对实体 值对象的聚合。聚合中存在聚合根、实体、值对象构成一个领域，聚合根其实就是实体，只是将实体和值对象在一致性边界内组成聚合。
 - 聚合根是订单（Order），实体为子订单(LineItem)，值对象（Address）
 - 聚合根约束（Order）
   - 继承AbstractAggregateRoot抽象类
   - class Order extends AbstractAggregateRoot<OrderId>
 - 实体 (LineItem)
   - 继承AbstractDomainObject抽象类
   - class LineItem extends AbstractDomainObject<OrderId>
## 使用
  ### 引入pom
  ```xml
     <dependency>
            <groupId>com.weibo.poto</groupId>
            <artifactId>poto-spring</artifactId>
            <version>1.0.0</version>
     </dependency>
  ```
  ### 开启poto
  - 添加@EnablePoto注解
  ```java
  @SpringBootApplication(exclude = {DataSourceAutoConfiguration.class})
  @ComponentScan({"com.weibo.ddd"})
  @EnablePoto
  public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
      }
  }  
  ```
### CQRS 读写分离实现
 #### command命令总线
 ##### 引用CommandBus
 - @Autowired CommandBus commandBus;
 ##### 发送command(路由)
 - commandBus.dispatch(orderCreateCommand)

 ```java
  @RestController
public class indexController {

    @Autowired
    CommandBus commandBus;

    @RequestMapping("/order/save")
    @ResponseBody
    public void saveOrder() {
        /**
         * （1）通用的大Map，也可以保证接口兼容性，但需要在代码里解决Map解析和异常处理的问题。
         * （2）固定参数，但如果未来的需求变更，可能需要接口变更，造成可能的接口不兼容。
         * 我们通过对所有的入参做强类型显性化包装，可以确保
         * 1.接口的兼容
         * 2.参数的可拓展性。同时，通过对多个参数的显性封装。
         * 3.我们能更明确的理解该方法的“目的性”，不需要再仅仅通过方法名去理解方法的目的。
         */
        OrderCreateCommand orderCreateCommand = new OrderCreateCommand("测试", "北京", new BigDecimal(100));
        Protocol protocol = new DefProtocl();
        protocol.getExtensionName();
        orderCreateCommand.setProtocol(protocol);
        Response response = commandBus.dispatch(orderCreateCommand);
        System.out.println(response);
    }
}
 ```
##### 处理command
 - 方法添加@CommandHandler注解
```java
@CommandHandler
    public String handleOrderCreateCommand(OrderCreateCommand orderCreateCommand) {
        Order order = new Order();
        order.setId(new OrderId(1L));
        order.setAddress(new Address("", "", orderCreateCommand.getCity(), ""));
        List<LineItem> lineItems = Lists.newArrayList();
        lineItems.add(new LineItem(new OrderId(1L), orderCreateCommand.getMoney()));
        order.setLineItems(lineItems);
        orderRepository.save(order);
        return "success";
    }
```
##### event事件和command类似参考以上代码
 - @Autowired EventBus eventBus
 - eventBus.dispatch(orderEvent)
 - 聚合根和领域模型之间的操作通过事件完成解耦
 - 当一个聚合根上的操作引发了其他聚合根的变更时，将这些变更作为领域事件发布出去，其他聚合根可以订阅这些事件并更新自己的状态
 - 保证聚合间的数据一致性
 - 将事件从一个子域发布到另一个子域，使得这两个子域可以解耦，不用相互知道彼此的存在。

### 聚合根关系性数据库的约束
 - 前面提到在一致性边界内，实体数据（聚合根）具备强一致性（在这个边界内的行为都是原子的），保存，更新保证聚合根、实体都应原子性。
 - 保存订单的时候，由于存在多个子订单，为了保证一致性事务，保存订单和子订单在一个事务中
 ```java   
            //保存订单
            orderDAO.insert(orderDO);
            //循环保存子订单，当然可以用batchUpdate
            for (LineItem lineItem : aggregate.getLineItems()) {
                //save(lineItem);
                LineItemDO lineItemDO = lineItemConverter.toData(lineItem);
                if (lineItem.getId() != null && lineItem.getId().getId() > 0) {
                    lineItemDAO.update(lineItemDO);
                } else {
                    lineItemDAO.insert(lineItemDO);
                    lineItem.setId(lineItemConverter.fromData(lineItemDO).getId());
                }
            }
 ```
- 更新订单的时候，假如现在只有一个子订单发生改变，但是为了保证聚合内的原子性，只能操作聚合根Order，而无法单独针对
某个非Aggregate Root的Entity直接操作；这时候更新的话，不知道那些子订单发生改变，全部更新的话，造成很多无用update。
- 变更追踪
  - 基于snapshot快照的方案解决更新时造成的无用update：当数据从DB里取出来后，在内存中保存一份snapshot，然后在数据写入时和snapshot比较那些实体发生变化完成更新操作。也就是框架中的db支撑类DbRepositorySupport，实现也很简单可以自行看代码。
  - 在查出聚合根时attach对象
```java
    public T find(@NotNull ID id) {
        T aggregate = this.onSelect(id);
        if (aggregate != null) {
            // 这里的就是让查询出来的对象能够被追踪。
            // 如果自己实现了一个定制查询接口，要记得单独调用attach。
            this.attach(aggregate);
        }
        return aggregate;
    }
```
  - 更新时做diff,最终的改变在更新到本地快照
 ```java
public void save(@NotNull T aggregate) {
        // 如果没有ID，直接插入
        if (aggregate.getId() == null) {
            this.onInsert(aggregate);
            this.attach(aggregate);
            return;
        }

        // 做Diff
        EntityDiff diff = aggregateManager.detectChanges(aggregate);
        if (diff.isEmpty()) {
            return;
        }

        // 调用UPDATE
        this.onUpdate(aggregate, diff);

        // 最终将DB带来的变化更新回AggregateManager
        aggregateManager.merge(aggregate);
    }
```
 
### 源码
- 源代码：http://git.intra.weibo.com/hebiao1/sample-poto