#### Step 7. Parameterize arrays with types

스칼라 또한 자바와 같이 `new` 키워드를 이용해서 오브젝트 또는 클래스 인스턴스를 인스턴스화할 수 있다. 객체를 생성할 때 값과 타입을 지정할 수 있다. 생성자에 오브젝트를 전달한 값으로 인스턴스를 설정한다. PiS에 나온 예제를 들어 설명하면, `val big = new java.math.BigInteger("12345")`는 BigInteger를 "12345"라는 문자열 값과 함께 인스턴스화한 코드이다.

또, 하나 이상의 타입을 명시하며 인스턴스를 타입과 함께 설정한다. 아래 코드를 보면 `greetStrings` 세개를 담을 수 있는 크기로 초기화한 스트링 배열 타입인 변수이다. 인스턴스를 각각 하나의 타입과 값으로 인스턴스를 설정할 때, 대괄호(sqaure brackets)에 타입이 오고 그 다음에 값이 따른다.
```scala
val greetStrings = new Array[String](3)
greetStrings.foreach println
```