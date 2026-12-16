---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-stability-leak-opt
title: 资源泄漏类问题优化建议
breadcrumb: 最佳实践 > 稳定性 > 稳定性优化 > 资源泄漏类问题优化建议
category: best-practices
scraped_at: 2026-12-16T17:15:29+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:49b76adbbfed6dc90e21484260ed3daeb94d2b84ebb2fafc93c0663f97c793ac
---

## 内存泄漏问题优化建议

### 优化建议1：使用定时器组件销毁时一定要调用clearTimeout或clearInterval，否则对象无法析构

定时器未清理导致组件一直没有析构。

```typescript
export default class test {
  private timer: number | null = null; // Correctly declare class property

  onInit() {
    this.timer = setInterval(() => {
      this.updateData(); // Call class method via this
    }, 1000);
  }

  private updateData() {
    // Specific logic for scheduled task
  }

  onDestroy() {
    // Timer not cleared, object cannot be decomposed
  }
}
```

**优化建议：**

使用定时器组件销毁时一定要调用clearTimeout或clearInterval，否则对象无法析构。

```typescript
export default class test {
  private timer: number | null = null; // Correctly declare class property

  onInit() {
    this.timer = setInterval(() => {
      this.updateData(); // Call class method via this
    }, 1000);
  }

  private updateData() {
    // Specific logic for scheduled task
  }

  onDestroy() {
    if (this.timer !== null) {
      clearInterval(this.timer); // Clear timer
      this.timer = null;
    }
  }
}
```

### 优化建议2：异常分支需要关注释放申请的内存

申请堆内存但是没有在异常分支进行释放。

```cpp
static bool InjectNativeLeak1()
{
    char* p = (char*)malloc(g_cmdLen + 1);
    if (!p) {
        return false;
    }
    auto err = memset(p, 'a', g_cmdLen);
    if (err) {
        // Exited in exception branch without releasing
        return false;
    }
    free(p);
    return true;
}
```

**优化建议：**

在代码开发中需要特别注意以下场景：

1. 同一函数内，异常分支未释放资源。
2. 构造函数中申请资源，析构函数未释放资源。
3. 资源申请释放有配对，但配对函数或变量不匹配。
4. 指针地址偏移等原因导致申请的内存地址丢失。

```cpp
static bool InjectNativeLeak2()
{
    char* p = (char*)malloc(g_cmdLen + 1);
    if (!p) {
        return false;
    }
    auto err = memset(p, 'a', g_cmdLen);
    if (err) {
        free(p);
        return false;
    }
    free(p);
    return true;
}
```

## ashmem/ION泄漏问题优化建议

### 优化建议：调用命名API接口，设定ashmem和ION的名字，与pixmap绑定，来提高这类内存泄漏的定位效率

未释放的共享内存映射。

```cpp
void processWithLeak1(int fd, size_t size) {
    void* ptr = mmap(nullptr, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    if (ptr == MAP_FAILED) {
        return;
    }
    // Use shared memory
    processData(ptr);
    // Forgot to call munmap(ptr, size);
    // Each call leaks a mapped memory block
}
```

**优化建议：**

及时释放内存映射。

```cpp
void processWithLeak2(int fd, size_t size) {
    void* ptr = mmap(nullptr, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    if (ptr == MAP_FAILED) {
        return;
    }
    // Use shared memory
    processData(ptr);
    munmap(ptr, size);
}
```

针对ION和ashmem内存泄漏，开发者可以调用命名API接口，设定ashmem和ION的名字，与pixmap绑定，来提高这类内存泄漏的定位效率。

提供的API接口使用方法可参考：

JS层API： **[setMemoryNameSync()](https://developer.huawei.ditamap)**

NATIVE层API： **[OH\_PixelmapNative\_SetMemoryName()](https://developer.huawei.ditamap)**

建议name按照窗口+组件+图片序号自定义，如果出现批量组件图片内存未释放，可快速定位。

修改方法示例 **：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/I5FA7_cOTpW8NKoHcbF-Nw/zh-cn_image_0000002807502952.png?HW-CC-KV=V1&HW-CC-Date=20261216T091529Z&HW-CC-Expire=31536000000&HW-CC-Sign=D03DE2D34AE453DDD784C199E732D8040D3D040CEF54F1D8DDC1727F396F206C)

ashmem日志结果示例展示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/crnUao4zSmOvvOz15fDFKA/zh-cn_image_0000002807782944.png?HW-CC-KV=V1&HW-CC-Date=20261216T091529Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4E11B476604F9B5779B7FA9854E8639EEF146E6BF71DC13046B1DA52ED849A6)

ION日志结果示例展示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/REOr5hD4Rym5C1I1WB6Tbw/zh-cn_image_0000002835662945.png?HW-CC-KV=V1&HW-CC-Date=20261216T091529Z&HW-CC-Expire=31536000000&HW-CC-Sign=939A39A1AFCD65D7143D96274FE5D4DDC7DA9E5F9450F9C731A1448E8C75CCAD)

## 句柄泄漏问题优化建议

### 优化建议：函数各个异常分支及时增加关闭句柄的操作

代码打开文件句柄，但是没有释放造成句柄泄漏。

```cpp
void InjectContinuingFileFdLeak1(std::string path) {
    mode_t fileMode = 0644;
    int fd = open(path.c_str(), O_CREAT | O_RDWR, fileMode);
    if (fd < 0) {
        return;
    }

    if (!CheckStatus()) {
        // Handle not closed in exception branch
        return;
    }
    close(fd); // Close handle in normal business flow
}
```

优化建议：在创建文件句柄的同时在函数出口（含函数各个异常分支）及时增加关闭句柄的操作，防止句柄未正常关闭导致的泄漏。

```cpp
void InjectContinuingFileFdLeak2(std::string path) {
    mode_t fileMode = 0644;
    int fd = open(path.c_str(), O_CREAT | O_RDWR, fileMode);
    if (fd < 0) {
        return;
    }

    if (!CheckStatus()) {
        close(fd);
        return;
    }
    close(fd); // Close handle in normal business flow
}
```

## 线程泄漏问题优化建议

### 优化建议：严格控制线程生命周期

未正确管理线程对象，无法知道线程何时结束，可能导致资源泄漏。

```cpp
void riskyThreadFunction(int num) {
    for (int i = 0; i < num; i++) { // Create num threads
        pthread_t thread;
        pthread_create(&thread, NULL, LeadThreadFn, NULL);
        // ...
    }
    // ...
    return;
}
```

优化建议：

1. 严格控制线程的生命周期，尽量避免大量线程同时存在以及线程生命周期脱离控制的情况；
2. 保证异常场景的线程安全，补充异常场景下的线程管理机制，推荐使用线程池来进行管理；
3. 创建线程时为线程取名（默认继承父进程名，导致大量同名线程），便于出现线程泄漏后的快速定位；
4. pthread\_create后需要调用pthread\_join或者pthread\_detach确保线程资源能回收掉。

```cpp
class ThreadPool { // Thread pool implementation, supports thread lifecycle management and recycling
public:
    // ...
    static bool addTask(const Task& task) {
        // ...
        return true;
    }
};

void safeThreadFunction(int num) {
    for (int i = 0; i < num; i++) { // Create Num threads
        Task task;
        bool ret = ThreadPool::addTask(task); // Use thread pool to manage threads
        if (ret) {
            break;
        }
        // ...
    }
    // ...
    return;
}
```
