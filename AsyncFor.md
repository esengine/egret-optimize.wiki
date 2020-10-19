异步遍历数组，可延迟停止，并在完成时进行回调

#### changeRatio(ratio: number)

**ratio** 执行速率 默认为16 高于16则会导致掉帧

#### changeDelay(delay: number, delayComplete?: Function)

**delay** 延迟多少秒后停止 0为直到执行完毕 默认为0

delayComplete: 停止回调

#### start(perform?: (data: any)=>void, complete?: Function)

开始异步遍历

**perform** 每个数据处理规则

**complete** 遍历完成

##### 示例

```typescript
let testArray = [1, 2, 3];
let asyncFor = new optimize.AsyncFor(this.testArray);
asyncFor.changeRatio(16)
    .changeDelay(3, () => {
    console.log("延迟时间到 数据未加载完成");
}).start((data) => {
    console.log("数据执行", data);
}, () => {
    console.log("遍历完成");
});
```