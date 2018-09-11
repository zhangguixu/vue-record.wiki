Vue.component方法中的选项template可以接收一个selector，获取selector对应的outerHTML作为模版的内容


```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
    <script src="./lib/vue.js"></script>
    <script src="./lib/vuex.js"></script>
</head>
<body>
    <div id="app">
        <h3>这里是父组件</h3>
        <child-component></child-component>
    </div>
    <template id="child">
        <div>
            <h3>这里是子组件</h3>
        </div>
    </template>
    <script>
        Vue.component('child-component', {
            template: '#child',
            data() {
                return {}
            }
        })
        const vm = new Vue({
            el: '#app'
        });
    </script>
</body>
</html>
```