## 背景说明

Dubbo是淘宝的开源SOA框架. 由于其简单易用, 功能强大, 现已越来越多的被许多大公司使用, 定制, 完善. 我们在项目中进行系统重构和扩展时, 也使用Dubbo作为底层的服务支撑框架. 

Dubbo框架涉及到的技术点众多, 功能十分丰富, 但代码注释和文档却不甚完善. 由此我抽时间梳理了下Dubbo主要的流程, 并整理如下.

## 插件体系
对于像Dubbo这种涉及到技术点很多的框架, 需要有一种插件体系技术来明确哪些扩展点需要加载, 哪些不需要, 以便于系统的维护和扩展.

Dubbo借鉴了JDK6中的ServiceLoader并进行了功能的加强. 

默认情况下, Dubbo扩展点配置文件在如下三个位置:
- META-INF/dubbo/internal/
- META-INF/dubbo/
- META-INF/services/

配置文件的格式为:

```
<name>=<扩展点实现>
```

Dubbo扩展点体系为:
![插件体系](attachment/img/plugin-architecture.png)


说明如下:

- ExtensionLoader: 扩展点加载器. 每个扩展点对应一个ExtensionLoader

- Normal扩展点实现

- Default扩展点实现: 在扩展点接口上用@SPI注解(原来使用的是@EXTENSION注解)标示哪个是默认的

- Adaptive扩展点实现: 自适应扩展点实现.类似于Spring中的自动装配.针对类似于setXXX()的public方法, 实现扩展点的自动装配. 通过给方法或类加@Adaptive注解,来告知此类或方法是否自适应: 类前面加@Adaptive注解, 表明此类为显式自适应类(显式自适应类对应每个只是用扩展点只能有一个); 方法前面加@Adaptive注解, 表明此方法是一个自适应扩展点,会通过Adaptive类代理实现. 如果存在显式自适应类, 则使用此显式自适应类, 如果不存在, 则通过动态生成的自适应类(自适应点类名+$Adpative)来进行匹配.如果方法没有@Adaptive注解, 则在动态代理方法生成时返回UnsupportedOperationException异常.具体装配哪个实现类由@Adaptive注解值决定. 可参考Dubbo开发手册. 

生成动态自适应类的相关代码在`ExtensionLoader.getAdaptiveExtension()`中, 可自行走读

- Wrapper扩展点实现:包装扩展点实现.类似于代理模式, 本身并不实现接口方法, 而是代理给其他接口实现. 被代理的实际类通过构造函数传入. 如果一个扩展点既有一般的扩展点, 又有wrapper扩展点, 则自动会使用wrapper扩展点来包装一般的扩展点. 相应的代码在`ExtensionLoader.createExtension()`方法中,为:

```
	if (wrapperClasses != null && wrapperClasses.size() > 0) {
		for (Class<?> wrapperClass : wrapperClasses) {
			instance = injectExtension((T) wrapperClass.getConstructor(type).newInstance(instance));
		}
	}
```

- Activate扩展点实现: 自激活扩展点. 使用@Activate注解. 配合URL,当URL中的参数匹配@Activate注解中的value和group时(参考Dubbo开发手册),会自动激活(当然, 自动激活也是通过代码来实现的. 比如Filter接口的实现类都是自激活的扩展点, 激活代码在ProtocolFilterWrapper.buildInvokerChain()方法中)

## 动态装配
对于Adaptive扩展点实现,由两种方式. 一种是直接在类上加@Adaptive注解,表明此为Adaptive类. 另一种方式为动态生成Adaptive代码, 使用Java或Javassist方式来生成字节码.

为什么会生成动态Adaptive类呢? 这是由于很多Adaptive类的代码结构一致. 这是参数不同而已. 比如下面的代码:

```
/** Protocol$Adpative.java **/

public com.alibaba.dubbo.rpc.Exporter export(com.alibaba.dubbo.rpc.Invoker arg0)
		throws com.alibaba.dubbo.rpc.RpcException {
	if (arg0 == null)
		throw new IllegalArgumentException("com.alibaba.dubbo.rpc.Invoker argument == null");
	if (arg0.getUrl() == null)
		throw new IllegalArgumentException("com.alibaba.dubbo.rpc.Invoker argument getUrl() == null");
	com.alibaba.dubbo.common.URL url = arg0.getUrl();
	String extName = (url.getProtocol() == null ? "dubbo" : url.getProtocol());
	if (extName == null)
		throw new IllegalStateException("Fail to get extension(com.alibaba.dubbo.rpc.Protocol) name from url("
				+ url.toString() + ") use keys([protocol])");
	com.alibaba.dubbo.rpc.Protocol extension = (com.alibaba.dubbo.rpc.Protocol) ExtensionLoader
			.getExtensionLoader(com.alibaba.dubbo.rpc.Protocol.class).getExtension(extName);
	return extension.export(arg0);
}


/** ProxyFactory$Adpative.java **/
public java.lang.Object getProxy(com.alibaba.dubbo.rpc.Invoker arg0) throws com.alibaba.dubbo.rpc.RpcException {
	if (arg0 == null)
		throw new IllegalArgumentException("com.alibaba.dubbo.rpc.Invoker argument == null");
	if (arg0.getUrl() == null)
		throw new IllegalArgumentException("com.alibaba.dubbo.rpc.Invoker argument getUrl() == null");
	com.alibaba.dubbo.common.URL url = arg0.getUrl();
	String extName = url.getParameter("proxy", "javassist");
	if (extName == null)
		throw new IllegalStateException("Fail to get extension(com.alibaba.dubbo.rpc.ProxyFactory) name from url("
				+ url.toString() + ") use keys([proxy])");
	com.alibaba.dubbo.rpc.ProxyFactory extension = (com.alibaba.dubbo.rpc.ProxyFactory) ExtensionLoader
			.getExtensionLoader(com.alibaba.dubbo.rpc.ProxyFactory.class).getExtension(extName);
	return extension.getProxy(arg0);
}
```

可以看出,除了从URL中获取的参数不一样, 代码结构完全一致. 为避免这类代码多次的拷贝粘贴, 因此采用动态生成的方式. 

## Server端主流程

![server流程](attachment/img/server-flow.png)

说明如下:

- 服务暴露的入口为ServiceConfig.export()方法. 如果通过Spring容器加载, 则其入口为ServiceBean.afterPropertiesSet()方法(当设置delay值时)或onApplicationEvent()方法(未设置delay值时). 建议不要设置delay属性. 这样, 当Spring Bean初始化成功后, 才会进行服务暴露, 否则可能存在在bean的启动过程中就进行服务暴露. 按照Dubbo开发团队的说法, 在Spring2.x版本中,会出现死锁的情况.
 
- 由于一个服务存在多协议, 多注册中心的情况. 因此服务暴露是先按每协议暴露, 再按每注册中心去注册的. 

- 先在本地(INJVM)暴露服务. 这是由于服务也存在服务调用, 这时候可以走本地调用

- 注册中心服务暴露, 这又分为两个步骤:
	- 先在本地进行协议服务暴露. 
	- 注册到中心注册. 

- 本地协议服务暴露我们以Dubbo协议说明, 会调用DubboProtocol.export()

- 创建交换层对象(HeaderExchanger, HeaderExchangeServer). 交换层位于传输层之上, 用于封装请求, 响应等消息结构; 同步转异步操作等.

- 默认情况下,调用NettyServer的doOpen()方法, 以Netty NIO的方式暴露服务. 设定编解码器及Netty的ChannelHandler

- 创建传输层的对象(NettyTransport, NettyServer), 并传入ChannelHandler(注意: 不是Netty的ChannelHandler), 用于Server端数据的处理. ChannelHandler采用Wrapper方式一层层包裹, 按处理的先后顺序分别为:

	- MultiMessageHandler: 将收到的MultiMessage变成多条单个消息, 供后续ChannelHandler处理
	
	- HeartbeatHandler: 心跳处理
	
	- AllChannelHandler: 对应线程派发模型中的All Dispatcher, 每个请求一个线程处理
	
	- DecodeHandler: 如果消息可解码(Decodeable), 进行消息解码

	- HeaderExchangeHandler: 交换层语义处理. 比如请求响应模型等

	- DubboProtocol中的requestHandler对象: 将message转换为invoker调用. 也就是进行实际的服务方法调用. 同时, 这个对象也监听telnet命令并进行处理


- 服务暴露后, 需要将服务提供信息注册到注册中心. 通过RegistryFactory获取Registry扩展点实现. 这里我们以RedisRegistry说明. Registry扩展点及其实现类见下图:
	![Registry类图](attachment/img/registry-class-diagram.png)

- RegisRegistry调用doRegister()方法, 进行hset数据类型的服务注册.其中:
	```
	key: /dubbo/com.alibaba.dubbo.demo.DemoService/providers
	field: dubbo://192.168.62.106:20880/com.alibaba.dubbo.demo.DemoService?anyhost=true&application=demo-provider&dubbo=2.0.0&generic=false&interface=com.alibaba.dubbo.demo.DemoService&loadbalance=roundrobin&methods=sayHello&owner=william&pid=6932&side=provider&timestamp=1462792410335
	value: expireTime
	``` 
	, 并将此服务发布出去. 所有订阅此key的客户端都会受到"register"消息

- 提供者向注册中心订阅所有注册服务的覆盖配置，当注册中心有此服务的覆盖配置注册进来时，推送消息给提供者，让它重新暴露服务，这由管理页面完成

## Client端主流程

![client流程](attachment/img/client-flow.png)

说明如下:

- 服务引用的入口为ReferenceConfig.get()方法. 如果通过Spring容器加载, 则其入口为ReferenceBean.getObject()方法(延迟初始化情况)或afterPropertiesSet()方法(init属性为true,饥饿加载情况). 建议不要使用饥饿加载的情况. get()方法会调用init()方法进行初始化操作, 目的是生成接口代理

- 在ReferenceConfig.init()方法中,会进行如下操作:
	- 先加载resolve.file文件, 此文件可通过系统参数"dubbo.resolve.file"配置,为配置情况下读取用户目录下的dubbo-resolve.properties文件.如能读取到,直接解析并赋值给urls属性. (关于dubbo resolve功能可参见Dubbo用户手册)

	- 获取注册中心连接, 这里我们使用的是Redis注册中心. 判断注册中心的个数: 如果只有一个. 则返回MockClusterInvoker; 如果多个,则根据Cluster策略返回相应的Cluster Invoker. 这里说明下Client端Cluster, Directory, Router, LoadBalance等概念:
	![Client Cluster概念](attachment/img/cluster-directory-route-loadbalance.png)
	
		- Cluster对上层透明, 将多个Invoker伪装成一个Invoker供Client调用
		- Directory即为动态的Invoker集合. 里面的元素会动态变化, 比如注册中心服务的推送等
		- Router负责筛选出符合路由规则的Invoker子集
		- LoadBalance做负载均衡, 负责从路由子集挑选出单独的一个Invoker
		- Invoker可看做是对提供服务的抽象, 封装了服务的暴露信息, 负责服务的调用

- 获取到注册中心连接后,调用RegistryProtocol.refer()方法,转换为对RedisRegistry.doSubscribe()方法调用. 此方法先启动通知器Notifier用于接收监听服务变化的消息, 来变更引用Invoker; 另外, 从注册中心查询目前可用的服务提供者, 找到后, 先保存在本地缓存文件(dubbo.registry.file配置的文件), 再创建对这些服务引用的Invoker Map集合. 创建对服务引用的Invoker是调用DubboProtocol.refer()方法

- 判断是否为共享连接(reference的connnections有没有配置. 共享连接指的是每个服务一个连接, 对此服务请求共享), 并创建传输层对象(HeaderExchanger, ExchangeClient)

- 创建交换层对象(NettyTransporter, NettyClient), 交换层对象创建在传输层对象创建之前. NettyClient中的Handler及其触发顺序和Server流程中的ChannelHandler(注意, 不是Netty的ChannelHandler)一致. 这里不再赘述. 

- 默认情况下, 调用NettyClient.doOpen()方法,以Netty NIO方式建立与服务的连接通道. 设定编解码器及Netty的ChannelHandler

- 连接通道即可用抽象的Invoker表示. 建立完成后, 默认以JavassistProxyFactory来创建接口代理. 这样对接口方法的调用就转换为对接口代理对象的调用. 接口代理对象在通过Invoker实现对远程服务方法的调用. 

## 备注
**流程图如看不清楚可git clone 到本地,通过astah uml软件打开.**