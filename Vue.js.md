# Vueコンポーネントの親から子への渡し方（props）
カスタムタグのv-bind:item-name（キャメルケース）→子へ渡す→template内で使用する

# thisはVueインスタンス本体を表す
ただ、Vueインスタンスの外で定義している関数内でthisを使っても参照できなかった。
let vm = new Vueのvmだと参照できた。

# Vue.extend(inputForm)で生成したコンポーネントを$mountすると、要素が入れ替わってしまう
```
    let inputformComponent = Vue.extend(inputForm);
    let instance = new inputformComponent();
    instance.$mount(todolist);
※todolistが消えてしまう
```
↓コード変更
```
    let inputformComponent = Vue.extend(inputForm);
    let instance = new inputformComponent();
    instance.$mount();
    todolist.append(instance.$el);
```
↓v-on:click属性をうまくレンダリングできない
```
template
    <div>
        <input type="text" size="40px">
        <input type="button" value="WIP" v-on:click="addwip">
        <input type="button" value="削除" v-on:click="deletetask">
    </div>

レンダリング後
<div>
<input type="text" size="40px">
<input type="button" value="WIP">
<input type="button" value="削除">
</div>
```

### Vueインスタンスのマウント
Vue.jsの処理は、VueインスタンスをDOM要素にマウントするところから始まる。
マウントとは、既存のDOM要素をVue.jsが生成するDOM要素に置き換えること。