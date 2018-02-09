# TurretInteractAction
该类为防御塔行为控制类， 应挂载于`Turret/Interact/TurretInteractCollider`。
## Properties
* `Bullet`
  * 子弹资源对象
* `Targets`
  * 处在攻击范围内的碰撞器对象列表
* `OwnController`
  * TurretController实例
* `interactController`
  * InteractController实例
* **private** `_firingRate`
  * 攻击速度
* **private** `_damage`
  * 伤害
* **private**`_bulletSpeed`
  * 子弹速度
* **private**`_interactAreaRadius`
  * 攻击半径
* `InteractAreaRadius`
  * _interactAreaRadius接口
* `BulletSpeed`
  * _bulletSpeed接口
* `Damage`
  * _damage接口
* `FiringRate`
  * _firingRate接口
## Methods
* **private** void Shoot() 
  * 攻击