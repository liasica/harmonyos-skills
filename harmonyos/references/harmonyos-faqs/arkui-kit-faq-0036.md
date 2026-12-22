---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0036
title: 懒加载列表数据变更与树形渲染问题排查
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > 懒加载列表数据变更与树形渲染问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:5cb101a1e9a397e61e7121d22f5ef3b278a5ac00f5f8348d1390521de622ef42
---

**Q：LazyForEach删除数据时结果非预期效果，出现删除后数据混乱、分组数据全部删除会有遗漏等问题。数据源中删除一条数据后已触发通知，但偶尔仍能看到原来的item内容，滑动列表或重新进入页面后恢复正常。如何解决？**

**A：**LazyForEach删除数据时，组件需要重新加载所有子组件，否则删除后会出现数据混乱等问题。

具体删除步骤如下：

1. 先通过索引值删除数组dataArray对应下标数据；
2. 然后调用listener.onDataDelete方法通知LazyForEach有数据删除；
3. 最后调用listener.onDataReloaded方法通知LazyForEach需要重建所有子节点。

核心代码如下所示：

```ts
// 数据源删除方法实现代码
class MyDataSource implements IDataSource {
  public totalCount(): number {
    return this.dataArray.length;
  };

  public getData(index: number): string {
    return this.dataArray[index];
  };

  registerDataChangeListener(): void {
    // ...
  };

  unregisterDataChangeListener(): void {
    // ...
  };

  private listeners: DataChangeListener[] = [];
  private dataArray: string[] = [];

  public deleteData(index: number): void {
    // 通过索引值删除数组对应数据
    this.dataArray.splice(index, 1);
    // 通知LazyForEach组件需要在index对应索引处删除该子组件
    this.listeners.forEach(listener => {
      listener.onDataDelete(index);
    });
  };

  // 通知LazyForEach组件需要重载所有子组件
  notifyDataReload(): void {
    this.listeners.forEach(listener => {
      listener.onDataReloaded();
    });
  };
};
```

```ts
// 删除操作示例代码
@Component
struct MyComponent {
  private data: MyDataSource = new MyDataSource();

  build() {
    List({ space: 3 }) {
      LazyForEach(this.data, (item: string, index: number) => {
        ListItem() {
          // ...
        }
        .onClick(() => {
          this.data.deleteData(index);
          this.data.notifyDataReload();
        });
      }, (item: string) => JSON.stringify(item));
    }.cachedCount(5);
  };
};
```

若按上述步骤操作后删除数据仍显示旧数据，可从以下方面排查：

原因一：keyGenerator使用index作为键值，或未显式定义keyGenerator（框架默认键值生成函数为(item, index) => viewId + '-' + index，本质基于index）。删除中间某项后数据源下标整体前移，视图侧键值与数据源错位，框架按key复用组件时保留旧内容。LazyForEach懒加载与缓存机制下屏幕外节点不会立即重建，因此删除后偶尔还能看到原来的item内容，滑动列表触发重新加载数据后恢复正常。排查时检查LazyForEach第三参数keyGenerator是否显式定义，若返回index.toString()也属于此问题。修改方式为将keyGenerator改用业务唯一标识，例如(item: DataModel) => item.id.toString()，删除后其余项键值不变，框架可正确复用组件，不再残留旧数据。

原因二：notifyDataDelete传入的index与实际数组删除位置不一致，例如先通知后删数组、删除前有异步插入或上拉加载数据未同步index，导致框架移除了错误位置的节点。排查时打印notifyDataDelete实际传入的index与删除时数组的真实下标，确认两者一致。应确保先按索引删除数组数据，再调用notifyDataDelete(index)，且index为删除前该数据在数组中的下标。若删除的是A但界面消失的是B、连续删除时位置越删越偏，指向此原因。

原因三：数据源存在重复键值（如多条记录业务id相同），框架无法区分数据项，组件复用错乱。排查时检查keyGenerator使用的业务字段在当前数据集内唯一，打印整表的key列表确认不存在重复。

批量增删改场景可使用[onDatasetChange](../harmonyos-references/ts-rendering-control-lazyforeach.md#ondatasetchange12)接口按dataOperations批量通知，注意其中含RELOAD操作时其余操作全部失效。

**Q：调用onDatasetChange接口时报错onDatasetChange cannot be used with other interface是什么原因？**

**A：**[onDatasetChange](../harmonyos-references/ts-rendering-control-lazyforeach.md#ondatasetchange12)接口不能与其他DataChangeListener的更新接口（onDataDelete、onDataAdd等）混用。

**Q：树形结构列表如何高效渲染？**

1. 数据量规模较大（4000+），如何保证页面渲染速度？
2. 结构多层嵌套，且层级深度不确定，如何遍历数据并绘制界面？

**A：**通过递归的形式，按层级实现每一个子树，最后组合为完整的树形结构列表。

* 单个层级实现：
  + 使用LazyForEach组件按需加载当前层级的数据，避免一次性渲染所有数据，提升性能。
* 多层级实现：
  + 通过递归的方式遍历数据，动态生成子层级的树形结构。
  + 每个层级的LazyForEach组件需嵌套在List容器中，且List容器需设置固定高度或使用constraintSize属性限制高度，以确保懒加载机制生效。
* 性能优化：
  + 当数据量较大时，使用cachedCount属性控制懒加载的缓冲区大小，提升渲染效率。
  + 使用constraintSize属性限制层级高度，避免无限拉伸影响用户体验。

示例代码如下：

1. 主逻辑代码：
   * 使用aboutToAppear生命周期钩子生成模拟数据。
   * 使用自定义递归函数Node遍历数据，每次递归使用LazyForEach组件渲染当前层级的数据项。
   * 通过点击事件控制子层级的展开与折叠。

     **说明** 

     引用的数据类型参考后续“2.数据类型生成”。

     ```ts
     import { LazyDataSource, TreeData } from './LazyDataSource';

     @Entry
     @Component
     struct Index {
       @State selections: boolean[] = []; // 各层级选中id
       result: Array<TreeData> = [];
       @State treeData: LazyDataSource<TreeData> = new LazyDataSource();

       aboutToAppear(): void {
         // 准备数据
         let levelOneOneData = [
           new TreeData('11', '1', '层级-1-1', 2),
           new TreeData('12', '1', '层级-1-2', 2),
         ];
         for (let i = 3; i <= 4000; i++) {
           levelOneOneData.push(new TreeData('1' + i, '1', '层级-1-' + i, 2));
         }
         let levelOneTwoData = [
           new TreeData('21', '2', '层级-2-1', 2),
         ];
         let levelOneTwoTwoData = [
           new TreeData('221', '22', '层级-2-2-1', 3),
         ];
         for (let i = 2; i <= 4000; i++) {
           levelOneTwoTwoData.push(new TreeData('22' + i, '22', '层级-2-2-' + i, 3));
         }
         let levelOneTwoTwoTree: LazyDataSource<TreeData> = new LazyDataSource();
         let levelOneOneTree: LazyDataSource<TreeData> = new LazyDataSource();
         let levelOneTwoTree: LazyDataSource<TreeData> = new LazyDataSource();
         levelOneTwoTwoTree.dataArray = levelOneTwoTwoData;
         levelOneTwoData.push(new TreeData('22', '2', '层级-2-2', 2, levelOneTwoTwoTree));
         levelOneOneTree.dataArray = levelOneOneData;
         this.result = [
           new TreeData('1', '0', '层级-1', 1, levelOneOneTree)
         ];
         levelOneTwoTree.dataArray = levelOneTwoData;
         this.result.push(new TreeData('2', '0', '层级-2', 1, levelOneTwoTree));
         this.result.push(new TreeData('3', '0', '层级-3', 1));
         this.result.push(new TreeData('4', '0', '层级-4', 1));
         this.treeData.dataArray = this.result;
         this.treeData.notifyDataReload();
       }

       // 构建并根据是否展开绘制子节点
       @Builder
       Node(node: LazyDataSource<TreeData>, index: number) {
         Column() {
           List() {
             LazyForEach(node, (item: TreeData) => {
               ListItem() {
                 Column() {
                   Text(item.name + (item.childList ? (this.selections[item.id] ? '-' : '+') : ''))
                     .width('100%')
                     .fontSize(16)
                     .margin({ left: 40 * index })
                     .textAlign(TextAlign.Center)
                     .backgroundColor(0xFFFFFF)
                     .textAlign(TextAlign.Start)
                     .onClick(() => {
                       const isSelection: boolean = this.selections[item.id];
                       if (isSelection) {
                         this.selections[item.id] = false;
                       } else {
                         this.selections[item.id] = true;
                       }
                     });
                   if (item.childList && this.selections[item.id]) {
                     this.Node(item.childList, index + 1);
                   }
                 }
                 .margin(5);
               };
             });
           }
           .cachedCount(20)
           .constraintSize({ maxHeight: node.totalCount() > 50 ? 400 : '100%' });
         };
       }

       build() {
         Column() {
           this.Node(this.treeData, 0);
         }
         .width('100%')
         .height('100%')
         .margin({ left: 20 });
       }
     }
     ```
2. 数据类型生成：
   1. 自定义数据数组类型：

      ```ts
      // 自定义数据数组类型
      @Observed
      export class ObservedArray<T> extends Array<T> {
        constructor(args?: T[]) {
          if (args instanceof Array) {
            super(...args);
          } else {
            super();
          }
        }
      }
      ```
   2. LazyForEach基础数据继承类：

      ```ts
      // LazyForEach基础数据继承类
      export class BasicDataSource<T> implements IDataSource {
        private listeners: DataChangeListener[] = [];

        public totalCount(): number {
          return 0;
        }

        public getData(index: number): T | undefined {
          console.warn(`Cannot read ${index}, please override getDate`);
          return undefined;
        }

        registerDataChangeListener(listener: DataChangeListener): void {
          if (this.listeners.indexOf(listener) < 0) {
            this.listeners.push(listener);
          }
        }

        unregisterDataChangeListener(listener: DataChangeListener): void {
          const pos = this.listeners.indexOf(listener);
          if (pos >= 0) {
            this.listeners.splice(pos, 1);
          }
        }

        notifyDataReload(): void {
          this.listeners.forEach(listener => {
            listener.onDataReloaded();
          });
        }

        notifyDataAdd(index: number): void {
          this.listeners.forEach(listener => {
            listener.onDataAdd(index);
          });
        }

        notifyDataChange(index: number): void {
          this.listeners.forEach(listener => {
            listener.onDataChange(index);
          });
        }

        notifyDataDelete(index: number): void {
          this.listeners.forEach(listener => {
            listener.onDataDelete(index);
          });
        }

        notifyDataMove(from: number, to: number): void {
          this.listeners.forEach(listener => {
            listener.onDataMove(from, to);
          });
        }
      }
      ```
   3. LazyForEach数据源类：

      ```ts
      //  LazyForEach数据源类
      export class LazyDataSource<T> extends BasicDataSource<T> {
        dataArray: T[] = [];

        public totalCount(): number {
          return this.dataArray.length;
        }

        public getData(index: number): T {
          return this.dataArray[index];
        }

        public addData(index: number, data: T): void {
          this.dataArray.splice(index, 0, data);
          this.notifyDataAdd(index);
        }

        public pushData(data: T): void {
          this.dataArray.push(data);
          this.notifyDataAdd(this.dataArray.length - 1);
        }

        public pushArrayData(newData: ObservedArray<T>): void {
          this.clear();
          this.dataArray.push(...newData);
          this.notifyDataReload();
        }

        public pushDataPositionArray(index: number, newData: ObservedArray<T>): void {
          this.dataArray.splice(index, 0, ...newData);
          this.notifyDataReload();
        }

        public appendArrayData(addData: ObservedArray<T>): void {
          this.dataArray.push(...addData);
          this.notifyDataReload();
        }

        public deleteData(index: number): void {
          this.dataArray.splice(index, 1);
          this.notifyDataDelete(index);
        }

        public getDataList(): ObservedArray<T> {
          return this.dataArray;
        }

        public clear(): void {
          this.dataArray.splice(0, this.dataArray?.length);
        }

        public isEmpty(): boolean {
          return this.dataArray.length === 0;
        }
      }
      ```
   4. 数据对象：

      ```ts
      // 数据对象
      export class TreeData {
        id: string;
        parentId: string;
        name: string;
        level: number;
        childList?: LazyDataSource<TreeData>;

        constructor(id: string, parentId: string, name: string, level: number,
          childList?: LazyDataSource<TreeData>) {
          this.id = id;
          this.parentId = parentId;
          this.name = name;
          this.level = level;
          this.childList = childList;
        }
      }
      ```

   1、LazyForEach需要关注[使用限制](../harmonyos-guides/arkts-rendering-control-lazyforeach.md#使用限制)。

   2、相关UI界面限制，使用通用constraintSize配置，防止数据组件过多，降低交互性。
