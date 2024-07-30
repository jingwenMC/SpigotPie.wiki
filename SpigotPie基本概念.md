## 简介
想要使用好 SpigotPie，了解它的相关用法便是至关重要的一部分。这里，我们将了解 SpigotPie 的基本注解的含义以及相关用途。

### 1. PieComponent
PieComponent 类似于 Spring Boot 的 Component，用于将一个类转化为一个 “实例”，或者，一个固定不变的对象。  
通过这样，便可将 “一切” 都视为对象，从而进行更加高级的操作（比如注入接口等等）  
通过给一个类加上 [@PieComponent](https://github.com/jingwenMC/SpigotPie/blob/master/src/main/java/top/jingwenmc/spigotpie/common/instance/PieComponent.java) 注解，便可以将一个类定义为一个存储于 SpigotPie 的对象，并由 SpigotPie 进行统一管理。  
SpigotPie 在启动时会自动扫描所有的类，并对需要进行管理的类进行识别，并自动按照默认构造器创建对象。  
当需要使用某个对象的时候，只需要按照相应的规则指定名称，并打上 Wire 注解，或者直接从 ObjectManager 提取即可。（参见Wire篇）  
#### PieComponent注解的基本组成：  
|类型|名称|默认值|说明|
|--|--|--|--|
|[Platform](https://github.com/jingwenMC/SpigotPie/blob/master/src/main/java/top/jingwenmc/spigotpie/common/instance/Platform.java)|platform|Platform.BOTH|SpigotPie生效的平台，如果加载的平台和指定相同，则会进行载入，否则不会进行载入，插件主类的PieComponent注解不受此影响|
|String|name|空字符串（识别为Class名称，不区分大小写）|PieComponent的名称，用于@Wire的识别定义的变量名来进行匹配，请确保对于同一类型（包括实现的接口），该名称唯一|

### 2. Wire
当你已经使用 [@PieComponent](https://github.com/jingwenMC/SpigotPie/blob/master/src/main/java/top/jingwenmc/spigotpie/common/instance/PieComponent.java) 成功创建一个 “实例” 后，在你想要引用这个 “实例” 的类中，定义一个全局变量，并打上 [@Wire](https://github.com/jingwenMC/SpigotPie/blob/master/src/main/java/top/jingwenmc/spigotpie/common/instance/Wire.java) 即可进行引用。
注意：这个变量必须为 “非 final” 关键字强调。

### 示例类
https://github.com/jingwenMC/PieExample/blob/master/src/main/java/top/jingwenmc/pieexample/PieExample.java  
https://github.com/jingwenMC/PieExample/blob/master/src/main/java/top/jingwenmc/pieexample/ConfigTest.java  
https://github.com/jingwenMC/PieExample/blob/master/src/main/java/top/jingwenmc/pieexample/CommandTest.java  
https://github.com/jingwenMC/PieExample/blob/master/src/main/java/top/jingwenmc/pieexample/ListenerTest.java  