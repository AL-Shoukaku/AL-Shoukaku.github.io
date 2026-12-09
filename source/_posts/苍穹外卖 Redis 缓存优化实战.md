---
title: 苍穹外卖 Redis 缓存优化实战
date: 2026-12-09 16:50:00
tags:
  - 苍穹外卖
  - Java
  - Redis
  - 缓存优化
categories:
  - 苍穹外卖二次开发
description: 这篇文章记录了我对苍穹外卖 Redis 缓存的优化过程。
---
# 苍穹外卖 Redis 缓存优化实战

苍穹外卖是经典的后端学习项目，里面用到了 Redis 缓存菜品等信息。整体的缓存设计比较基础，且存在一些问题。本篇文章将介绍我对项目中的缓存进行优化的过程。

## 原版的缓存策略与问题

### 都在哪里用到了缓存？

#### 商家营业状态

用户端和管理端都会显示店铺的营业状态。该状态以数字形式存储在 Redis 中，0 表示打烊，1 表示营业。

两端都直接从 Redis 查询营业状态。管理端修改状态时，也会更新 Redis 中的值。

#### 用户根据分类查询菜品

用户在点餐页面**按分类查询菜品**。点击分类后，前端将分类 ID 传给后端。后端查询该分类下的菜品及每道菜的口味，再封装成 `DishVO` 列表返回。

原版用 `RedisTemplate` 手动缓存 `DishVO` 列表，**缓存 key 由 `dish_` 和分类 ID 拼接而成**。

当商家修改菜品信息后，会在对应的方法中清空 Redis 中的菜品缓存。

```java
// DishServiceImpl.java
/**
 * 根据分类 ID 查询在售菜品列表及对应的口味信息
 */
@Override
public List<DishVO> listWithFlavorByCategoryId(Long categoryId) {
    // 首先查询是否在缓存中有数据
    String key = "dish_" + categoryId;
    List<DishVO> dishVOList = (List<DishVO>) redisTemplate.opsForValue().get(key);
    if (dishVOList != null && !dishVOList.isEmpty()) {
        // 缓存命中，直接返回缓存中的数据
        return dishVOList;
    }
    // 缓存未命中，查询数据库并将结果存入缓存
    dishVOList = new ArrayList<>();
    List<Dish> dishList = dishMapper.queryWithCategoryId(categoryId);
    for (Dish d : dishList) {
        DishVO dishVO = new DishVO();
        BeanUtils.copyProperties(d,dishVO);
        // 根据菜品 ID 查询对应的口味
        List<DishFlavor> flavors = dishFlavorMapper.getByDishId(d.getId());
        dishVO.setFlavors(flavors);
        dishVOList.add(dishVO);
    }
    redisTemplate.opsForValue().set(key,dishVOList);
    return dishVOList;
}
```

#### 用户根据分类查询套餐

用户端也按分类 ID 查询套餐，这部分缓存通过 Spring 的 `@Cacheable` 注解实现。

```java
// user/SetmealController.java
@GetMapping("/list")
@Operation(summary = "根据分类id查询套餐")
@Cacheable(cacheNames = "setmealCache", key = "#categoryId")    //key: setmealCache::categoryId
public Result<List<Setmeal>> list(Long categoryId) {
    Setmeal setmeal = new Setmeal();
    setmeal.setCategoryId(categoryId);
    setmeal.setStatus(StatusConstant.ENABLE);

    List<Setmeal> list = setmealService.list(setmeal);
    return Result.success(list);
}
```

商家修改套餐信息时，会通过 `@CacheEvict` 注解清理相关缓存。

```java
// admin/SetmealController.java
@PutMapping
@Operation(summary = "修改套餐信息")
@Caching(evict = {
        @CacheEvict(cacheNames = "setmealCache", allEntries = true),
        @CacheEvict(cacheNames = "setmealDishCache", key = "#setmealDTO.id")
})
public Result update(@RequestBody SetmealDTO setmealDTO) {
    log.info("修改套餐信息，参数为{}", setmealDTO);
    setmealService.updateWithDishes(setmealDTO);
    return Result.success();
}
```

#### 用户点击套餐查看菜品信息

用户点击套餐后，后端按套餐 ID 查询对应的菜品，并返回 `DishItemVO` 列表。这部分同样使用 Spring Cache。

### 有什么问题？

#### 营业状态没有持久化存储

营业状态只存储在 Redis 中。商家首次设置营业状态前，两端都**查不到该状态**。

即使商家已经设置了营业状态，对应的 key 也可能**被 Redis 淘汰**，导致用户端查不到营业状态，造成损失。

#### 没有缓存穿透保护

缓存命中时直接返回数据，未命中时查询数据库并回填缓存。

如果反复请求一个不存在的 ID，**每次请求都会访问数据库**，导致缓存穿透。

#### 缓存没有设置过期时间

当前使用的是**永久缓存**，会增加内存占用。如果商家修改数据后遗漏了缓存更新，旧缓存也无法依靠过期时间自动清理。

#### 没有缓存击穿保护

设置过期时间后，还要考虑缓存击穿。当前缓存未命中时会直接查库。同一个 key 过期时，如果恰好有大量请求进来，就会给数据库带来很大压力。

#### 没有对 value 设置序列化器

`RedisConfiguration.java` 只为 key 配置了字符串序列化器。value 使用默认的 JDK 序列化器，以**二进制数据**的形式存入 Redis，无法直接查看其内容。

#### 事务内删缓存

更新数据库时，一般采用**先改库再删缓存**的策略。删除缓存比更新数据库快，先改库可以缩短两边数据不一致的时间，降低并发风险。

原版更新菜品时会调用 `clearCache` 方法删除缓存。我补上了同步更新购物车的逻辑，并给更新菜品的方法加上了 `@Transactional` 注解。

`clearCache` 仍在事务内调用，缓存会在数据库事务提交前被删除，效果相当于**先删缓存再改库**。即使事务最终回滚，缓存也可能已经被删除。

```java
@Override
@Transactional
public void startOrStop(Integer status, Long id) {
    Dish dish = new Dish();
    dish.setId(id);
    dish.setStatus(status);
    dishMapper.update(dish);
    if (StatusConstant.DISABLE.equals(status)) {
        // 如果是停售，则需要删除购物车中对应的菜品
        updateShoppingCart(id);
    }
    clearCache("dish_*");
}
```

## 缓存优化方向的分析

### 新增店铺状态表

为一个状态单独建表有点“杀鸡用牛刀”，但开销并不大。即使 Redis 中的营业状态丢失，也能**从数据库恢复营业状态**。

### 新增分类缓存

分类列表是点餐页面上的公共数据，**访问频繁、变更较少**，适合用 Redis 缓存。

订单、地址和购物车等数据属于单个用户，访问频率也不高，因此这次不为它们添加缓存。

### 建立专门用于缓存的 Redis 工具类

营业状态、菜品和套餐的缓存逻辑相似。如果每处都单独设置过期时间并加上防止缓存击穿的互斥锁，会产生大量重复代码。

因此，我实现了一个 `CacheClient` 工具类，统一封装缓存读写、过期时间设置和互斥锁等逻辑。

### 将删除缓存移到事务提交后

要在事务提交后删除缓存，一种做法是将更新数据库的逻辑提取到单独的事务方法中，等该方法执行完毕后再删除缓存。

同一个类中的方法直接调用事务方法时会绕过 Spring 代理，导致 `@Transactional` 失效，因此需要通过代理对象调用事务方法。

### 其他

这次优化也顺手把 Redis 的 key 前缀集中到一个常量类中，方便统一管理。

## 关键技术决策

### 将 RedisTemplate 和 Spring Cache 统一为 StringRedisTemplate

原版使用的 `RedisTemplate` 没有为 value 单独配置序列化器。如果选用会写入 Java 对象类型信息的序列化器，Redis 的内存占用会增加，非 Java 客户端读取这些数据也不方便（虽然本项目没有这类客户端）。

我们要缓存的对象（例如 `List<DishVO>`）类型已知，适合手动序列化为 JSON，再通过 `StringRedisTemplate` 操作 Redis。

为了防止缓存击穿，我打算用互斥锁来保护缓存重建。原有的 `@Cacheable` 注解提供了 `sync` 属性，但仅靠单个 JVM 实例内的同步无法协调多个服务实例。

苍穹外卖虽然采用单体部署，Redis 的缓存配置仍然值得留意。我在和 AI 讨论时了解到，Spring Boot 默认使用 `non-locking writer`，这时 `sync` 属性无法提供 Redis 端的加锁保护。

即使手动配置为 `locking writer`，锁的粒度也是整个缓存区域，同一区域里的不同 key 会共用一把锁。

基于这些考虑，我选择**统一使用 `StringRedisTemplate`** 操作 Redis，并手动实现对象与 JSON 的转换及缓存逻辑。

### 使用互斥锁防止缓存击穿

我选择用互斥锁防止缓存击穿。逻辑过期更适合重建成本较高的场景，下面先测一下本项目的缓存重建耗时。

我让 AI 帮我写了一个基准测试，在本地开发库准备临时测试数据，每个分类下有 50 个菜品（实际场景中大概率不会超过这个数）。每轮先删除缓存 key，再发起查询，最后统计耗时。

```bash
==================== dish 缓存重建基准结果 ====================
数据规模: 50 个菜品/分类(每个 1 条口味), 重建/命中各 30 轮, 并发 20 线程
环境: 本地开发库(基准行 ID≥900000), Redis 15 号库, 服务层直调(不含 HTTP 开销)

重建(每次先删 key):   mean=35.79ms  p50=31.67ms  p95=77.72ms  max=78.73ms
  实际打库: 51 条/次 ×30 轮 [DishFlavorMapper.getByDishId×1500, DishMapper.queryWithCategoryId×30]
命中(不删 key):       mean=3.48ms  p50=2.75ms  p95=6.89ms  max=17.76ms
  实际打库: 0 条
重建净成本(重建p50-命中p50): 28.92ms   (N+1 查询: 1 条分类菜品 + 50 条口味)

并发冷启动(20 线程同时未命中):
  最快=126.98ms  p50=128.86ms  最慢=138.47ms  全部完成总耗时=145.04ms
  实际打库: 1020 条 [DishFlavorMapper.getByDishId×1000, DishMapper.queryWithCategoryId×20]
==================================================================
```

单次缓存重建**平均耗时 35.79 ms**。在这样的重建成本下，我倾向于用互斥锁协调并发重建，保持实现简单。

并发冷启动时，原版的数据库查询次数和耗时都明显增加。加上缓存击穿保护后，预计这两项指标都会下降。

## 实现过程

### 实现 `CacheClient` 工具类

后续的缓存优化都依赖 `CacheClient`，所以先实现这个工具类。

`CacheClient` 提供三种常用操作。

- 传入 key 和 value，写入缓存。
- 传入 key，查询对应的缓存值。
- 按单个 key 或按前缀删除缓存。

这个类通过 `StringRedisTemplate` **读写 Redis**，用 `ObjectMapper` **在对象和 JSON 之间转换**，并用 `RedissonClient` **获取分布式锁**。

写入缓存时，先用 `ObjectMapper` 将对象序列化为 JSON 字符串，再通过 `StringRedisTemplate` 写入 Redis。过期时间**在基准值上下 10% 的范围内随机取值**，避免大量缓存同时过期。

`ObjectMapper` 的 `writeValueAsString` 和 `readValue` 都可能抛出异常。我分别用 `serialize` 和 `deSerialize` 封装序列化、反序列化及异常处理。

```java
/**
 * 设置带有过期时间的缓存，时间单位为秒，带有 10% 的上下浮动，避免缓存雪崩
 * @param key            缓存的键
 * @param object         缓存的对象
 * @param time           缓存的过期时间，单位为秒
 */
public void set(String key, Object object, long time) {
    String value = serialize(object);
    long maxTime = (long) (time * 1.1); // 上浮 10%
    long minTime = (long) (time * 0.9); // 下浮 10%
    long ttl = (long) (Math.random() * (maxTime - minTime) + minTime); // 随机过期时间
    stringRedisTemplate.opsForValue().set(key, value, ttl, TimeUnit.SECONDS);
}

/**
 * 将对象序列化为 JSON 字符串，封装 try-catch
 * @param object    要序列化的对象
 * @return          序列化后的 JSON 字符串
 */
private String serialize(Object object) {
    try {
        return objectMapper.writeValueAsString(object);
    } catch (JsonProcessingException e) {
        throw new RuntimeException("无法将对象序列化为JSON！", e);
    }
}

/**
 * 根据指定的 JSON 字符串反序列化为对象，封装 try-catch
 * @param value     JSON 字符串
 * @param type      反序列化后的对象类型
 * @return          反序列化后的对象
 * @param <T>       对象的类型
 */
private <T> T deSerialize(String value, TypeReference<T> type) {
    try {
        return objectMapper.readValue(value, type);
    } catch (JsonProcessingException e) {
        throw new RuntimeException("无法将JSON反序列化为对象！", e);
    }
}
```

缓存未命中时，先用**互斥锁**防止并发请求同时查库。如果查库结果为 `null`，就写入**空字符串**，避免后续请求重复查库。

为了读取不同类型的对象，这里使用 Jackson 提供的 `TypeReference<T>`，让 Jackson 在反序列化时也能知道 `List<DishVO>` 的元素类型。使用 `Class<T>` 只能拿到 `List` 的类型。

调用方通过 `Supplier<T>` 传入加载函数，缓存未命中时再执行该函数查库。

Redisson 的分布式锁保证同一个 key 只有持锁的线程能查库并更新缓存。

从读取缓存到回填结果，完整流程见下图。

```mermaid
flowchart TD
    start(["getOrLoad(key, type, loader, ttl)"]) --> read["读缓存<br/>GET key"]
    read -->|"命中且为空串"| sentinelHit["返回 null<br/>（空值哨兵 · 防穿透）"]
    read -->|"命中且有数据"| hit["反序列化并返回"]
    read -->|"未命中"| tryLock["tryLock 抢互斥锁<br/>lock:key（Redisson 看门狗）"]
    tryLock -->|"未抢到"| sleep["sleep 50ms 后重试"]
    sleep --> read
    tryLock -->|"抢到"| doubleCheck["double check<br/>再读一次缓存"]
    doubleCheck -->|"命中"| unlock["finally: unlock 释放锁<br/>（中途抛异常也不会泄漏锁）"]
    doubleCheck -->|"未命中"| load["执行 loader 查库"]
    load -->|"结果为 null"| saveNull["缓存空串 30 秒<br/>（防穿透）"]
    load -->|"结果非 null"| save["写入缓存<br/>TTL 随机 ±10%（防雪崩）"]
    saveNull --> unlock
    save --> unlock
    unlock --> done(["返回结果"])
    hit --> done
    sentinelHit --> done

    classDef protect fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
    class sentinelHit,saveNull,tryLock,save protect
```

流程图中的绿色节点分别展示了三种防护措施。用**空值哨兵**防止缓存穿透，用**互斥锁**防止缓存击穿，用 **TTL 随机抖动**防止缓存雪崩。

下面是 `getOrLoad` 的实现。

```java
/**
 * 从 Redis 中根据 key 获取对象，如果不存在则使用 loader 加载数据并缓存，缓存时间为 ttl 秒
 * 缓存更新时使用分布式互斥锁，避免缓存击穿
 * @param key       缓存的键
 * @param type      对象的类型
 * @param loader    加载数据的函数
 * @param ttl       缓存的过期时间，单位为秒
 * @return          缓存的对象
 * @param <T>       对象的类型
 */
public <T> T getOrLoad(String key, TypeReference<T> type, Supplier<T> loader, long ttl) {
    String value = stringRedisTemplate.opsForValue().get(key);
    // 缓存命中时，如果是空串就返回 null，否则反序列化为对象并返回
    if (value != null) {
        return (value.isEmpty()) ? null : deSerialize(value, type);
    }

    // 缓存未命中，尝试获取互斥锁，获取后才能加载数据并缓存，防止缓存击穿
    String lockKey = "lock:" + key;
    RLock lock = redissonClient.getLock(lockKey);
    boolean lockAcquired = lock.tryLock();

    // 如果未获取到锁，说明其他线程正在加载数据，当前线程可以选择等待一段时间后重试
    if (!lockAcquired) {
        try {
            Thread.sleep(50); // 等待 50 毫秒后重试
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("缓存加载被中断", e);
        }
        return getOrLoad(key, type, loader, ttl); // 递归重试
    }

    // 获取到锁后，先加载并缓存数据，最后释放锁
    T result = null;
    try {
        // 再次检查缓存是否已经被其他线程加载了数据，避免重复加载
        value = stringRedisTemplate.opsForValue().get(key);
        if (value != null) {
            return (value.isEmpty()) ? null : deSerialize(value, type);
        }
        // 加载数据，如果为 null，则缓存空串，避免缓存穿透，过期时间写死为 30 秒
        result = loader.get();
        if (result == null) {
            stringRedisTemplate.opsForValue().set(key, "", 30, TimeUnit.SECONDS);
        } else {
            set(key, result, ttl);
        }
    } finally {
        // 释放锁，double check 或加载数据抛异常时也不能泄漏锁
        lock.unlock();
    }
    return result;
}
```

删除缓存时，可以指定单个 key，也可以按前缀批量删除。

苍穹外卖原版使用 `RedisTemplate.keys()` 获取所有匹配的 key。Redis 的 `KEYS` 命令可能长时间阻塞其他请求，所以我改用 Redisson 提供的 `deleteByPattern`，**用 `SCAN` 分批遍历**并删除匹配的 key。

```java
/**
 * 删除指定 key 的缓存
 * @param key         缓存的键
 */
public void deleteByKey(String key) {
    stringRedisTemplate.delete(key);
}

/**
 * 根据指定前缀删除缓存
 * @param prefix     批量删除缓存的前缀
 */
public void deleteByPrefix(String prefix) {
     redissonClient.getKeys().deleteByPattern(prefix + "*");
}
```

### 店铺状态持久化存储

店铺状态持久化和其他缓存改动相对独立，可以先实现。表中只需要 `id` 和 `status` 两个字段，查询时读取 `id = 1` 的记录。

```sql
CREATE TABLE shop_status (
     id BIGINT AUTO_INCREMENT PRIMARY KEY COMMENT '主键id',
     status TINYINT NOT NULL DEFAULT 0 COMMENT '店铺状态，0=打烊，1=营业'
);
INSERT INTO shop_status (status) VALUES (0);
```

接着创建 `ShopStatusMapper`、`ShopService` 和 `ShopServiceImpl`，在 Service 中提供查询和更新营业状态的方法。

```java
@Service
public class ShopServiceImpl implements ShopService {

    @Autowired
    private ShopStatusMapper shopStatusMapper;

    @Autowired
    private CacheClient cacheClient;

    @Override
    public Integer getShopStatus() {
        return cacheClient.getOrLoad(RedisConstants.SHOP_STATUS_KEY, new TypeReference<Integer>() {},
                () -> shopStatusMapper.getShopStatus(), RedisConstants.CACHE_SHOP_STATUS_TTL);
    }

    @Override
    public void updateShopStatus(int status) {
        shopStatusMapper.updateShopStatus(status);
        cacheClient.set(RedisConstants.SHOP_STATUS_KEY, status, RedisConstants.CACHE_SHOP_STATUS_TTL);
    }
}
```

调用 `getOrLoad` 时，可以用 lambda 表达式传入查询数据库的逻辑，并用 `new TypeReference<Integer>() {}` 指定返回类型，大括号不能省略。

可以手动删除店铺状态的缓存进行验证。缓存未命中时，接口仍能从数据库中查询并返回正确的营业状态。

### 原有缓存代码的优化

接下来用 `CacheClient` 替换原有的菜品和套餐缓存逻辑，为它们加上缓存穿透、缓存击穿和缓存雪崩的防护。

替换之前，我让 AI 写了一个基准测试，让多个线程并发请求不存在的分类 ID，统计请求耗时和数据库查询次数。结果如下。

```bash
==================== 缓存穿透基准结果(不存在的分类 id) ====================
场景: 20 个不存在的分类 id, 20 线程 × 100 次请求 = 2000 次请求
环境: 本地开发库, Redis 15 号库, 服务层直调(不含 HTTP 开销)

单次请求耗时: mean=10.457ms  p50=8.984ms  p95=23.096ms  max=42.088ms
全部完成总耗时=1093.78ms
实际打库: 2000 条 [DishMapper.queryWithCategoryId×2000]
平均每请求打库: 1.000 条  (无防护基线=每请求 1 条; 空值哨兵防护后应≈20 条)
=========================================================================
```

在原版中，2000 次请求全部查了数据库。

下面以菜品缓存为例，介绍 `CacheClient` 的用法。套餐和套餐内菜品的缓存也可以用同样的方式优化。

先在 `user/DishController.java` 中找到需要缓存的菜品列表接口。

```java
@GetMapping("/list")
@Operation(summary = "根据分类id查询菜品")
public Result<List<DishVO>> list(Long categoryId) {
    log.info("用户端根据分类id查询菜品, categoryId: {}", categoryId);
    // 只查询在售菜品
    List<DishVO> list = dishService.listWithFlavorByCategoryId(categoryId);
    return Result.success(list);
}
```

该接口调用了 `DishService` 的 `listWithFlavorByCategoryId` 方法。找到它的实现后，用 `CacheClient` 替换原有的缓存逻辑。

```java
/**
 * 根据分类 ID 查询在售菜品列表及对应的口味信息
 */
@Override
public List<DishVO> listWithFlavorByCategoryId(Long categoryId) {
    // 首先查询是否在缓存中有数据
    String key = RedisConstants.DISH_KEY_PREFIX + categoryId;
    return cacheClient.getOrLoad(key, new TypeReference<List<DishVO>>() {},
            () -> loadDishVOListByCategoryId(categoryId), RedisConstants.CACHE_DISH_TTL);
}

private List<DishVO> loadDishVOListByCategoryId(Long categoryId) {
    List<DishVO> dishVOList = new ArrayList<>();
    List<Dish> dishList = dishMapper.queryWithCategoryId(categoryId);
    for (Dish d : dishList) {
        DishVO dishVO = new DishVO();
        BeanUtils.copyProperties(d,dishVO);
        // 根据菜品 ID 查询对应的口味
        List<DishFlavor> flavors = dishFlavorMapper.getByDishId(d.getId());
        dishVO.setFlavors(flavors);
        dishVOList.add(dishVO);
    }
    return dishVOList;
}
```

获取 `List<DishVO>` 需要查询菜品及其口味并组装结果，因此把这段逻辑封装成独立方法，通过 `getOrLoad` 的 `loader` 参数传入。

接下来，找到所有更新菜品信息的方法，在更新后通过 `CacheClient` 清理相关缓存。

更新菜品时，我还会同步更新购物车表，因此给更新方法加上了事务注解。为了**在事务提交后再删缓存**，我把清理操作提取到一个独立的方法中，通过事务同步机制注册提交后的回调。

```java
/**
 * 在事务提交后清理菜品缓存，避免因提前删除缓存而让并发请求回填旧数据。
 */
private void evictDishCache() {
    if (TransactionSynchronizationManager.isSynchronizationActive()) {
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                cacheClient.deleteByPrefix(RedisConstants.DISH_KEY_PREFIX);
            }
        });
    } else {
        cacheClient.deleteByPrefix(RedisConstants.DISH_KEY_PREFIX); // 无事务上下文的兜底
    }
}
```

更新套餐时也有同样的需求，可以把这段逻辑提取到 `CacheClient` 中复用。

更新菜品的方法可以直接调用 `evictDishCache()`，缓存会在事务提交后清理。

```java
/**
 * 起售或停售菜品
 * 需要同步更新购物车中的数据
 */
@Override
@Transactional
public void startOrStop(Integer status, Long id) {
    Dish dish = new Dish();
    dish.setId(id);
    dish.setStatus(status);
    dishMapper.update(dish);
    if (StatusConstant.DISABLE.equals(status)) {
        // 如果是停售，则需要删除购物车中对应的菜品
        updateShoppingCart(id);
    }
    // 使用事务同步机制清空缓存
    evictDishCache();
}
```

替换完缓存逻辑后，再跑一次缓存穿透测试。

```bash
==================== 缓存穿透基准结果(不存在的分类 id) ====================
场景: 20 个不存在的分类 id, 20 线程 × 100 次请求 = 2000 次请求
环境: 本地开发库, Redis 15 号库, 服务层直调(不含 HTTP 开销)

单次请求耗时: mean=2.861ms  p50=1.774ms  p95=6.806ms  max=66.373ms
全部完成总耗时=318.91ms
实际打库: 20 条 [DishMapper.queryWithCategoryId×20]
平均每请求打库: 0.010 条  (无防护基线=每请求 1 条; 空值哨兵防护后应≈20 条)
=========================================================================
```

优化后，每个不存在的分类 ID 只查库一次。**2000 次请求共查库 20 次**，平均请求耗时从 10.457 ms 降到 2.861 ms。

再跑一遍之前的缓存重建测试，其中并发冷启动模拟了多个请求同时未命中缓存的场景。结果如下。

```bash
==================== dish 缓存重建基准结果 ====================
数据规模: 50 个菜品/分类(每个 1 条口味), 重建/命中各 30 轮, 并发 20 线程
环境: 本地开发库(基准行 ID≥900000), Redis 15 号库, 服务层直调(不含 HTTP 开销)

重建(每次先删 key):   mean=44.78ms  p50=40.82ms  p95=72.41ms  max=84.23ms
  实际打库: 51 条/次 ×30 轮 [DishFlavorMapper.getByDishId×1500, DishMapper.queryWithCategoryId×30]
命中(不删 key):       mean=4.18ms  p50=2.49ms  p95=6.54ms  max=38.52ms
  实际打库: 0 条
重建净成本(重建p50-命中p50): 38.33ms   (N+1 查询: 1 条分类菜品 + 50 条口味)

并发冷启动(20 线程同时未命中):
  最快=56.64ms  p50=56.76ms  最慢=60.68ms  全部完成总耗时=61.71ms
  实际打库: 51 条 [DishFlavorMapper.getByDishId×50, DishMapper.queryWithCategoryId×1]
==================================================================
```

优化后，并发冷启动时只有一个线程查库并重建缓存，其余线程重试时可直接读取已回填的数据。**数据库查询次数从 1020 次降到 51 次**。

单次重建耗时略有增加，可能来自互斥锁的开销，但延迟仍然较低。

### 新增分类缓存

分类列表原本没有缓存，新增缓存时沿用前面的实现思路。下面通过并发请求分类列表，比较加缓存前后的表现。

**加缓存前**

```bash
==================== 分类列表查询基准结果(categoryService.list) ====================
场景: 108 个启用菜品分类, 20 线程 × 200 次请求 = 4000 次请求
环境: 本地开发库(压测分类 ID≥980000), Redis 15 号库, 服务层直调(不含 HTTP 开销)

单次请求耗时: mean=7.434ms  p50=3.728ms  p95=26.555ms  max=204.378ms
全部完成总耗时=1569.53ms
实际打库: 4000 条 [CategoryMapper.list×4000]
平均每请求打库: 1.000 条

冷启动(每轮先删 key 再请求, 5 轮): mean=19.127ms  p50=4.646ms  打库 5 条 (每轮 1 条)
============================================================================
```

**加缓存后**

```bash
==================== 分类列表查询基准结果(categoryService.list) ====================
场景: 108 个启用菜品分类, 20 线程 × 200 次请求 = 4000 次请求
环境: 本地开发库(压测分类 ID≥980000), Redis 15 号库, 服务层直调(不含 HTTP 开销)

单次请求耗时: mean=4.400ms  p50=3.067ms  p95=12.725ms  max=30.092ms
全部完成总耗时=944.38ms
实际打库: 0 条 []
平均每请求打库: 0.000 条

冷启动(每轮先删 key 再请求, 5 轮): mean=28.912ms  p50=17.672ms  打库 5 条 (每轮 1 条)
============================================================================
```

分类列表查询本身可能就比较快，因此耗时降幅比前面的测试小。缓存命中时，**4000 次请求均未访问数据库**。

到这里，苍穹外卖的缓存优化就完成了。并发测试中的请求耗时和数据库查询次数都有下降，缓存也具备了对穿透、击穿和雪崩的防护。

## 一些改进

### 处理长时间无法获取锁的情况

高并发下，如果缓存重建耗时较长，其他线程可能一直等不到锁。为避免请求长时间阻塞，可以在 `getOrLoad` 中**限制重试次数**，达到上限仍未拿到锁时抛出业务异常。

每次重试获取锁之前先检查缓存。如果其他线程已经回填数据，就直接返回，避免重复加载。

```java
// CacheClient.java
public <T> T getOrLoad(String key, TypeReference<T> type, Supplier<T> loader, long ttl) {
    // ...
    boolean lockAcquired = lock.tryLock();

    // 获取不到锁，最多重试 5 次，每次等待 50 毫秒，检查缓存仍未命中时重试
    for (int retry = 0; retry < RedisConstants.LOCK_MAX_RETRY_COUNT && !lockAcquired; retry++) {

        try {
            Thread.sleep(50); // 等待 50 毫秒后重试
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CacheBusinessException("缓存加载被中断", e);
        }
        value = stringRedisTemplate.opsForValue().get(key);
        if (value != null) {
            return (value.isEmpty()) ? null : deSerialize(value, type);
        }
        lockAcquired = lock.tryLock();
    }
    if (!lockAcquired) {
        throw new CacheBusinessException("无法获取缓存锁！");
    }
    // ...
}
```

### 处理删除缓存失败的情况

更新数据库后需要删除相关缓存。如果 Redis 故障导致**删除失败**，缓存里可能还保留着旧数据。

删除缓存失败时，可以捕获异常并做**有限次数的重试**。如果重试后仍然失败，就**记录错误日志**并发送告警，提醒运维人员处理。

重试适合处理短暂的 Redis 故障。故障持续时间较长时，可以根据错误日志排查，旧缓存则由 TTL 兜底。

```java
// CacheClient.java
private void runAfterCommit(String target, Runnable delete) {
        Runnable deleteWithRetry = () -> deleteWithRetry(target, delete);

        if (TransactionSynchronizationManager.isSynchronizationActive()) {
            TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    deleteWithRetry.run();
                }
            });
        } else {
            deleteWithRetry.run();
        }
}

/**
 * 调用删除缓存的 Runnable，若抛出异常则重试，超过重试次数则记录异常日志
 * @param target    要删除缓存的目标，日志中使用
 * @param delete    Runnable 删除缓存的操作
 */
private void deleteWithRetry(String target, Runnable delete) {
    for (int retry = 1; retry <= RedisConstants.DELETE_CACHE_MAX_ATTEMPTS; retry++) {
        try {
            delete.run();
            return;
        } catch(DataAccessException | RedisException e) {
            log.warn("删除缓存失败，重试中...，目标：{}，重试次数：{}", target, retry, e);

            if (retry == RedisConstants.DELETE_CACHE_MAX_ATTEMPTS) {
                log.error("删除缓存失败，超过最大重试次数，目标：{}", target, e);
                return;
            }

            int waitTime = (retry) * 100;
            try {
                Thread.sleep(waitTime);
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                log.error("删除缓存重试等待被中断，目标：{}，重试次数：{}", target, retry, ex);
                return;
            }
        }
    }
}
```
