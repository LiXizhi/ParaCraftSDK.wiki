## 导入FBX模型
FBX是autodesk公司的通用模型文件，FBX可以直接导入Paracraft。

### 导出选项
在Maya或3dsmax中选择导出..., 请注意如下导出选项：
> * 建模时注意：单位为`米`，面向`X轴`正方向.1米对应一个方格大小。 太大会导致模型不显示。
> * 导出时请选择`Up-axis`为Y轴（Y轴朝上）
> * 请使用`FBX 2014/2015`的版本。一般需要3dsmax, maya 2015, 2016的版本
> * 如果你希望FBX中内置贴图文件，请选择`Embed Media`. 否则贴图必须放在同目录下
> * 文件扩展名需要小写：`boy.fbx`, 不是boy.FBX
> * 每个顶点最多受到4个骨骼的影响， 超出4个权重较小的会被忽略
> * 你可以`Export Selected`, 有权重的骨骼会自动导出，但是要记得选择那些没有权重的骨骼，例如`att_lefthand`
> * 在引擎中显示的模型可能左右与Max,Maya中是反的. 

### 多动作
#### 方案1：无需其它文件
* 所有动作在同一个文件中：并且人物所有动作时长都小于10秒
* [10*n, 10*n+1] 秒之间的动作代表id=n的动作。 注意动作结束的时间为10秒区间中的最后一个关键帧。

####方案2：需要同名的XML文件
* 所有动作在同一个文件中：对动作时长没有限制
* 需要一个同名的XML文件。例如boy.fbx和boy.xml. 

boy.xml文件格式如下

```
<?xml version="1.0" encoding="utf-8"?>
<anims neck_yaw_axis="x" neck_pitch_axis="-z">
  <anim name="standing" id="0" starttick="0" endtick="40"  looptype="0"/>
  <anim name="walk" id="4" speed="3.1" starttick="50" endtick="74"  looptype="0"/>
  <anim name="run" id="5" speed="5" starttick="80" endtick="100"  looptype="0"/>
  <anim name="back" id="6" starttick="110" endtick="120"  looptype="0"/>
</anims>
```
* anims@neck_yaw_axis: 默认的头部左右转动轴。如果没有此参数将禁止头部转动。 例如"x","y","z","-z"等。
* anims@neck_pitch_axis: 默认的头部上下转动轴。如果没有此参数将禁止头部转动。 例如"x","y","z","-z"等。
* anim@name: 表示动画名字，只是方便用户看到
* anim@id: id 是内部动作ID， 请参考[内部动作ID列表](#内部动作id列表)。0表示待机， 4是走， 5是跑
* anim@starttick， endtick: 动作区间。单位是帧tick.
* anim@speed: 人物行走速度。单位m/s. 默认速度一般是4m/s. 
* anim@looptype: 循环类型. 0 循环， 1 不循环

### 骨骼
为了让同一个项目产品中的的动画可以尽量通用，我们建议所有的人物初始绑定姿势(Initial Bone Pose)是一样的。 我们建议使用著名的Da Vinci 达芬奇姿势作为初始绑定姿势。

> 友情提示：请注意人物大小，朝向和姿势. 

如果骨骼后缀名称为：
* _b 	面向摄影机
* _u 	面向摄影机,但朝上的坐标轴固定 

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

### 内部动作ID列表
下面动作ID，引擎内部的自动机会自动切换。 ID<1000的动作为内部动作， 大与1000为外部动作。
```
0 	STAND 站立姿势
1 	DEATH 死亡
4 	WALK 向前走
5 	RUN 向前跑
13 	WALKBACKWARDS 向后走
37 	JUMPSTART 向上跳的起始动作
38 	JUMP 跳动中，在空中的动作
39 	JUMPEND 落地的动作
41 	SWIMIDLE 游泳（水中）的待机
42 	SWIM 向前游动
43 	SWIMLEFT向左游动
44 	SWIMRIGHT向右游动
45 	SWIMBACKWARDS 向后移动
91 	MOUNT 缺省的坐骑
153 	CUSTOM0 附加待机动作，会随机插入到0号待机动作中
154 	CUSTOM1 附加待机动作
155 	CUSTOM2 附加待机动作
156 	CUSTOM3 附加待机动作 
```

### 材质
* 所有材质使用的贴图长宽必须是2的n次方
* 如果材质名字以`_r`或`_r[0-9]`结束，则为可置换贴图。可置换贴图可通过程序动态替换所在ID的贴图

**材质名称规范**
* _r[0-9] 	可置换贴图, 如果只有一个用r, r和_r2语义是一样的
* _b 	关闭材质的Alpha Testing
* _a 	关闭物理碰撞
* _t 	关闭Z-write, 他会从远到近的渲染透明的物体。 尽量少用, 影响性能。
* _l 	强制本地渲染, 即使材质使用了_t等透明参数， 面片组也不会被从远到近的排序渲染。 但是在模型内部会排序。使用_t_l，不会造成性能影响。一些贴近地面或模型的透明面，可以使用它， 例如地表附近的特效， 人物的眼镜等。
* _u 	关闭材质的光照
* _d 	叠加贴图的颜色
* _c 	永远面向摄影机的材质. 只对静态模型有效, 动态模型用骨骼. 材质的模型的几何中心为旋转原点. 如果有多个面，请用不同的材质命名, 例如mat0_c, mat1_c,mat2_c 注意: 模型必须朝向某个方向y
* _y 	永远面向摄影机, 但朝上轴固定的材质. 只对静态模型有效, 动态模型用骨骼. 材质的模型的几何中心为旋转原点. 如果有多个面，请用不同的材质命名, 例如mat0_y, mat1_y,mat2_y
* 镜面反射 	选择Reflection Map, 类型是Ray Tracing. 目前只能是水平面。慎用，尽量只在Portal内景中用，影响性能的。
* 光照贴图 	选择Reflection Map, 指定Bitmap贴图为Lightmap. 单个模型, 必须全部使用Light map

**常用组合**

* _b_a_t_u_d 	透明的有叠加效果的魔法效果。 例子 model/test/material/*.*
* _b_a_t_u_d_c 	夜晚点光源的效果. 面向摄影机, 例子 model/test/material/*.*
* _a009 	序列帧动画, 例子 fire_a001.tga, ..., fire_a009.tga, 指定最后一张。
* _fps10_a009 	序列帧动画, 用每秒10帧来播放, 指定最后一张。
* 贴图名字是*_pg2.png 	比如桥的围栏呀，火焰山的路两侧的透明面， 都可以用pg2(physics group 2). 这样人物会被挡住，但是摄影机不会， 主要是不影响鼠标的点击。 

#### DDS贴图
手动导出dds格式贴图需要注意以下几点：

* DXT通道的选择，DXT是针对贴图的透明通道进行压缩，不同的压缩方式会得到不同的通道效果和贴图大小。
 * DXT1 RGB (No Alpha) 没有透明通道
 * DXT1 ARGB (1 bit Alpha) 产生的透明通道为黑白两种颜色，通道锐利，可用于树木花草等不需要半透明效果的材质。
 * DXT3 ARGB (Explicit Alpha) 1:4 使用了4Bit Alpha，可很好地用于alpha通道锐利、对比强烈的需要半透明和镂空材质。
 * DXT5 ARGB (Interpolated Alpha) 1:4 使用了线形插值的4Bit Alpha，特别适合Alpha通道柔和的材质，比如高光掩码材质。 
 * MIP Map的选择，MIP Map是根据摄影机的距离来调用不同尺寸大小的贴图以产生柔和的视觉效果。MIP Map一般生成为9张从大到小的贴图，有MIP Map和没有MIP Map的贴图效果对比如下，左边是没有MIP Map的地表贴图右边是有MIP Map的地表贴图。 

### 物理
物理 为需要产生阻挡的面，一般小花小草类植物和体积特别小的物品均不需要物理，材质后跟_a即可。比较复杂的多边行则需要简化用来阻挡的面，因为默认情况多边形就是引擎中产生物理的面。首先将需要简化物理面的材质名后加上_a,然后手动创建新的简化过的多边形即可，不需要赋予任何材质和命名。对于人物角色不可能到达的位置则可以直接去掉物理，因为一般是用来阻挡角色的。一般情况下多边形结构越复杂越密集的地方简化程度越大。

如果为一个有内外的墙加物理，内外之间要有至少几个厘米的厚度，避免物理计算时可能会有问题。

#### aabb包围盒
Axis Aligned Bounding Box(aabb) 是一个能够近似代表人物的Box区域, 可以通过建立一个Box模型并将其命名为aabb指定。 这个区域被引擎用来做渲染优化，人物高度, 物理检测等用途。如果没有指定，则是网格没有绑定前的包围盒。 

给多边形命名为aabb即可，一般为长方体(box)。 包围盒可以控制物体离摄影机多远后不被显示和控制自身被点选的区域。
* 物体过于庞大，需要手动建立相对较小的包围盒。
* 粒子等部分特殊物体默认生成包围盒过小或者没有，需要手动建立包围盒。 


