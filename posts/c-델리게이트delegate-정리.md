# C# 델리게이트(delegate) 정리

> 디벨로그에서 쓴 글 · 2026-12-01
>
> https://develog.develrocket.com/@baek2654/c-델리게이트delegate-정리

평소 공부는 어떻게든 하겠으나, 당최 정리란 걸 크게 해본 적이 없던 터라 디벨로그에 뭐라도 써야지.. 하던 게 몇 번의 시도에도 막혀서 막막하던 찰나에, 이번에 제미나이에서 코덱스로 넘어오며 이런저런 기능들을 끌어다 사용해보던 참에 공부한 내용을 정리하는데에도 도움이 많이 되겠다는 생각이 들었다.  
그래서 앞으로는 나는 질문만 하고, 그 답을 우리 덱스씨가 잘 모아 정리해서 출간해주면 그걸 보고 또 공부하고.. 질문하고.. 정리하고.. 이런 방식으로 한 번 공부해보려고 한다. 

아래는 덱스씨의 첫 작품

---

&nbsp;

C# 델리게이트 읽는 법 — Unity의 Action과 Clicked 이벤트

Unity에서 옵저버 패턴을 공부하다 버튼이 눌리면 소리를 재생하는 `AudioObserver` 예제를 만났다. `Clicked`에 `OnThingHappened`를 등록하고, 버튼이 눌리면 그 메서드가 실행되는 구조였다. 처음엔 이해하기 쉬웠다. 그런데 과제에서 `Clicked`를 `event Action<ButtonSubject>`로 바꾸고 이벤트를 발생시킬 때 `this`를 넘기라고 했다. 이때 `<ButtonSubject>`**와** `(this)`**에 왜 각각 뭔가를 적어야 하는지**, 그리고 **구독자 코드의 어느 줄을 바꿔야 하는지**가 헷갈렸다.

## 1. 바뀌는 세 줄부터 보기

1. `ButtonSubject`**의 이벤트 선언** — `public event Action Clicked;` → `public event Action<ButtonSubject> Clicked;`
2. `ButtonSubject`**의 이벤트 발생** — `Clicked?.Invoke();` → `Clicked?.Invoke(this);`
3. `AudioObserver`**의 핸들러 선언** — `void OnThingHappened()` → `void OnThingHappened(ButtonSubject sender)`

구독하는 줄은 `subjectToObserve.Clicked += OnThingHappened;`다. 여기서 `OnThingHappened`라는 이름으로 등록되는 메서드가 이제 `ButtonSubject` 하나를 받는다.

`<ButtonSubject>`는 **타입을 지정하는 자리**다. `Invoke(this)`의 `(this)`는 **실제 값을 넘기는 자리**다. `OnThingHappened(ButtonSubject sender)`의 `(ButtonSubject sender)`는 **그 값을 받을 매개변수를 선언하는 자리**다. `sender`라는 이름은 관례다. `clickedButton`으로 이름을 바꿔도 같은 값이 들어온다.

## 2. 델리게이트는 무엇인가?

**델리게이트는 정해진 호출 형태에 맞는 메서드를 담아 전달하고 호출할 수 있는 타입이다.** 담을 수 있는 메서드의 형태는 매개변수와 반환 타입으로 읽는다. 델리게이트 값은 호출 대상 메서드를 기억한다. 인스턴스 메서드라면 **어느 객체의 메서드인지**도 기억한다. 여러 대상을 연결하면 하나의 델리게이트 호출로 연결된 메서드들을 실행할 수도 있다. [Microsoft Learn — 델리게이트 사용](https://learn.microsoft.com/dotnet/csharp/programming-guide/delegates/using-delegates)

```csharp
Action<int> report = PrintScore; // 메서드를 담는다.
report(10);                     // 메서드를 실행한다.
report.Invoke(20);              // 위와 같은 호출 문법으로 20을 전달한다.

static void PrintScore(int score) => Console.WriteLine(score);

```

`Action<int>`는 델리게이트 **타입**, `report`는 그 타입의 **변수**, `PrintScore`는 담아둔 **메서드**다. `report(10)`을 실행하면 `PrintScore(10)`이 호출된다. `report = PrintScore;`에서 괄호 없이 메서드 이름을 쓰는 이유는 호출 대상을 지정하는 줄이기 때문이다.

같은 호출 형태를 이름 붙여 직접 선언할 수도 있다. `public delegate void ScoreHandler(int score);`라고 선언하면 `ScoreHandler`라는 새 델리게이트 타입이 생긴다. `ScoreHandler` 변수와 `Action<int>` 변수 모두 `PrintScore`를 담을 수 있다.

## 3. `Action`, `Action<T>`, `Func`를 메서드 선언으로 읽기

- `Action` — 입력 없이 호출하고 반환값이 없다. 예를 들어 `void PlaySound()`가 맞는다.
- `Action<ButtonSubject>` — `ButtonSubject` 하나를 받고 반환값이 없다. 예를 들어 `void HandleClick(ButtonSubject sender)`가 맞는다.
- `Action<ButtonSubject, int>` — `ButtonSubject`, `int`를 차례로 받고 반환값이 없다. 예를 들어 `void HandleClick(ButtonSubject sender, int count)`가 맞는다.
- `Func<int, bool>` — `int` 하나를 받고 `bool`을 반환한다. 예를 들어 `bool IsEven(int number)`가 맞는다.
- `Func<bool>` — 입력 없이 호출하고 `bool`을 반환한다. 예를 들어 `bool IsReady()`가 맞는다.

`Action<...>`의 꺾쇠 안은 모두 **입력 타입**이다. `Func<...>`는 **마지막 타입이 반환 타입**, 앞쪽 타입들이 입력 타입이다. 예를 들어 `Action<ButtonSubject, int>`를 보면 `void 메서드(ButtonSubject, int)`, `Func<int, bool>`을 보면 `bool 메서드(int)`로 소리 내어 읽어보면 된다. [Microsoft Learn —](https://learn.microsoft.com/dotnet/api/system.action-1) `Action<T>` · [Microsoft Learn —](https://learn.microsoft.com/dotnet/api/system.func-2) `Func<T,TResult>`

## 4. Unity 예제에서 등록과 호출을 따라가기

다음 `RaiseClick()`은 기존 `ButtonSubject`에서 클릭이 확인됐을 때 실행되는 부분을 보여주는 예시다. 실제 과제에서는 기존 클릭 처리 메서드의 이벤트 호출 줄을 바꾸면 된다.

```csharp
// ButtonSubject.cs
using System;
using UnityEngine;

public class ButtonSubject : MonoBehaviour
{
    public event Action<ButtonSubject> Clicked;

    public void RaiseClick()
    {
        Clicked?.Invoke(this);
    }
}

```

```csharp
// AudioObserver.cs
using System.Collections;
using UnityEngine;

[RequireComponent(typeof(AudioSource))]
public class AudioObserver : MonoBehaviour
{
    [SerializeField] private ButtonSubject subjectToObserve;
    [SerializeField] private float delay = 0f;
    private AudioSource source;

    private void Awake()
    {
        source = GetComponent<AudioSource>();
        if (subjectToObserve != null)
            subjectToObserve.Clicked += OnThingHappened;
    }

    public void OnThingHappened(ButtonSubject sender)
    {
        Debug.Log($"클릭을 알린 버튼: {sender.name}");
        StartCoroutine(PlayWithDelay());
    }

    private IEnumerator PlayWithDelay()
    {
        yield return new WaitForSeconds(delay);
        source.Stop();
        source.Play();
    }

    private void OnDestroy()
    {
        if (subjectToObserve != null)
            subjectToObserve.Clicked -= OnThingHappened;
    }
}

```

1. `Awake()`에서 `+= OnThingHappened`가 실행되면, `Clicked`에 **이** `AudioObserver` **객체의 핸들러**가 등록된다. 메서드가 실행되는 시점은 이벤트를 발생시킬 때다.
2. 어떤 `ButtonSubject` 객체에서 `RaiseClick()`이 실행되면, 그 메서드 안의 `this`는 **바로 그** `ButtonSubject` **객체**를 가리킨다.
3. `Clicked?.Invoke(this)`가 현재 등록된 핸들러를 호출하면서 이 객체를 인자로 전달한다. 핸들러가 하나도 없는 상태에서는 `?.` 때문에 호출을 건너뛴다.
4. `OnThingHappened(ButtonSubject sender)`에서 `sender`로 그 버튼을 받는다. 클릭을 처리하는 메서드는 `AudioObserver`에 있고, 클릭을 알린 객체는 `ButtonSubject`다.
5. `OnDestroy()`에서 `-=`로 등록을 해제한다. 이 예제는 원래 코드처럼 `Awake`부터 `OnDestroy`까지 구독한다. 활성 상태에서만 알림을 받아야 하는 컴포넌트라면 `OnEnable`에서 등록하고 `OnDisable`에서 해제하는 수명을 선택할 수 있다. [Unity Learn — 옵저버 패턴](https://learn.unity.com/tutorial/create-modular-and-maintainable-code-with-the-observer-pattern) · [Unity —](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.OnEnable.html) `OnEnable` · [Unity —](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.OnDisable.html) `OnDisable`

한 옵저버가 버튼 두 개의 `Clicked`에 같은 핸들러를 등록했다고 가정해보자. A 버튼이 이벤트를 발생시키면 `sender`는 A다. B 버튼에서 발생시키면 `sender`는 B다. `Action<ButtonSubject>`는 양쪽에서 똑같고, **호출할 때 넘긴** `this`**의 값**이 버튼을 구분해준다.

`Action<ButtonSubject>`만 바꾸고 예전 `Clicked?.Invoke()`를 두면 **호출에 필요한 인자가 빠진다.** 반대로 호출 줄까지 바꾸고 `OnThingHappened()`를 그대로 두면 **인자 하나를 받는 델리게이트에 인자를 받지 않는 메서드를 등록하려는 구독 줄**에서 오류가 난다.

### `Action`과 `event`가 각자 하는 일

`Action<ButtonSubject>`는 **핸들러의 호출 형태**를 정한다. `event`는 **이벤트를 사용하는 외부 코드에 구독과 해제 연산을 제공**한다. 위처럼 선언한 이벤트는 선언한 클래스 안에서 호출하고, 외부 `AudioObserver`는 `+=`와 `-=`로 참여한다. 그래서 발행자인 `ButtonSubject`는 소리, UI, 효과 중 무엇이 반응할지를 직접 정할 필요 없이 클릭이 일어났다는 사실과 필요한 데이터만 전달할 수 있다. [Microsoft Learn —](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/event) `event` [키워드](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/event)

여러 메서드가 등록되어 있다면 일반적인 `Action` 호출에서 등록된 순서대로 같은 인자를 받는다. 호출은 동기적으로 진행되고, 위 예제에서 기다리는 것은 핸들러가 시작한 **코루틴**이다. 핸들러에서 처리되지 않은 예외가 호출자에게 전파되면 그 뒤의 핸들러는 실행되지 않는다. [C# 언어 명세 — 델리게이트 호출](https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/delegates#216-delegate-invocation)

## 5. 같은 방법으로 처음 보는 코드 읽기

### 이벤트에서 입력이 두 개라면

```csharp
public event Action<ButtonSubject, int> Clicked;

private void NotifyClick(int clickCount)
{
    Clicked?.Invoke(this, clickCount);
}

```

`ButtonSubject` 안에 있는 이 코드를 보면 `Invoke`는 **버튼 인스턴스, 클릭 횟수** 순서로 넘긴다고 읽을 수 있다. 구독자 쪽에서 `void HandleClick(ButtonSubject sender, int count)`를 등록하면 `sender`는 `this`를, `count`는 `clickCount`를 받는다. **전달 순서는 각 자리의 위치로 정해진다.**

### 이벤트 밖에서 결과가 필요하다면

```csharp
static bool ShouldKeep(int number, Func<int, bool> test)
{
    return test(number);
}

bool keep = ShouldKeep(8, n => n % 2 == 0); // true

```

`Func<int, bool> test`는 `int`**를 받아** `bool`**을 반환하는 동작**을 매개변수로 받는다는 뜻이다. 호출자는 `n => n % 2 == 0`이라는 람다를 `test`로 넘긴다. `ShouldKeep`이 `test(number)`를 실행할 때 `8`이 `n`에 들어가고, 람다가 돌려준 `true`를 `ShouldKeep`이 반환한다. 아까는 `+=`로 메서드를 등록했고 여기서는 메서드에 인자로 전달했다. 두 경우 모두 **어떤 동작을 넘길지와 그 동작이 언제 실행될지가 코드의 서로 다른 줄에 적혀 있다.**

## 6. 코드를 보면 확인할 세 가지

1. **타입은 무엇인가?** `Action`인지 `Func`인지, 입력이 몇 개고 반환 타입이 무엇인지 읽는다.
2. **실행할 동작은 어디서 연결되는가?** `=`로 담는지, `+=`로 구독하는지, 메서드의 인자로 넘기는지 찾는다.
3. **누가 언제 어떤 값으로 호출하는가?** `?.Invoke(...)`나 `test(...)`를 찾아 각 인자를 받는 쪽 매개변수에 대응시킨다. 반환값이 있다면 어디에 쓰이는지 따라간다.

### 직접 읽어보기

1. `public event Action<ButtonSubject, int> Clicked;`에 맞는 핸들러 선언을 적어보자. `Clicked?.Invoke(this, 3);`에서 각 매개변수에 어떤 값이 들어갈까?
2. `Func<int, bool> isPositive = n => n > 0;`에서 람다가 실행되는 때는 언제일까? `bool result = isPositive(-2);`의 결과는 무엇일까?

**답**

1. 예를 들어 `void HandleClick(ButtonSubject sender, int count)`다. `sender`는 이벤트를 발생시킨 `ButtonSubject` 인스턴스이고, `count`는 `3`이다.
2. `isPositive(-2)`를 호출할 때 실행된다. `n`은 `-2`이고, `result`는 `false`다.

&nbsp;
