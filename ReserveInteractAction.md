# ReserveInteractAction
该类为 **游戏元素：储备仓** 互动行为控制类，应挂载至`Reserve/Interact/ReserveInteractCollider`。
## Properties
* **private** `OwnController`
  * ReserveController实例
* **private** `BodyCollisions`
  * Collider2D列表，记录在InteractArea内的碰撞器对象
* **private** `interactController`
  * InteractController实例
* **private** `_addEnergyByCycle`
  * 每周期回复能量值
* **private** `_cycle`
  * 回复周期
* **private** `_interactAreaRadius`
  * 互动半径
* `InteractAreaRadius`
  * _interactAreaRadius接口
* `AddEnergyByCycle`
  * _addEnergyByCycle接口
* `Cycle`
  * _cycle接口
## Methods
* `AddPlayerEnergy()`
  * 恢复能量。