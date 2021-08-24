#  **1、概述** 
Spock是国外一款优秀的测试框架，基于BDD思想，功能强大，能够让我们的测试代码规范化，结构层次清晰，结合groovy动态语言的特点以及自身提供的各种标签让编写测试代码更加高效和简洁，提供一种通用、简单、结构化的描述语言。
摘用网络上一段关于spock的特点总结：  
让测试代码更规范，内置多种标签来规范单元测试代码的语义，测试代码结构清晰，更具可读性，降低后期维护难度。  
● 提供多种标签，比如：given、when、then、expect、where、with、thrown......帮助我们应对复杂的测试场景。  
● 使用Groovy这种动态语言来编写测试代码，可以让我们编写的测试代码更简洁，适合敏捷开发，提高编写单元测试代码的效率。  
● 遵从BDD（行为驱动开发）模式，有助于提升代码的质量。  
● IDE兼容性好，自带Mock功能。  

spock解决了传统单元测试开发中的以下痛点：  
● 单元测试代码开发的成本和效率，让测试编写更简洁（得益于groovy）。  
● 单元测试的可读性，可维护性（得益于BDD和多种标签）。  
● 能够更好的验证代码的健壮性、设计的合理性（得益于BDD）。  
#  **2、关于groovy**   
鉴于程序员世界都是实践大于理论，有必要先介绍下关于groovy的一些基础知识，让实践更加容易 ~~  
* 简介  
Groovy是 Apache 旗下的一门基于 JVM 平台的动态/敏捷编程语言，语法非常简练，开发效率也非常高，Groovy 可以与 Java 语言无缝对接，在写 Groovy 的时候如果忘记了语法可以直接按Java的语法继续写，也可以在 Java 中调用 Groovy 脚本，这代表Groovy对我们这些java程序员来说学习成本是很低的。
* 概要语法    
1、不需要分号（相较于Java）  
2、类的默认作用域是public, 不需要getter/setter方法。  
3、def关键字定义的变量类型都是Object，任何变量、 方法都能用def定义/声明 , 在 Groovy 中“一切都是对象 "。  
4、定义数据结构：
 
```
def list = [11, 12, 13, 14] // 列表, 默认是ArrayList
def list = ['Angular', 'Groovy', 'Java'] as List // 字符串列表
list << 8 // 同list.add(8)
[] // 一个空列表
def map = ['TopicName': 'Lists', 'TopicName': 'Maps'] // map, LinkedHashMap
[:] // 空map
// 循环
map.each {
    print it.key
}
```

5、Java 的 == 实际相当于 Groovy 的 is() 方法，而 Groovy 的 == 则是等于equals()。 在Groovy中要想比较对象的引用，不能用 ==，而应该用 a.is(b)。
6、with语法(闭包实现)

```
// 这种方式创建对象，很简洁 不用各种set呀
def p = new Person(id: 11,name: "12312")
// with语法 直接可以操作对象的方法
p.with {
    println(id) // 访问属性
    println(it.name) // it代表当前对象引用，可以省略
    println(hashCode()) // 访问方法
}
```

仅需要大致理解以上语法应该就够用了。
注：groovy支持所有的java语法。
##  **3、单元测试实践**     
### ## **一、简单模式**    
下面直接来看一下例子：  

```
def "第一个简单demo 简单模式"() {
        // 预制数据，mock对象等等
        given:
        // 这种方式创建对象，很简洁 不用各种set
        def p = new Person(id: 11,name: "12312")
        // with语法 直接可以操作对象的方法
        p.with {
            println(id) // 访问属性
            println(it.name) // it代表当前对象引用，可以省略
            println(hashCode()) // 访问方法
        }
        // 对上一个标签的补充，可选，可写一些mock的返回值。
        and:
        println("and，可选")
        // 执行你的测试逻辑
        when:
        // 这里简单设置一下属性，一般来说这里写你需要测试的方法的调用。
        p.id = 999
        p.name = "hhh"
        // 校验你的逻辑是否成功（断言）
        then:
        // 这里的with用法一样的，但是由spock实现
        with(p){
            // 断言
            id == 999
            name == "hhh"
        }
    }
```

given（可选）: 预制数据，mock对象，输入条件（预制参数）。
when：执行需要测试的逻辑。
then：验证结果（断言）。
and：补充（可选）。
经过这个例子，大概就理解怎么用啦，但是这离我们真实环境的用例，还差很多。
下面看一个结合springboot和mock功能的用例：
要测试的场景很简单，就是创建个订单，会先校验库存、用户状态，代码如下：

```
public Integer createOrder(CreateOrderParam param) {
    // 拿产品信息，做处理。。。 rpc
    ProductDTO productById = productClient.getProductById(param.getProductTypeId());
    if (productById.getRemain() <= 0) {
        throw new RuntimeException("库存不足");
    }
    // 拿用户信息，做处理。。。 rpc
    UserDTO userById = userClient.getUserById(param.getUserId());
    if (userById.getStatus() == -1) {
        // 测试异常情况
        throw new RuntimeException("用户在黑名单");
    }
    // 创建订单。。。 db
    Integer orderId = orderDAO.create();
    // 扣除库存。。。 todo
    return orderId;
}
```

作为单元测试的维度，不应去依赖别的服务提供方，此处就需要mock操作了，单元测试如下，包含了异常测试：  

```
@SpringBootTest
class OrderServiceImplTest extends Specification {

    @Autowired
    private OrderServiceImpl orderService
    // 该注解是spock提供的，使用后ProductClient会变成mock的bean，
    // 这样就可以预制返回的数据，并不会真实调用
    @SpringBean
    ProductClient productClient = Mock()
    // 该注解是spock提供的，使用后如果你没有去为该bean预制返回数据，它会走真实的逻辑，
    // 如果预制了 则会跟SpringBean效果一致
    @SpringSpy
    OrderDAO orderDAO

    @SpringBean
    UserClient userClient = Mock()
    /**
     * 该方法在本类的测试用例执行之前都会调用
     */
    void setup() {
        userClient.getUserById(_ as Integer) >> new UserDTO(id: 000, status: 1)
    }

    def "测试正常创建订单"() {
        given:
        def createOrderParam = new CreateOrderParam(userId: 11, productTypeId: 1)
        // mock返回值  _ 表示匹配任意Integer参数
        productClient.getProductById(_ as Integer) >> new ProductDTO(remain: 100)
        // 预制多次调用的返回值，可用集合表示
        orderDAO.create() >> 100 >> 101
        when:
        def result1 = orderService.createOrder(createOrderParam)
        def result2 = orderService.createOrder(createOrderParam)
        then:
        result1 == 100
        result2 == 101
    }

    def "测试创建订单发生异常"() {
        given:
        def createOrderParam = new CreateOrderParam(userId: 11, productTypeId: 1)
        // mock返回值  _ 表示匹配任意Integer参数
        productClient.getProductById(_ as Integer) >> new ProductDTO(remain: -1)
        orderDAO.create() >> 100
        when:
        orderService.createOrder(createOrderParam)
        then:
        thrown(RuntimeException)
    }

}
```

### **where模式**
相较于其他测试框架，spock最牛的就是这个where模式的测试功能（也可以叫参数化测试），在业务复杂的场景下，会有很多个逻辑分支，如果一个个写case，那也太费事费力了，并且不直观。
下面看看where模式：  
这里以测试创建订单请求参数场景为例，真实场景可能还要更复杂。

```
public void checkParam(CreateOrderParam param) {
    if (param.getUserId() == null) {
        throw new BusinessException("10001","用户id参数错误");
    }
    if (param.getProductTypeId() == null) {
        throw new BusinessException("10002","产品id参数错误");
    }
    if (param.getCount()== null || param.getCount() <= 0) {
        throw new BusinessException("10003","产品数量参数错误");
    }
}
```

测试用例：

```
@Unroll
def "where 模式测试#caseName"() {
    given:
    def createOrderParam = new CreateOrderParam(userId: userId, productTypeId: productTypeId, count: count)
    when:
    orderService.checkParam(createOrderParam)
    then:
    def exception = thrown(expectedException)
    expectedCode == exception.code
    where:
    caseName  | userId | productTypeId | count | expectedException                  | expectedCode
    "用户id为空"  | null   | 1             | 1     | OrderServiceImpl.BusinessException | "10001"
    "产品id为空"  | 1      | null          | 1     | OrderServiceImpl.BusinessException | "10002"
    "产品数量为负数" | 1      | 1             | -1    | OrderServiceImpl.BusinessException | "10003"
}
```

上述@Unroll注解的作用是，执行的测试用例中含有caseName，能更好的定位失败的用例。
