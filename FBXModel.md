## 导入FBX模型
FBX是autodesk公司的通用模型文件，FBX可以直接导入Paracraft。

### 导出选项
在Maya或3dsmax中选择导出..., 请注意如下导出选项：
> * 建模时注意：单位为`米`，面向`X轴`正方向，
> * 导出时请选择`Up-axis`为Y轴（Y轴朝上）
> * 请使用`FBX 2014/2015`的版本。一般需要3dsmax, maya 2015, 2016的版本
> * 如果你希望FBX中内置贴图文件，请选择`Embed Media`. 否则贴图必须放在同目录下
> * 文件扩展名需要小写：`boy.fbx`, 不是boy.FBX

### 关于插件点
手持装备等需要插件点。插件点是一些特殊命名的骨骼。一般你可以创建一个BOX对象，改名字后，连接到对应的骨骼上。 
 * att_lefthand: 左手
 * att_righthand: 右手
 * att_head: 头部，帽子
 * att_text: 文字，人物名字
 * att_ground: 地面，地面光环之类
 * att_leftshoulder: 左肩
 * att_rightshoulder: 右肩
 * att_boots: 靴子，一些汽车喷气，云彩之类的效果
 * att_neck: 脖子
 * att_mouth: 嘴
 * att_face or att_overhead: 面部，额头
 * att_leftear: 左耳
 * att_rightear: 右耳
 * att_back: 背部，书包，翅膀之类的
 * att_waist: 腰部
 * att_mount or att_shield: 默认坐骑点
 * att_mount[0-f]: att_mount0, att_mountf0, etc. 座位，车辆的化可以有最多256个座位。

### 多动作
#### 方案1：无需其它文件
* 所有动作在同一个文件中：并且人物所有动作时长都小于10秒
* [10*n, 10*n+1] 秒之间的动作代表id=n的动作。 注意动作结束的时间为10秒区间中的最后一个关键帧。

####方案2：需要同名的XML文件
* 所有动作在同一个文件中：对动作时长没有限制
* 需要一个同名的XML文件。例如boy.fbx和boy.xml. 

boy.xml个格式如下

```
<?xml version="1.0" encoding="utf-8"?>
<anims>
  <anim name="standing" id="0" starttick="0" endtick="40"  looptype="0"/>
  <anim name="walk" id="4" speed="3.1" starttick="50" endtick="74"  looptype="0"/>
  <anim name="run" id="5" speed="5" starttick="80" endtick="100"  looptype="0"/>
  <anim name="back" id="6" starttick="110" endtick="120"  looptype="0"/>
</anims>
```
* name: 表示动画名字，只是方便用户看到
* id: id 是内部动作ID， 请参考内部动作ID。0表示待机， 4是走， 5是跑
* starttick， endtick: 动作区间。单位是帧tick.
* speed: 人物行走速度。单位m/s. 默认速度一般是4m/s. 
* looptype: 循环类型. 0 循环， 1 不循环

