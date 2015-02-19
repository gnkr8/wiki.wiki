## 학습 일지
**2015.02.18**

iOS/OSX 관련해서는 개발 경험이 전무한데 책 보면서 공부하는 스타일이 아니라서 위키에 정리하면서 시작해보려고 한다. 본업 외에 취미로하는 것이 몇개 있는데 그 중 하나로 Swift 추가.

### 궁금증

첫 코드 `@IBOutlet weak var xxx: UILabel!`
* 코드를 보고 타입뒤에 붙은 `!`표시의 의미가 궁금했다. 근데 `?`표시도 무슨 의미가 있나보다.
* weak는 GC와 관련된 것 같다. 나중에 차차 알아보자.
* Outlet이 뭔지 궁금하다. XCode에서 UI 컴포넌트와 코드를 연결시킬 때 간간히 용어가 보였던 것 같다.

### 배운 것
**XCode**

* playground가 있어서 간단하게 swift를 맛볼 수 있다.
 * `!`, `?`의 차이가 궁금할 때와 같이 이런걸로 간단하게 해볼 수 있다.
* storyboard 이거 특이하다.
 * 화면 하나하나를 `scene`이라고 부르는 것 같다.
 * `scene`을 더블클릭하면 확대된다. 반대로 백그라운드를 더블클릭하면 축소된다.
* 좌측에 navigator가 뜨는데 이를 CMD+0로 show/hide 할 수 있다.
* `project navigator`부터 `report navigator`까지 `CMD+1 ~ 8` 단축키로 볼 수 있다. `CMD+0`과 함께 콤보로 화면을 넓게 쓸 수 있을 것 같다.
* 우측 끝에 `show the assistant editor`를 통해 `scene`과 관련 `ViewController`를 함께 보여주는 것 같다.(?)
* `CTRL+ALT+CMD+3` (Show the object library)를 통해 scene에 드래그&드롭으로 레이아웃을 구성할 수 있다.
 * 배치와 크기 조정을 드래그&드롭으로 가능하고 `ALT+CMD+4` (attribute inspector)로 컴포넌트에대한 속성설정이 가능해진다.
 * `scene`에 올려둔 컴포넌트(라고 부르는지는 모르겠지만)를 `CTRL`키와 함께 누르면 뭔가를 할 수 있다.
  * 컴포턴트를 클릭하고 컨트롤키와 함께 `scene` 상단, 하단, 좌측, 우측 중 하나에 위치로 드래그&드롭하면 스크린 사이즈에 관계없이 동적으로 배치될 수 있도록 `leading`, `trailing`, `top`, `bottom`을 container margin, layout guide 로 맞출 수 있다. 간편하게 된다!!!!
  * 그 외에도 뭔가 있음.
  * constraints 라고 부르는 건가? `storyboard`에 `document outline` 을 통해서도 볼 수 있다. (단축키가 없네.. Edit > Show/Hide Document Outline으로 보면 됨)
* 드래그&드롭을 통해 `scene`에 놓은 컴포넌트는 드래그&드롭을 통해 관련된 UIViewController에 outlet(?) 뭔가를 할 수 있다.
 * 우측클릭을 통해서도 볼 수 있고 설정할 수 있다.
* `OPTION`키를 누르면 `?`로 커서가 바뀌면서 코드에 커서를 가져가면 문서화된 화면을 보여준다. (좋다..!!!)

**Swift**

* `!` : exclamation mark

`swift`는 `scala`와 비슷한 점으로는 `type inference` 그외에 `!`(exclamation mark)는 Option 같은 넘이다.

오늘은 그냥 여기까지~

**2015.02.19**

오늘은 설날.

**Swift**

* swift에서 `@`으로 시작하는 경우는 `attribute`라고 부르는 것 같다. `IBOutlet attribute`인 갑다.
 * IBAction, IBOutlet은 runtime에 영향을 주는 것 같지 않다. 그냥 Xcode Builder간 연결고리 정도로 보면 되는건가 싶다.
* swift에도 anonymous function을 지원하는 것 같다.

```swift
{ (`parameters`) -> `return type` in return `statements`}
```

**sum**함수를 예로 들면

```swift
var sum = {
  (x: Int, y: Int) -> Int in return x + y
}
```

`swift`는 `higher-order function`을 지원한다. 더불어 `type inference`가 가능하니... `anonymous function` 표기법이 더 간단해진다.

타입추론이 가능해지면 파라메터의 타입과 리턴 타입을 생략할 수 있고 더욱 간단한 표기법도 가능하다.
```swift
func perform(fn: (Int, Int) -> Int) {
  return fn(20, 4)
}

perform(sum)
perform({ $0 + $1 })
perform({(x, y) in return x + y})
```

함수를 반환하는 것도 해보려고 하는데 계속 XCode가 죽어서 나중에 해보는걸로!

