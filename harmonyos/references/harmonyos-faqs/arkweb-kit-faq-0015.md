---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkweb-kit-faq-0015
title: Web组件缓存清理与资源释放问题排查
breadcrumb: FAQ > 应用框架开发 > Web框架 > Web开发（ArkWeb） > 常见问题 > Web组件缓存清理与资源释放问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:24+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:88a0b6ebd3be221fd453ac9fc95aead3597da5f771a3488e5732a179bc17b455
---

**Q：Web组件在加载网页时，会产生多种缓存数据，如Cache，Cookie还有DOM Storage，要如何清除它们？当设备存储空间不足时，系统会自动清理应用缓存，可能导致用户登录状态丢失，需了解缓存存储与释放机制以便排查此类问题。**

**A：**场景一：清除Web的缓存Cache信息，对应存储目录data/storage/el2/base/cache/web。

1. 方法一：使用实例接口removeCache，清除应用中data/storage/el2/base/cache/web/Cache目录下所有的资源缓存文件，需要创建WebviewController实例对象之后调用。

   ```ts
   import { webview } from '@kit.ArkWeb';
   import { BusinessError } from '@kit.BasicServicesKit';

   @Entry
   @Component
   struct WebComponent {
     // url需替换为真实路径
     url: string | Resource = 'xxxx';
     mode: CacheMode = CacheMode.None;
     controller: webview.WebviewController = new webview.WebviewController();

     build() {
       Column() {
         Button('removeCache')
           .onClick(() => {
             try {
               // 设置为true时同时清除ROM和RAM中的缓存，设置为false时只清除RAM中的缓存
               this.controller.removeCache(true);
             } catch (error) {
               console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
             }
           });
         Web({ src: this.url, controller: this.controller })
           .fileAccess(false)
           .geolocationAccess(false)
           .cacheMode(this.mode);
       };
     }
   }
   ```
2. 方法二：API18及以上版本可以使用静态接口removeAllCache，清除应用中data/storage/el2/base/cache/web目录中所有的缓存文件，Web组件未初始化时也可调用。

   ```ts
   // xxx.ets
   import { webview } from '@kit.ArkWeb';
   import { BusinessError } from '@kit.BasicServicesKit';

   @Entry
   @Component
   struct WebComponent {
     // url需替换为真实路径
     url: string | Resource = 'xxxx';
     controller: webview.WebviewController = new webview.WebviewController();

     build() {
       Column() {
         Button('removeAllCache')
           .onClick(() => {
             try {
               webview.WebviewController.removeAllCache(true);
             } catch (error) {
               console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
             }
           });
         Web({ src: this.url, controller: this.controller })
           .fileAccess(false)
           .geolocationAccess(false);
       };
     }
   }
   ```

   单个应用的静态资源Cache缓存上限为100M。通过[cacheMode](../harmonyos-references/arkts-basic-components-web-attributes.md#cachemode)属性配置加载策略，支持四种模式：Default(0)优先使用未过期缓存，无效或无缓存时从网络获取；None(1)优先使用缓存（含过期），无缓存时从网络获取；Online(2)强制从网络获取，不使用任何缓存；Only(3)仅使用本地缓存加载资源。缓存策略还受服务端Cache-Control头影响。

场景二：清除Web的缓存的Cookie信息，可使用clearAllCookiesSync方法进行清除，对应存储目录data/storage/el2/base/cache/web/Cookies。

```ts
import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct WebComponent {
  // url需替换为真实路径
  url: string | Resource = 'xxxx';
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Button('clearAllCookiesSync')
        .onClick(() => {
          webview.WebCookieManager.clearAllCookiesSync();
        })
      Web({ src: this.url, controller: this.controller })
        .fileAccess(false)
        .geolocationAccess(false)
    }
  }
}
```

**说明** 

[clearSessionCookieSync](../harmonyos-references/arkts-apis-webview-webcookiemanager.md#clearsessioncookiesync11)函数仅用于清除会话Cookie，即那些未设置max-age或expires属性、在浏览器会话结束时自动失效的Cookie。对于设置了过期时间的持久化Cookie，该函数不会进行任何操作，从而确保不会误删长期有效的数据。

Cookie通过[WebCookieManager](../harmonyos-references/arkts-apis-webview-webcookiemanager.md)管理，同一应用所有Web组件共享一个实例，登录态天然跨组件共享。Cookie分为会话Cookie（未设置max-age/expires，会话结束自动失效）和持久化Cookie（设置了过期时间）。SameSite属性默认值为Lax，仅在用户导航到源站点时发送，不在跨站请求中发送；若需跨域携带Cookie（如SSO单点登录），需服务端设置SameSite=None; Secure。

场景三：清除DOM Storage（Session Storage + Local Storage）信息，可使用webview.WebStorage.deleteAllData进行清除。

```ts
import { webview } from '@kit.ArkWeb';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct WebComponent {
  // url需替换为真实路径
  url: string | Resource = 'xxxx';
  controller: webview.WebviewController = new webview.WebviewController();

  build() {
    Column() {
      Button('deleteAllData')
        .onClick(() => {
          try {
            webview.WebStorage.deleteAllData();
          } catch (error) {
            console.error(`ErrorCode: ${(error as BusinessError).code},  Message: ${(error as BusinessError).message}`);
          }
        })
      Web({ src: this.url, controller: this.controller })
        .fileAccess(false)
        .geolocationAccess(false)
    }
  }
}
```

DOM Storage需通过[domStorageAccess](../harmonyos-references/arkts-basic-components-web-attributes.md#domstorageaccess)(true)显式开启，默认不开启。SessionStorage为临时数据，跟随会话生命周期，页面关闭即清除，存储在内存中。localStorage为持久化数据，保存在应用本地目录，需手动清除。两者均为Key-Value格式，容量约5MB/域。IndexedDB为异步、支持索引和事务的NoSQL数据库，适合大量结构化数据存储，清除时包含在webview.WebStorage.deleteAllData()范围内。

针对以上三种场景，除了以上提供的方法外，还可以通过文件管理方式，删除文件夹，达到清除应用Web缓存目的，以'data/storage/el2/base/cache/web/Cache'为例：

```ts
import { webview } from '@kit.ArkWeb';
import { BusinessError } from '@kit.BasicServicesKit';
import { fileIo as fs } from '@kit.CoreFileKit';

@Entry
@Component
struct Index {
  // url需替换为真实路径
  url: string | Resource = 'xxxx';
  controller: webview.WebviewController = new webview.WebviewController();

  deleteCache(): void {
    let dirPath = 'data/storage/el2/base/cache/web/Cache';
    fs.rmdir(dirPath).then(() => {
      console.info('rmdir succeed');
    }).catch((err: BusinessError) => {
      console.error(`rmdir failed with error message: ${err.message}, error code: ${err.code}`);
    });
  }

  build() {
    Column() {
      Button('删除缓存文件夹')
        .onClick(() => {
          this.deleteCache();
        });
      Web({ src: this.url, controller: this.controller })
        .fileAccess(false)
        .geolocationAccess(false);
    }.width('100%')
    .height('100%');
  }
}
```

上述提供了Web组件API清除缓存接口，以及文件管理清除缓存方式，建议使用Web提供接口触发清除缓存，不建议使用手动删除目录方式。

**Q：Web组件的removeCache和removeAllCache在清除资源优化上有什么区别？**

**A：**removeCache是一个实例方法，作用范围仅清除当前Web组件实例的缓存，需创建WebviewController实例，而removeAllCache是一个静态方法，作用范围是清除整个应用内所有Web组件的缓存，无需初始化Web组件即可调用。

**Q：Web组件的removeCache和removeAllCache能否清除localStorage？**

**A：**removeCache和removeAllCache无法清除localStorage，它的清除由JavaScript垃圾回收自动处理，可通过使用webview.WebStorage.deleteAllData或runJavaScript调用前端代码实现清除功能。

**Q：系统自动清理缓存导致用户登录状态丢失，如何排查？**

**A：**用户登录状态通常存储在Cookie或localStorage中。removeAllCache会清除整个web目录（含Cookie），可能导致登录状态丢失。会话Cookie在会话结束时会自动失效，持久化Cookie在过期时间前仍然有效。若需跨域携带Cookie，需确保服务端设置SameSite=None; Secure。排查登录状态丢失问题时，可检查缓存清理时机与Cookie过期策略。

**Q：离线预渲染Web组件的资源如何释放？**

**A：**预渲染Web页面的NodeMap和ControllerMap需要先dispose置空、解绑BuilderNode与Web组件的引用关系，再从Map中移除，否则Web资源回收不及时。Web组件的渲染进程由系统统一管理。
