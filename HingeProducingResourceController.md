# HingeProducingResourceController
该类为 **枢纽** 资源生产控制类，应挂载于 `Hinge/Canvas/ResourceTips`。
## Properties
* **private** `animator`
  * Tip动画控制器类
* **private** `ResourceValueUI`
  * UI提示对象
* **private** `_resourceByCycle`
  * 每周期生产资源数
* **private** `ProducingClip`
  * 动画片段对象
* **private** `_cycle`
  * 生产周期
* `ResourceByCycle`
  * _resourceByCycle属性接口
* `Cycle`
  * _cycle属性接口
## Methods
* `AddResource()`
  * 添加资源到资源系统。