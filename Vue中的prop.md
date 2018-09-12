
## prop校验

通常你希望每个 prop 都有指定的值类型。这时，你可以以对象形式列出 prop，这些属性的名称和值分别是 prop 各自的名称和类型，

Vue提供了很多的校验的方式

1. 对应一个类型，例如String、Number、Boolean、Array、Object、Date、Function、Symbol
2. 对应多个类型，采用数组的形式 [String, Number]
3. 校验非空，添加`required: true`
4. 定义默认值，`default: 100`
5. 自定义类型，例如代码中的Author类

```html
 <div id="app">
    <h3>这里是父组件</h3>
    <child-component :title="title" :is-published="isPublished" :author="author">
    </child-component>
</div>
<script>
    class Author {
        constructor(name, age) {
            this.name = name;
            this.age = age;
        }
    }
    Vue.component('child-component', {
        template: `
        <div>
            <h3>{{title}}</h3>
            <p>{{author.name}}</p>
            <p>喜欢：{{likes}}</p>
            <p>{{isPublished ? '已出版' : '未出版'}}</p>
        </div>
        `,
        props: {
            title: {
                type: String,
                required: true
            },
            likes: {
                type: Number,
                default: 100
            },
            isPublished: [Boolean, Number],
            author: Author
        },
        data() {
            return {}
        }
    })
    const vm = new Vue({
        el: '#app',
        data: {
            title: '试试',
            isPublished: 0,
            author: new Author('张三', 12)
        }
    });
</script>
```


## 静态或动态的prop

当传入的动态的prop值时，父组件的数据更新了，也会去更新子组件

```html
<div id="app">
    <h3>这里是父组件</h3>
    <child-component :title="title" :likes="likes" :is-published="isPublished">
    </child-component>
</div>
<script>
    Vue.component('child-component', {
        template: `
        <div>
            <h3>{{title}}</h3>
            <p>喜欢：{{likes}}</p>
            <p>{{isPublished ? '已出版' : '未出版'}}</p>
        </div>
        `,
        props: {
            title: String,
            likes: Number,
            isPublished: Boolean
        },
        data() {
            return {}
        }
    })
    const vm = new Vue({
        el: '#app',
        data: {
            title: '试试',
            likes: 3,
            isPublished: false
        },
        mounted() {
            let me = this
            setTimeout(function() {
                me.title = '我变一下'
            }, 2000)
        }
    });
</script>
```

## 单向的数据流

所有的 prop 都使得其父子 prop 之间形成了一个单向下行绑定：父级 prop 的更新会向下流动到子组件中，但是反过来则不行。这样会防止从子组件意外改变父级组件的状态，从而导致你的应用的数据流向难以理解。

额外的，每次父级组件发生更新时，子组件中所有的 prop 都将会刷新为最新的值。这意味着你不应该在一个子组件内部改变 prop。如果你这样做了，Vue 会在浏览器的控制台中发出警告。

> 试了一下，好像是没有警告的，在Vue中操作数据要特别的小心

```html
<div id="app">
    <h3>这里是父组件 {{info.title}}</h3>
    <child-component :info="info">
    </child-component>
</div>
<script>
    Vue.component('child-component', {
        template: `
        <div>
            <h3>{{info.title}}</h3>
        </div>
        `,
        props: {
            info: Object,
        },
        data() {
            return {}
        },
        mounted() {
            setTimeout(() => {
                this.info.title = '子组件要改变一下父组件的数据'
            }, 2000)
        }
    })
    const vm = new Vue({
        el: '#app',
        data: {
            info: {
                title: '我是父组件的title'
            }
        }
    });
</script>
```

## 非prop特性的传递

一个非 prop 特性是指传向一个组件，但是该组件并没有相应 prop 定义的特性。

因为显式定义的 prop 适用于向一个子组件传入信息，然而组件库的作者并不总能预见组件会被用于怎样的场景。
这也是为什么组件可以接受任意的特性，而这些特性会被添加到这个组件的根元素上。

### 替换或者合并非prop特性

```html
<div id="app">
    <h3>这里是父组件</h3>
    <child-component label="我是一个prop" class="parent" data-date-pick="activated">
    </child-component>
</div>
<script>
    Vue.component('child-component', {
        template: `
        <div class="child">
            {{label}}
        </div>
        `,
        data() {
            return {}
        },
        props: ['label']
    })
    const vm = new Vue({
        el: '#app'
    });
</script>
```

### 禁止特性继承

如果你不希望组件的根元素继承特性，你可以设置在组件的选项中设置 inheritAttrs: false。

同时配置`$attrs`（包含了父组件传递给子组件的所有特性），来进行有效的特性的管理

> 注意这里仅仅只是针对元素的属性，class还是可以照常传递和继承的

```html
<div id="app">
    <h3>这里是父组件</h3>
    <child-component 
        label="我是一个prop" 
        class="parent"
        data-name="parent"
        data-date-pick="activated">
    </child-component>
</div>
<script>
    Vue.component('child-component', {
        template: `
        <div class="child" v-bind="$attrs">
            {{label}}
        </div>
        `,
        data() {
            return {}
        },
        props: ['label'],
        inheritAttrs: false,
        mounted() {
            console.log(this.$attrs);
        }
    })
    const vm = new Vue({
        el: '#app'
    });
</script>
```

通过`v-bind`，可以将属性添加到子组件上，渲染之后的子组件的dom结构为

```html
<div data-name="parent" data-date-pick="activated" class="child parent">
    我是一个prop
</div>
```