```js
function Vue (options) {
    this._init(options)
  }

initMixin(Vue);      // 主要是挂载init方法
stateMixin(Vue);     // 在原型上注册$data,$props,$set,$watch,$delete等方法
eventsMixin(Vue);    // 在原型注册$on,$off,$once,$emit等方法
lifecycleMixin(Vue); // 在原型注册_update,$forceUpdate,$destroy等方法
renderMixin(Vue);    // 在原型注册$nextTick,._render
```
#### 先摆出我们的例子
```js
let son = Vue.extend({
  template: `<div>我是son</div>`
})
new Vue({
  components: {'son-com': son},
  data: {name:'fei'},
  el: '#app',
  template: `<h1><p>fater</p><son-com :name="name"/></h1>`
})
```

#### Vue.extend 主要就是原型继承
```js
Vue.extend = function (extendOptions) {
  var Super = this;
  ...
  var Sub = function VueComponent (options) {
    this._init(options);
  };
  Sub.prototype = Object.create(Super.prototype);
  Sub.prototype.constructor = Sub;
  Sub.cid = cid++;
  ...
}
```
经过extend后，我们的son就继承了Vue，原型上有Vue的各种方法，并且son本身也挂载了很多属性如下
```js
cid: 1
options: {components: {…}, directives: {…}, filters: {…}, props: {…}, _base: ƒ, …} // mergeOption后的
super: ƒ Vue(options)
extend: ƒ (extendOptions)
use: ƒ (plugin)
superOptions: {components: {…}, directives: {…}, filters: {…}, _base: ƒ}     // Vue的option
extendOptions: {props: {…}, template: "<div>我是{{name}}</div>, _Ctor: {…}}   // 原始传入的
sealedOptions: {components: {…}, directives: {…}, ...}
```
#### init
```js
var uid$3 = 0;
Vue.prototype._init = function (options) {
  var vm = this;
  vm._uid = uid$3++;
  if (options && options._isComponent) {
    // optimize internal component instantiation
    // since dynamic options merging is pretty slow, and none of the
    // internal component options needs special treatment.
    initInternalComponent(vm, options);
  } else {
    vm.$options = mergeOptions(
      resolveConstructorOptions(vm.constructor),
      options || {},
      vm
    );
  }
  initProxy(vm)
  initLifecycle(vm) // 找parent，并且给vm初始化_watcher,_isMounted,$refs,$children,_isDestroyed...
  initEvents(vm)   // _events: {},_hasHookEvent: false
  initRender(vm);  // 初始化跟渲染有关的变量 vm._vnode,vm.__parentVnode....
  callHook(vm, 'beforeCreate');
  initInjections(vm); //resolve injections before data/props
  initState(vm); // props，data，watch，
  initProvide(vm); // resolve provide after data/props
  callHook(vm, 'created');

  if (vm.$options.el) {
    vm.$mount(vm.$options.el);
  }
}
// initState主要就是转data为相应是
// 初始化props,computed,watch
function initState (vm) {
    vm._watchers = [];
    var opts = vm.$options;
    if (opts.props) { initProps(vm, opts.props); }
    if (opts.methods) { initMethods(vm, opts.methods); }
    if (opts.data) {
      initData(vm);
    } else { // 将数据转成响应式
      observe(vm._data = {}, true /* asRootData */);
    }
    if (opts.computed) { initComputed(vm, opts.computed); } // 初始化computed
    if (opts.watch && opts.watch !== nativeWatch) { // 初始化watch
      initWatch(vm, opts.watch);
    }
  }
```

#### 处理完初始化的东西，开始$mount，先处理转模板为渲染函数，然后调用mount.call(this, el, hydrating)
```js
var ref = compileToFunctions(template, {
  outputSourceRange: "development" !== 'production',
  shouldDecodeNewlines: shouldDecodeNewlines,
  shouldDecodeNewlinesForHref: shouldDecodeNewlinesForHref,
  delimiters: options.delimiters,
  comments: options.comments
}, this);
var render = ref.render;
var staticRenderFns = ref.staticRenderFns;
options.render = render;
options.staticRenderFns = staticRenderFns;
```
#### 最终调用 mountComponent
```
...
callHook(vm, 'beforeMount');
updateComponent = function () {
  vm._update(vm._render(), hydrating);
};
new Watcher(vm, updateComponent, noop, {
  before: function before () {
    if (vm._isMounted && !vm._isDestroyed) {
      callHook(vm, 'beforeUpdate');
    }
  }
}, true);
if (vm.$vnode == null) {
  vm._isMounted = true;
  callHook(vm, 'mounted');
}
return vm
```


