# サブプロパティ

* [``transition-property``](https://developer.mozilla.org/ja/docs/Web/CSS/transition-property)
  * トランジションを設定するプロパティ。大抵は ``all`` 。
* [``transition-duration``](https://developer.mozilla.org/ja/docs/Web/CSS/transition-duration)
  * 変化にかける時間。``500ms`` ``2s`` など。
* [``transition-timing-function``](https://developer.mozilla.org/ja/docs/Web/CSS/transition-timing-function)
  * キーワード（``linear`` ``ease-in-out`` etc.）または
    [``<easing-function>``](https://developer.mozilla.org/ja/docs/Web/CSS/easing-function) 。
  * [Easing Functions Cheat Sheet](https://easings.net/)
* [``transition-delay``](https://developer.mozilla.org/ja/docs/Web/CSS/transition-delay)
  * 変化開始までの待ち時間。

一括指定構文はこの順で書く。

```scss
div {
    transition: <property> <duration> <timing-function> <delay>;
}
```

トランジションさせるプロパティが複数ある場合はそれぞれについて指定する。

```css
div {
  transition-property: opacity, left, top, height;
  transition-duration: 3s, 5s, 3s, 5s;
}
```

長ければ切り詰められる。

```css
div {
  transition-property: opacity, left;
  transition-duration: 3s, 5s, 2s, 1s;
}
```

（解釈）

```css
div {
  transition-property: opacity, left;
  transition-duration: 3s, 5s;
}
```

足りなければリピートされる。

```css
div {
  transition-property: opacity, left, top, height;
  transition-duration: 3s, 5s;
}
```

（解釈）

```css
div {
  transition-property: opacity, left, top, height;
  transition-duration: 3s, 5s, 3s, 5s;
}
```


# イベント

* [``transitionend``](https://developer.mozilla.org/ja/docs/Web/API/Element/transitionend_event)
  トランジション完了時。
* [``transitionrun``](https://developer.mozilla.org/ja/docs/Web/API/Element/transitionrun_event)
  トランジション開始時（ディレイ後、本当に開始したタイミング）。
* [``transitionstart``](https://developer.mozilla.org/ja/docs/Web/API/Element/transitionstart_event)
  トランジション開始時（ディレイ前、開始がかかったタイミング）。

これらは
[``TransitionEvent``](https://developer.mozilla.org/ja/docs/Web/API/TransitionEvent)
で
[``Event``](https://developer.mozilla.org/ja/docs/Web/API/Event)
に次の２つのプロパティを加えたもの。

* ``propertyName``
  トランジションしたプロパティ名。
* ``elapsedTime``
  トランジションの実行時間（ディレイ除く）。


# 資料

* [CSS トランジションの使用 - CSS: カスケーディングスタイルシート | MDN](https://developer.mozilla.org/ja/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions)

