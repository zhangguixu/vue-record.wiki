## 背景

有时候我们希望可以通过ajax请求数据之后，再进行元素的挂载。

## mounted方法

当然你可以先给vm示例一个初始化的数据，然后数据请求之后在再去改变vm实例的数据，也会触发dom结构的变化，大致的代码如下

```html
<div id="app">{{msg}}</div>
<script>
 const vm = new Vue({ 
   el: "#app",
   data: {
     msg: ''
   },
   mounted() {
     this.$http(url).then(function(res) { this.msg = res.msg })
   }
 })
</script>
```

## $mount()方法

在初始化的时候，不传入`el`，则不会执行render，再请求数据之后，在通过`$mount()`方法进行元素的挂载，之后再进行render

这种方法的好处就是减少一些计算

```html
<div id="app">{{msg}}</div>
<script>
  const vm = new Vue({ 
    data: {
      msg: ''
    }
 })
 Vue.http(url).then(function(res) {
    vm.msg = res.msg
    vm.$mount("#app")
 })
</script>
```