## ContextMenu v1.0.0

**컨텍스트 메뉴**는 특정 앨리먼트에 마우스 오른쪽 버튼을 클릭했을 때 생성되는 메뉴입니다.  
컨텍스트 메뉴를 선택하거나 영역을 벗어난 곳을 클릭하면 메뉴가 닫힙니다.

다음 순서로 컨텍스트 메뉴를 생성해 보세요.


### 컨텍스트 메뉴 생성 방법

**[Step 1]** 다음 3개의 스크립트 파일을 아래 순서대로 페이지에 포함시킵니다. (페이지 하단에 추가 권장)

```html
....
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-floatinglayer.js"></script>
<script type="text/javascript" src="component-contextmenu.js"></script>
....
```
**[Step 2]** 컨텍스트 메뉴를 생성하는데 필요한 태그들을 추가합니다.
```html
<!-- 컨텍스트 메뉴를 띄울 태그 -->
<div id="fl"></div>

<!-- 컨텍스트 메뉴를 생성할 태그 -->
<div id="target"></div>
```

**[Step 3]** 컨텍스트 메뉴 생성에 필요한 인스턴스를 생성합니다.

```js
var menu = new tui.component.ContextMenu(document.querySelector('#fl'));
```

**[Step 4-1]** 컨텍스트 메뉴를 생성하기 위한 데이터를 세팅합니다.
 * title : `string` 각 메뉴명
 * command : `string` 각 메뉴에 대한 키 값 (옵션)
 * seperator : `boolean` 메뉴 구분자 사용 여부 (옵션)
 * menu : `Array.<object>` 각 메뉴의 서브 메뉴 (옵션)

```js
var menuData = [
    {title: 'open'},
    {separator: true},
    {
        title: 'export',
        menu: [
            {title: 'png'},
            {title: 'jpg', command: 'exportToJPG'}
        ]
    }
]
```

**[Step 4-2]** 커스텀 이벤트에 대한 콜백 함수를 선언합니다.
```js
function handleClick(e, cmd) {
    console.log(cmd); // 메뉴 데이터의 title 또는 command 값
}
```

**[Step 4-3]** 다음 매개변수를 넘겨 컨텍스트 메뉴를 생성합니다.
 * arguments[0] : `string` 컨텍스트 메뉴를 생성할 앨리먼트 셀렉터
 * arguments[1] : `function` 커스텀 이벤트 콜백 함수
 * arguments[2] : `Array` 메뉴 데이터

```js
menu.register('#target', handleClick, menuData);
```

[Sample Page](https://nhnent.github.io/tui.component.contextmenu/latest/tutorial-default.html)에서 동작을 확인할 수 있습니다.

### 컨텍스트 메뉴 제거 방법

**메뉴만 제거할 경우**
```js
menu.unregister('#target');
```

**객체를 제거할 경우**
```js
menu.destroy();
```