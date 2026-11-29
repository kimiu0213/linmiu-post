# 启动崩溃修复：CompanionStatsDAO 未注册

> 提交 `d911fa5e`，APK 已更新。

---

## 原因

崩溃栈指向 `RouteActivity` 里 `koinInject<CompanionStatsRepository>()`：

```
InstanceCreationException: Could not create instance for '[Singleton: CompanionStatsRepository]'
```

`CompanionStatsRepository` 的构造参数：

```kotlin
(SettingsStore, ConversationRepository, CompanionStatsDAO, SereinClient)
```

其中 **`CompanionStatsDAO` 没有在 Koin 里注册**。这个项目的 DAO 都是显式注册的：

```kotlin
single { get<AppDatabase>().folderDao() }
```

我新增统计表时只加了实体和 DAO 接口，忘了加这行绑定。

---

## 修复

`DataSourceModule` 补：

```kotlin
single {
    get<AppDatabase>().companionStatsDao()
}
```

---

## 我的责任说明

这已经是同类错误第二次（上次是 `SereinClient`）。改进做法：

- 新加的 Repository 一律先确认构造参数全部有绑定；
- 启动路径上的 `koinInject` 尽量少，能放进 VM 的就不放 Activity。

如果你希望更保险，我可以把 `RouteActivity` 里的这几处注入改成「失败就跳过、不崩 App」的写法，代价是功能静默失效。要不要加？

---

## 验证

1. 装新版 → 能正常打开；
2. 首次启动后台开始回填（logcat 搜 `CompanionStats`）；
3. 回填不影响聊天（异步）。
