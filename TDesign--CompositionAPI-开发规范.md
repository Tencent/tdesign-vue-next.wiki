## TNode渲染

[TNode 介绍](https://github.com/Tencent/tdesign-vue-next/wiki/%E4%B8%A4%E7%A7%8D-renderTNode-%E5%87%BD%E6%95%B0%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F)

为 `TNode` 的 `API` 中，需要使用 `useTNodeJSX` 得到渲染函数进行渲染，函数内会处理好 `props` `function props` 与插槽的关系。

```js
import { renderTNodeJSX } from '../utils/render-tnode';
import { useTNodeJSX } from '../hooks/tnode';

defineComponent({
  setup() {
    const renderTNode = useTNodeJSX();
    const renderChild = () => {
      return renderTNode('default')
    }
    return {
      renderTNode,
      renderChild
    }
  },
  render() {
    <div>
      // 两种写法
      {this.renderTNode('TNodeName', options)}
      {renderTNodeJSX(this, 'TNodeName', options)}
      {this.renderChild()}
    </div>
  }
})

```

## 组件库配置

统一使用 `useConfig`, `useConfig` 会导出 `global`, `classPrefix`, `t`。

`ConfigReceiverMixins` 会被逐渐替代。

## 双向绑定语法糖，受控，非受控

逐渐放弃使用高阶函数 `mapProps`。实现 `v-model` 使用 `useVModel`, 实现 `v-model:xx` 使用 `useDefaultValue`


```js
// 用于实现 v-model
const { value, modelValue } = toRefs(props)
const [innerValue, setInnerValue] = useDefaultValue(
  value,
  modelValue,
  props.defaultValue,
  props.onChange,
);
```

```js
// 用于实现 v-model:visible
const { visible } = toRefs(props)
const [innerVisible, setInnerVisible] = useDefaultValue(
  visible,
  props.defaultVisible,
  props.onVisibleChange,
  'visible',
);
```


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