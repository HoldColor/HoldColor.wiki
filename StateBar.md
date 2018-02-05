# StateBar
该类为各类游戏元素的状态条控制基类， 应挂在至`[prefab]StateBar`
## Properties
* **private** `HealthBar`
  * 血条UI对象
* **private** `EnergyBar`
  * 能量条UI对象
* **private** `HealthInfo`
  * 血量UI提示对象
* **private** `EnergyInfo`
  * 能量值UI提示对象
* **private** `_CurrentHealth`
  * 当前血量
* **private** `_CurrentEnergy`
  * 当前能量值
* **private** `_TotalHealth`
  * 总血量
* **private** `_TotalEnergy`
  * 总能量值
* `CurrentHealth`, `CurrentEnergy`, `TotalHealth`, `TotalEnergy`
  * 各类属性接口
## Methods
* `RefreshHealthInfo()`
  * 刷新血量信息
* `RefreshEnergyInfo()`
  * 刷新能量信息
* `RestoreHealth (int value)`
  * 回复value点生命
* `ConsumeHealth (int value)`
  * 消耗value点生命
* `RestoreEnergy (int value)`
  * 回复value点能量
* `ConsumeEnergy (int value)`
  * 消耗value点能量