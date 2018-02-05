# HingeProducingResourceController
该类为 **枢纽** 资源生产控制类，应挂载于 `Hinge/Canvas/ResourceTips`。
## Properties
* **private** `animator`
  * Tip动画控制器类
* **private** `ResourceValueUI`
  * UI提示对象
* **private** `_resourceBySecond`
  * 每秒生产资源数
* `ResourceBySecond`
  * 资源生产速度属性接口
## Methods
* `AddResource()`
  * 添加资源到资源系统。