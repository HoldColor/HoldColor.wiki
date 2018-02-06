# PlayerController
该类为 **指挥** 游戏元素的各类属性集合，将暴露Player的多种属性。
应挂挂载到`PlayerController`上
## Properties
* `GameBody`    
  * **指挥** 的本体渲染对象
* `Path`   
  * **指挥** 的移动路径对象
* `Interact`    
  * **指挥** 的 **互动范围** 对象
* `Info`    
  * **指挥** 的信息面板对象
* **private** `_health`
  * **player** 的生命值
* ** private** `_energy`
  * **player** 的能量值
* **private** `_camp`
  * 阵营
* `Camp`
  * `_camp`属性接口
* **private** `_interactRadius`
  * **互动范围** 的半径
## Methods