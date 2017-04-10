Welcome to the seohee wiki!
####6.2상속
- 클래스 기반 전통적인 상속 방식
- 프로토타입을 이용한 상속 (클래스 개념 없이 객체의 프로토타입으로 상속을 구현하는 방식)

#####6.2.1프로토타입을 이용한 상속
```javascript
function create_object(o) {
	function F() {}
	F.prototype = o;
	return new F();
}
```
- 참조 : 그림 6-3
- 인자로 들어온 객체를 부모로 하는 자식객체를 생성하여 반환
- 이렇게 반환된 객체는 부모 객체의 프로퍼티에 접근할 수 있고, 자신ㅁ나의 프로퍼티를 만들 수 도 있다.
- 이렇게 프로토타입의 특성을 활요ㅗㅇ하여 상속을 구현하는것이 프로토타입 기반의 상속이다

->프로토타입 기반의 상속 예제
```javascript
var person = {
	name : "zzoon",
	getName : function() {
		return this.name;
	},
	setName : function(arg) {
		this.name = arg;
	}
};

function create_object(o) {
	function F() {};
	F.prototype = o;
	return new F();
}

var student = create_object(person);

student.setName("me");
console.log(student.getName());

```

- 자식은 자신의 메서드를 재정의 혹은 추가로 기능을 더 확장시킬수 있어야 한다.
- javascript에서는 범용적으로 extend()함수로 객체에 자신이 원한흔 객체 혹은 함수를 추가시킨다.
- 가장 유명한 라이브러리 : jQuery의 extend()함수를 살펴보자

-> jQuery 1.0의 extend 함수
```javascript
jQuery.extend = jQuery.fn.extend = function(obj , prop){
	if(!prop){prop = obj; obj = this;} //인자로 하나만 들어오면 this에 인자로 들어오는 객체의 프로퍼티를 복사함, 두개가 들어오면 첫번째 객체에 두번째 객체의 프로퍼티를 복사하겠다
    for (var i in prop) obj[i] = prop[i]; // 루프를 돌면서 prop의 프로퍼티를 obj로 복사한다.
    return obj;
}
```
- 이코드의 약점은 obj[i] = prop[i];가 얕은 복사를 의미한다는것
- 즉, 문자 혹은 숫자 리터럴등이 아닌 객체 (배열,함수 객체 포함) 인 경우 해당 객체를 복사하지 않고 참조한다
- 이는 두번째 객체의 프로퍼티가 변경되면 첫번째 객체의 프로퍼티도 같이 변경됨을 의미함
- 그러므로 보통 extend함수를 구현하는 경우 대상이 객체일 때는 깊은복사를 하는것이 일반적이다.
- 깊은 복사를 하려면 복사하려는 대상이 객체인 경우 빈 객체를 만들어 extend함수를 재귀적으로 다시 호출하는 방법을 쓴다.
- p178 note 참조 

-> 예제 6-6
```javascript
var person = {
	name : "zzoon",
	getName : function() {
		return this.name;
	},
	setName : function(arg) {
		this.name = arg;
	}
};

function create_object(o) {
	function F() {};
	F.prototype = o;
	return new F();
}

function extend(obj,prop) {
	if ( !prop ) { prop = obj; obj = this; }
	for ( var i in prop ) obj[i] = prop[i];
	return obj;
};


var student = create_object(person);

student.setName("me");
console.log(student.getName());

var added = {
	setAge : function(age) {
		this.age = age;
	},
	getAge : function() {
		return this.age;
	}
};

extend(student, added);

student.setAge(25);
console.log(student.getAge());

```
- 참조 그림 6-6
- 예제 6-6은 얕은 복사를 사용하는 extend()함수를 사용하여 student객체를 확장시켰다.

#####6.2.2 클래스 기반의 상속
->예제 6-7
```javascript
function Person(arg) {
	this.name = arg;
}

Person.prototype.getName = function() {
	return this.name;
}

Person.prototype.setName = function(value) {
	this.name = value;
}

function Student(arg) {
}

var you = new Person("iamhjoo");
Student.prototype = you;

var me = new Student("zzoon");
me.setName("zzoon");
console.log(me.getName());

```
- 참조 : 그림6-7 
- you가 부모클래스, me가 자식클래스
- me는 Person.prototype 프로퍼티에 접근할 수 있고, setName()과 getName()을 호출 할 수 있다.
- 그런데 문제가 있다 : me인스턴스를 생성할때 부모 클래스인 Person의 생성자를 호출하지 않는다
```
var me = new Student("zzon");
```
- zzon을 인자로 넘겼지만, 결국 생성된 me 객체는 빈 객체이다. setName()메서드가 호출이 되서야 me객체의 name프로퍼티가 만들어진다.
- 이렇게 부모의 생성자가 호출되지 않으면, 인스턴스의 초기화가 제대로 이루어지지 않아 문제가 발생할 수 있다.
- 이를 해결하려면 Student함수에 다음 코드를 추가해, 부모 클래스의 생성자를 호출해야한다.
```javascript
function Student(arg){
	Person.apply(this, arguments);
}
```
- Student 함수 안에서 새롭게 생성된 객체를 apply함수의 첫번째 인자로 넘겨 Person함수를 실행시킨다.
- 현재 자식클래스의 객체가 부모 클래스의 객체를 프로토타입 체인으로 직접 접근한다. 하지만 부모클래스의 인스턴스와 자식클래스의 인스턴스는 서로 독립적일 필요가 있다 (참조 그림6-8)
- 두 클래스 프로토타입 사이에 중개자를 하나 만들자

->예제 6-8
```javascript
function Person(arg) {
    this.name = arg;
}

Function.prototype.method = function(name, func) {
    this.prototype[name] = func;
}

Person.method("setName", function(value) {
    this.name = value;
});
Person.method("getName", function() {
    return this.name;
});

function Student(arg) {
}

function F() {};
F.prototype =Person.prototype;
Student.prototype = new F();
Student.prototype.constructor = Student;
Student.super = Person.prototype;

var me = new Student();
me.setName("zzoon");
console.log(me.getName());
```
-> 설명은 그림 6-9를 보며 이해하자

#### 6-3 캡슐화
- 캡슐화는 기본적으로 관련된 여러가지 정보를 하나의 틀 안에 담는것을 의미한다.
- 여기서 중요한것은 '은닉' -> java에서는 private, public 등으로 노출 여부를 결정하지만 javascript는 그런 키워드가 없다.

-> 예제 6-9
```javascript
var Person = function(arg) {
	var name = arg ? arg : "zzoon" ;

	this.getName = function() {
		return name;
	}
	this.setName = function(arg) {
		name = arg;
	}
}; 

var me = new Person();
console.log(me.getName());
me.setName("iamhjoo");
console.log(me.getName());
console.log(me.name); // undefined
```
- private 멤버로 name을 선언, public 메서드로 getName, setName선언
- this 객체의 프로퍼티르 선언하면 외부에서 new키워드로 생성한 객체로 접근할 수 있다 ?
- var로 선언된 멤벋르은 외부에서 접근 불가능
- public 메서드가 클로저 역할을 하면서 private 멤버인 name에 접근할 수 있다.

좀더 깔끔한 소스
예제 6-10
```javascript
 var Person = function(arg) { 
	var name = arg ? arg : "zzoon" ;
	
	return {
		getName : function() {
			return name;
		},
		setName : function(arg) {
			name = arg;
		}
	};
 }
 
 var me = Person(); /* or var me = new Person(); */
 console.log(me.getName());
 
```
 - 주의점 : 접근하는 privae 멤버가 객체나 배열이면 얕은 복사로 참조만을 반환하므로 사용자가 이후 이를 쉽게 변경할 수 있다.

-> 이러한 문제를 보여주는 소스
```javascript
 var ArrCreate = function(arg) { 
	var arr = [1,2,3];
	
	return {
		getArr : function() {
			return arr;
		}
	};
 }
 
 var obj = ArrCreate(); /* or var me = new Person(); */
 var arr = obj.getArr();
 arr.push(5);
 console.log(obj.getArr()); // [ 1,2,3,5 ]
 
 ```
 -> 값을 변환할수 있다는것을 보여줌 (참조 : 얕은복사는 참조가 같은것, 깊은복사는 진짜 복사 하나더하는것, 따라서 얕은복사를하면 참조값이바뀜에따라 복사한 값들이 다 같이 바뀜)
 -> 이같은 문제때문에 보통의경우, 객체를 반환하지 않고, 객체의 중요 정보를 새로운 객체에 담아 반환하는 방법을 많이 사용하는데 객체가 꼭 반환되어야 하는 경우에는 깊은 복사로 복사본을 만ㄷ르어서 반환하는 방법을 사용해라 !!
 
 
 -> 예제 6-10에서 사용자가 반환받은 객체는 Person함수 객체의 프로토타입에는 접근할수 없다는 단점이 있다 : Person을 부모로 하는 프로토타입을 이용한 상속을 구현하기 용이하지 않다는 것을 의미.
 
 ->이를 보환한 예제 6-12
 ```javascript
  var Person = function(arg) { 
	var name = arg ? arg : "zzoon" ;
	
	var Func = function() {}
	Func.prototype = {
		getName : function() {
			return name;
		},
		setName : function(arg) {
			name = arg;
		}
	};
	
	return Func;
 }();
 
 
 var me = new Person();
 console.log(me.getName());
 
 ```
 - 클ㄹ로저를 활용하여 name에 접근할 수 없게 했다. 즉시실행함수에서 반환되는 Func이 클로저가 되고 이 함수가 참조하는 name프로퍼티가 자유변수가 된다. 따라서 사용자는 name에 대한 접근이 불가하다.

