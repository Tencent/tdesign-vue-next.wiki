## 组件库配置

统一使用 `useConfig`, `useConfig` 会导出 `global`, `classPrefix`, `t`。

`ConfigReceiverMixins` 会被逐渐替代。

## 双向绑定语法糖，受控，非受控

逐渐放弃使用高阶函数 `mapProps`。实现 `v-model` 使用 `useVModel`, 实现 `v-model:xx` 使用 `useDefaultValue`

## 组件事件

在 `TDesign vue` 中事件都会存在 `onXXX` 的 `props` 函数，可以通过 `props.onXXX` 的方法进行处理。

```js
// props
{
  onChange?: (...args) => {};
}

// tsx
setup(porps) {
  porps.onChange?.(args)
}
```