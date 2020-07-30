- 时间：2020-8-1
- 类别：地形生成
- 类：net.minecraft.world.chunk.Chunk

------

## 简介

Chunk是World生成的最小单位，一个World由无数个Chunk组成，而一个Chunk由16个Section垂直排列而成，而一个Section由16×16×16个Block组成。

Chunk.java类是定义Chunk的类。

## 属性

Chunk.java类有以下属性：

```java
public static final ExtendedBlockStorage NULL_BLOCK_STORAGE = null;
private final ExtendedBlockStorage[] storageArrays;
private final byte[] blockBiomeArray;
private final int[] precipitationHeightMap;
private final boolean[] updateSkylightColumns;
private boolean loaded;
private final World world;
private final int[] heightMap;
public final int x;
public final int z;
private boolean isGapLightingUpdated;
private final Map<BlockPos, TileEntity> tileEntities;
private final ClassInheritanceMultiMap<Entity>[] entityLists;
private boolean isTerrainPopulated;
private boolean isLightPopulated;
private boolean ticked;
private boolean dirty;
private boolean hasEntities;
private long lastSaveTime;
private int heightMapMinimum;
private long inhabitedTime;
private int queuedLightChecks;
private final ConcurrentLinkedQueue<BlockPos> tileEntityPosQueue;
public boolean unloadQueued;
```

我们一个个来看，在看某一个类时候，按照我们的阅读原则，我们应当关系一个属性的两个东西：

- 对象所属的父类
- 属性的数据结构

具体的细节请看[阅读源码八原则](./阅读源码八原则#先看属性后看方法)。

- NULL_BLOCK_STORAGE
  - 父类：ExtendedBlockStorage，这个父类是描述一个Section的类
  - 数据结构：普通变量
  - 含义：是一个空Section，注意，不是充满空气的Section，而是没有保存的Section，也就是Section对象是空的
  - 用途：通过判断一个Section对象与它是否相等来判断它是不是空Section
- storageArrays
  - 父类：ExtendedBlockStorage，这个父类是描述一个Section的类
  - 数据结构：16长度的一维数组
  - 含义：储存本Chunk中所有16个Section的数组
  - 用途：保存一个Chunk的所有Block
- blockBiomeArray
  - 父类：byte
  - 数据结构：256长度的一维数组
  - 含义：本Chunk中保存的256（16×16）列所属的生物群系id
  - 用途：保存一个Chunk的所有生物群系id
- precipitationHeightMap
  - 父类：int
  - 数据结构：256长度的一维数组
  - 含义：本Chunk中保存的256（16×16）列中的降水高度数据，下雨时雨滴会在这个高度停下并在这个高度的下表面产生蓝色的粒子特效
  - 用途：指导降水粒子停止运动，指导降水碰撞粒子特效的产生
- updateSkylightColumns
  - 父类：boolean
  - 数据结构：256长度的一维数组
  - 含义：本Chunk中保存的256（16×16）列是否要更新天光（全局光照）的标志位
  - 用途：指导OpenGL更新Chunk列的天光渲染
- loaded
  - 父类：boolean
  - 数据结构：普通变量
  - 含义：标识本Chunk是否被加载的标志位，为了运行效率，Minecraft并不会同时加载地图中所有的Chunk
  - 用途：指导OpenGL在适当的时候加载Chunk
- world
  - 父类：World
  - 数据结构：普通变量
  - 含义：标识本Chunk所在的世界，世界有很多，有Overworld（主世界），end（末地）
  - 用途：从主世界获得一些光照数据，执行一些渲染动作之类的
- heightMap
  - 父类：int
  - 数据结构：256长度的一维数组
  - 含义：本Chunk中保存的256（16×16）列的高度，也就是最高的非空气方块的y坐标
  - 用途：涉及一些光线的计算、降水高度的判定
- x
  - 父类：int
  - 数据结构：普通变量
  - 含义：本Chunk在所处世界的x坐标
  - 用途：用于定位一个Chunk
- y
  - 父类：int
  - 数据结构：普通变量
  - 含义：本Chunk在所处世界的y坐标
  - 用途：用于定位一个Chunk
- isGapLightingUpdated
  - 父类：boolean
  - 数据结构：普通变量
  - 含义：暂时不清楚
  - 用途：暂时不清楚
- tileEntities
  - 父类：<BlockPos, TileEntity>
  - 数据结构：Map<BlockPos, TileEntity>
  - 含义：平铺实体，比如说宝箱
  - 用途：储存Chunk中的平铺实体
- entityLists
  - 父类：Entity
  - 数据结构：16长度的ClassInheritanceMultiMap数组
  - 含义：实体列表，比如说一些mob（怪物）
  - 用途：储存Chunk中的实体
- isTerrainPopulated
  - 父类：boolean
  - 数据结构：普通变量
  - 含义：暂时不清楚
  - 用途：暂时不清楚
- isLightPopulated
  - 父类：boolean
  - 数据结构：普通变量
  - 含义：暂时不清楚
  - 用途：暂时不清楚
- ticked
  - 父类：boolean
  - 数据结构：普通变量
  - 含义：暂时不清楚
  - 用途：暂时不清楚
- dirty
  - 父类：Boolean
  - 数据结构：普通变量
  - 含义：Chunk是否是脏的，是否需要更新
  - 用途：指导OpenGL对Chunk进行更新
- hasEntities
  - 父类：boolean
  - 数据结构：普通变量
  - 含义：标识本Chunk中是否有实体
  - 用途：决定是否要在每一个ticked中保存
- lastSaveTime
  - 父类：long
  - 数据结构：普通变量
  - 含义：保存本Chunk上一次保存的时间，保存世界是以游戏内的时间为标准的
  - 用途：当判断是否需要保存时，需要作为判断依据
- heightMapMinimum
  - 父类：Integer
  - 数据结构：普通变量
  - 含义：heightMap保存的256列的高度数据中，最低的值
  - 用途：在World类中的getChunksLowestHorizon函数中被调用，用于获取阳光直接到达的块的最低高度，或许与太阳落山/升起时的光线计算有关
- inhabitedTime
  - 父类：Long
  - 数据结构：普通变量
  - 含义：有人居住的时间，本质上是玩家在这个Chunk停留的ticked数
  - 用途：可能决定了怪生成的概率之类的东西
- queuedLightChecks;
  - 父类：Integer
  - 数据结构：普通变量
  - 含义：当前游戏循环中需要检查光线的方块的数量
  - 用途：用于更快地更新Chunk方块，具体的过程暂时未知
- tileEntityPosQueue;
  - 父类：BlockPos
  - 数据结构：ConcurrentLinkedQueue
  - 含义：以Queue方式创建实体时，排队等待的实体
  - 用途：保存本Chunk中要被创建的实体
- unloadQueued
  - 父类：Boolean
  - 数据结构：普通变量
  - 含义：标识本Chunk是否在卸载队列中
  - 用途：卸载Chunk时作为判断依据

## 方法

### get

