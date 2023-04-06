> “Most programs today are like Egyptian pyramids with a million bricks stacked on top of each other and without structural integrity—they are simply built by brute force and thousands of slaves.”

― Alan Kay

---

## [G01]: Multiple Languages in One Source File

Today’s modern programming environments make it possible to put many different languages into a single source file. For example, a Java source file might contain snippets of XML, HTML, YAML, JavaDoc, English, JavaScript, and so on. For another example, in addition to HTML a JSP file might contain Java, a tag library syntax, English comments, Javadocs, XML, JavaScript, and so forth. This is confusing at best and carelessly sloppy at worst.The ideal is for a source file to contain one, and only one, language. Realistically, we will probably have to use more than one. But we should take pains to minimize both the number and extent of extra languages in our source files.

<br>
<details> 
  <summary><b>[G01]: Несколько языков в одном исходном файле<b></summary>
<hr>

   Современные среды программирования позволяют объединять в одном исходном файле код, написанный на разных языках. Например, исходный файл на языке Java может содержать вставки XML, HTML, YAML, JavaDoc, English, JavaScript и т. д. Или, скажем, наряду с кодом HTML в файле JSP может присутствовать код Java, синтаксис библиотеки тегов, комментарии на английском языке, комментарии Javadoc, XML, JavaScript и т. д. В лучшем случае результат получается запутанным, а в худшем — неаккуратным и ненадежным.

В идеале исходный файл должен содержать код на одном — и только одном! — языке. На практике без смешения языков обойтись, скорее всего, не удастся. Но по крайней мере следует свести к минимуму как количество, так и объем кода на дополнительных языках в исходных файлах.
</details>

<br>
<details> 
  <summary><b>[G01]: Декілька мов в одному вихідному файлі<b></summary>
<hr>

   Сучасні середовища програмування дозволяють об'єднувати в одному вихідному файлі код, написаний різними мовами. Наприклад, вихідний файл на мові Java може містити вставки XML, HTML, YAML, JavaDoc, English, JavaScript тощо. Або, скажімо, поряд з кодом HTML у файлі JSP може бути код Java, синтаксис бібліотеки тегів, коментарі англійською мовою , коментарі Javadoc, XML, JavaScript і т. д. У кращому випадку результат виходить заплутаним, а в гіршому – неакуратним та ненадійним.

В ідеалі вихідний файл повинен містити код на одному – і лише на одному! - Мовою. Насправді без змішання мов обійтися, швидше за все, не вдасться. Але принаймні слід звести до мінімуму як кількість, так і обсяг коду додатковими мовами у вихідних файлах.
</details>

---

## [G02]: Obvious Behavior Is Unimplemented

Following "The Principle of Least Surprise", any function or class should implement the behaviors that another programmer could reasonably expect.  When an obvious behavior is not implemented, readers and users of the code can no longer depend on their intuition about function names. They lose their trust in the original author and must fall back on reading the details of the code.

<details> 
  <summary><b>Example .java<b></summary>

A function that translates the name of a day to an **enum** that represents the day. 
```java
Day day = DayDate.StringToDay(String dayName);
```
We would expect the string **"Monday"** to be translated to **Day.MONDAY**. We would also expect the common abbreviations to be translated, and we would expect the function to ignore case.
</details>

<br>
<details> 
  <summary><b>[G02]: Очевидное поведение не реализовано<b></summary>
<hr>

Согласно "принципу наименьшего удивления", любая функция или класс должны реализовать то поведение, которого от них вправе ожидать программист. Если очевидное поведение не реализовано, читатели и пользователи кода перестают полагаться на свою интуицию в отношении имен функций. Они теряют доверие к автору кода и им приходится разбираться во всех подробностях реализации.

<details> 
  <summary><b>Пример .java<b></summary>

Имеется функция, которая преобразует название дня недели в элемент **перечисления**, представляющий этот день.

```java
Day day = DayDate.StringToDay(String dayName);
```
Логично ожидать, что строка **"Monday"** будет преобразована в **Day.MONDAY**. Также можно ожидать, что будут поддерживаться стандартные сокращения дней недели, а регистр символов будет игнорироваться.
</details>
</details>

<br>
<details> 
  <summary><b>[G02]: Очевидна поведінка не реалізована<b></summary>
<hr>

Згідно з "принципом найменшого подиву", будь-яка функція або клас повинні реалізувати ту поведінку, на яку від них вправі чекати програміст. Якщо очевидна поведінка не реалізована, читачі та користувачі коду перестають покладатися на свою інтуїцію щодо імен функцій. Вони втрачають довіру до автора коду і їм доводиться розумітися на всіх подробицях реалізації.

<details> 
  <summary><b>Приклад .java<b></summary>

Є функція, яка перетворює назву дня тижня елемент **перерахування**, що представляє цей день.

```java
Day day = DayDate.StringToDay(String dayName);
```
Логічно очікувати, що рядок **"Monday"** буде перетворено на **Day.MONDAY**. Також очікується, що будуть підтримуватися стандартні скорочення днів тижня, а регістр символів ігноруватиметься.
</details>
</details>

---

## [G03]: Incorrect Behavior at the Boundaries

It seems obvious to say that code should behave correctly. The problem is that we seldom realize just how complicated correct behavior is. Developers often write functions that they think will work, and then trust their intuition rather than going to the effort to prove that their code works in all the corner and boundary cases.

There is no replacement for due diligence. Every boundary condition, every corner case, every quirk and exception represents something that can confound an elegant and intuitive algorithm. *Don’t rely on your intuition*. Look for every boundary condition and write a test for it.

<br>
<details> 
  <summary><b>[G03]: Некорректное граничное поведение<b></summary>
<hr>

Код должен работать правильно — вроде бы очевидное утверждение. Беда в том, что мы редко понимаем, насколько сложным бывает правильное поведение. Разработчики часто пишут функции, которые в их представлении работают, а затем доверяются своей интуиции вместо того, чтобы тщательно проверить работоспособность своего кода во всех граничных и особых ситуациях.

Усердие и терпение ничем не заменить. Каждая граничная ситуация, каждый необычный и особый случай способны нарушить работу элегантного и интуитивного алгоритма. *Не полагайтесь на свою интуицию*. Найдите каждое граничное условие и напишите для него тест.
</details>

<br>
<details> 
  <summary><b>[G03]: Некоректна гранична поведінка<b></summary>
<hr>

Код має працювати правильно — начебто очевидне твердження. Погано те, що ми рідко розуміємо, наскільки складною буває правильна поведінка. Розробники часто пишуть функції, які у їхньому поданні працюють, а потім довіряються своїй інтуїції замість того, щоб ретельно перевірити працездатність свого коду у всіх граничних та особливих ситуаціях.

Старанність та терпіння нічим не замінити. Кожна гранична ситуація, кожен незвичайний та особливий випадок здатні порушити роботу елегантного та інтуїтивного алгоритму. *Не покладайтеся на свою інтуїцію*. Знайдіть кожну граничну умову та напишіть для нього тест.
</details>

---

## [G04]: Overridden Safeties

It is risky to override safeties. Exerting manual control over **serialVersionUID** may be necessary, but it is always risky. Turning off certain compiler warnings (or all warnings!) may help you get the build to succeed, but at the risk of endless debugging sessions. Turning off failing tests and telling yourself you’ll get them to pass later is as bad as pretending your credit cards are free money.

<br>
<details> 
  <summary><b>[G04]: Отключенные средства безопасности<b></summary>
<hr>

Отключать средства безопасности рискованно. Ручное управление **serialVersionUID** бывает необходимо, но оно всегда сопряжено с риском. Иногда отключение
некоторых (или всех!) предупреждений компилятора позволяет успешно построить программу, но при этом вы рискуете бесконечными отладочными сеансами. Не отключайте сбойные тесты, обещая себе, что вы заставите их проходить позднее, — это так же неразумно, как считать кредитную карту источником бесплатных денег.
</details>

<br>
<details> 
  <summary><b>[G04]: Відключені засоби безпеки<b></summary>
<hr>

Вимикати засоби безпеки ризиковано. Ручне керування **serialVersionUID** буває необхідним, але воно завжди пов'язане з ризиком. Іноді вимкнення
деяких (або всіх!) попереджень компілятора дозволяє успішно побудувати програму, але при цьому ви ризикуєте нескінченними сеансами налагодження. Не відключайте збійні тести, обіцяючи собі, що ви змусите їх проходити пізніше, це так само нерозумно, як вважати кредитну картку джерелом безкоштовних грошей.
</details>

---

## [G05]: Duplication

Every time you see duplication in the code, it represents a missed opportunity for abstraction. That duplication could probably become a subroutine or perhaps another class outright. By folding the duplication into such an abstraction, you increase the vocabulary of the language of your design. Other programmers can use the abstract facilities you create. Coding becomes faster and less error prone because you have raised the abstraction level.

The most obvious form of duplication is when you have clumps of identical code that look like some programmers went wild with the mouse, pasting the same code over and over again. These should be replaced with simple methods. 

A more subtle form is the **switch/case** or **if/else** chain that appears again and again in various modules, always testing for the same set of conditions. These should be replaced with polymorphism.

Still more subtle are the modules that have similar algorithms, but that don’t share similar lines of code. This is still duplication and should be addressed by using the TEMPLATE METHOD, or STRATEGY  pattern.

Indeed, most of the design patterns that have appeared in the last fifteen years are simply well-known ways to eliminate duplication. So too the Codd Normal Forms are a strategy for eliminating duplication in database schemae. OO itself is a strategy for organizing modules and eliminating duplication. Not surprisingly, so is structured programming. 

Find and eliminate duplication wherever you can.

<br>
<details> 
  <summary><b>[G05]: Дублирование<b></summary>
<hr>

Каждый раз, когда в программе встречается повторяющийся код, он указывает на упущенную возможность для абстракции. Возможно, дубликат мог бы стать
функцией или даже отдельным классом. «Сворачивая» дублирование в подобные абстракции, вы расширяете лексикон языка программирования. Другие программисты могут воспользоваться созданными вами абстрактными концепциями. Повышение уровня абстракции ускоряет программирование и снижает вероятность ошибок.

Простейшая форма дублирования — куски одинакового кода. Программа выглядит так, словно у программиста дрожат руки, и он снова и снова вставляет один
и тот же фрагмент. Такие дубликаты заменяются простыми методами. 

Менее тривиальная форма дублирования — цепочки **switch/case** или **if/else**, снова и снова встречающиеся в разных модулях и всегда проверяющие одинаковые наборы условий. Вместо них надлежит применять полиморфизм.

Еще сложнее модули со сходными алгоритмами, но содержащие похожих строк кода. Однако дублирование присутствует и в этом случае. Проблема решается применением паттернов ШАБЛОННЫЙ МЕТОД или СТРАТЕГИЯ [GOF].

В сущности, большинство паттернов проектирования, появившихся за последние 15 лет, представляет собой хорошо известные способы борьбы с дублированием. Нормальные формы Кодда устраняют дублирование в схемах баз данных. Само объектно-ориентированное программирование может рассматриваться как стратегия модульной организации кода и устранения дубликатов. Естественно, это относится и к структурному программированию.

Ищите и устраняйте дубликаты повсюду, где это возможно.
</details>

<br>
<details> 
  <summary><b>[G05]: Дублювання<b></summary>
<hr>

Щоразу, коли в програмі зустрічається код, що повторюється, він вказує на втрачену можливість для абстракції. Можливо, дублікат міг би стати
функцією чи навіть окремим класом. "Згортаючи" дублювання в подібні абстракції, ви розширюєте лексикон мови програмування. Інші програмісти можуть скористатися створеними вами абстрактними концепціями. Підвищення рівня абстракції прискорює програмування та знижує ймовірність помилок.

Найпростіша форма дублювання - шматки однакового коду. Програма виглядає так, ніби у програміста тремтять руки, і він знову і знову вставляє один
і той самий фрагмент. Такі дублікати замінюються простими методами. 

Менш тривіальна форма дублювання — ланцюжки **switch/case** чи **if/else**, які знову і знову зустрічаються в різних модулях і завжди перевіряють однакові набори умов. Замість них слід застосовувати поліморфізм.

Ще складніші модулі зі схожими алгоритмами, але які містять схожих рядків коду. Однак дублювання є і в цьому випадку. Проблема вирішується застосуванням патернів ШАБЛОННИЙ МЕТОД або СТРАТЕГІЯ [GOF].

По суті, більшість патернів проектування, що з'явилися за останні 15 років, є добре відомими способами боротьби з дублюванням. Нормальні форми Кодда усувають дублювання у схемах баз даних. Саме об'єктно-орієнтоване програмування може розглядатися як стратегія модульної організації коду та усунення дублікатів. Звичайно, це стосується і структурного програмування.

Шукайте та усувайте дублікати всюди, де це можливо.
</details>

---

## [G06]: Code at Wrong Level of Abstraction

It is important to create abstractions that separate higher level general concepts from lower level detailed concepts. Sometimes we do this by creating abstract classes to hold the higher level concepts and derivatives to hold the lower level concepts. When we do this, we need to make sure that the separation is complete. We want *all* the lower level concepts to be in the derivatives and *all* the higher level concepts to be in the base class.

Constants, variables, or utility functions that pertain only to the detailed implementation should not be present in the base class. The base class should know nothing about them.

This rule also pertains to source files, components, and modules. Good software design requires that we separate concepts at different levels and place them in different containers. Sometimes these containers are base classes or derivatives and sometimes they are source files, modules, or components. Whatever the case may be, the separation needs to be complete. We don’t want lower and higher level concepts mixed together. 

<details> 
  <summary><b>Example .java<b></summary>

```java
public interface Stack {
    Object pop() throws EmptyException;
    void push(Object o) throws FullException;
    double percentFull();
    class EmptyException extends Exception {}
    class FullException extends Exception {}
}
```

The **percentFull** function is at the wrong level of abstraction. Although there are many implementations of **Stack** where the concept of _fullness_ is reasonable, there are other implementations that simply _could not know_ how full they are. So the function would be better placed in a derivative interface such as **BoundedStack**.

Perhaps you are thinking that the implementation could just return zero if the stack were boundless. The problem with that is that no stack is truly boundless. You cannot really prevent an **OutOfMemoryException** by checking for 
```java
stack.percentFull() < 50.0.
```
Implementing the function to return 0 would be telling a lie.
</details>

The point is that you cannot lie or fake your way out of a misplaced abstraction. Isolating abstractions is one of the hardest things that software evelopers do, and there is no quick fix when you get it wrong.

<br>
<details> 
  <summary><b>[G06]: Код на неверном уровне абстракции<b></summary>
  <hr>

   В программировании важную роль играют абстракции, отделяющие высокоуровневые общие концепции от низкоуровневых подробностей. Иногда эта задача решается созданием абстрактных классов, содержащих высокоуровневые концепции, и производных классов, в которых хранятся низкоуровневые концепции. Действуя подобным образом, необходимо позаботиться о том, чтобы разделение было полным. Все низкоуровневые концепции должны быть сосредоточены в производных классах, а все высокоуровневые концепции объединяются в базовом классе.

Константы, переменные и вспомогательные функции, относящиеся только к конкретной реализации, исключаются из базового класса. Базовый класс не должен ничего знать о них.

Правило также относится к исходным файлам, компонентам и модулям. Качественное проектирование требует, чтобы концепции разделялись на разных уровнях и размещались в разных контейнерах. Иногда такими контейнерами являются базовые и производные классы; в других случаях это могут быть исходные файлы, модули или компоненты. Но какое бы решение ни было выбрано в конкретном случае, разделение должно быть полным. Высокоуровневые и низкоуровневые концепции не должны смешиваться.

<details> 
  <summary><b>Пример .java<b></summary>

```java
public interface Stack {
    Object pop() throws EmptyException;
    void push(Object o) throws FullException;
    double percentFull();
    class EmptyException extends Exception {}
    class FullException extends Exception {}
}
```

Функция **percentFull** находится на неверном уровне абстракции. Существует много реализаций стека, в которых концепция заполнения выглядит разумно, однако другие реализации могут _не знать_, до какой степени заполнен стек. Следовательно, эта функция должна располагаться в производном интерфейсе — например, **BoundedStack**.


Возможно, вы думаете, что для неограниченного стека реализация может просто вернуть 0? Проблема в том, что абсолютно неограниченного стека не существует. Вам не удастся предотвратить исключение **OutOfMemoryException**, проверив условие
```java
stack.percentFull() < 50.0.
```
Если ваша реализация функции возвращает 0, то она попросту врет.
</details>

Суть в том, что ложь и фикции не способны компенсировать неверного размещения абстракций. Разделение абстракций — одна из самых сложных задач, решаемых разработчиками. Если выбор сделан неверно, не надейтесь, что вам удастся найти простое обходное решение.
</details>
</details>

<br>
<details> 
  <summary><b>[G06]: Код на неправильному рівні абстракції<b></summary>
  <hr>

   У програмуванні важливу роль відіграють абстракції, що відокремлюють загальні високорівневі концепції від низькорівневих подробиць. Іноді це завдання вирішується створенням абстрактних класів, що містять високорівневі концепції, та похідних класів, у яких зберігаються низькорівневі концепції. Діючи таким чином, необхідно подбати про те, щоб поділ був повним. Усі низькорівневі концепції мають бути зосереджені у похідних класах, проте високорівневі концепції об'єднуються у базовому класі.

Константи, змінні та допоміжні функції, що стосуються лише конкретної реалізації, виключаються з базового класу. Базовий клас не повинен нічого знати про них.

Правило також відноситься до вихідних файлів, компонентів та модулів. Якісне проектування вимагає, щоб концепції поділялися на різних рівнях та розміщувалися у різних контейнерах. Іноді такими контейнерами є базові та похідні класи; в інших випадках це можуть бути вихідні файли, модулі чи компоненти. Але яке б рішення не було обрано у конкретному випадку, поділ має бути повним. Високорівневі та низькорівневі концепції не повинні змішуватись.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public interface Stack {
    Object pop() throws EmptyException;
    void push(Object o) throws FullException;
    double percentFull();
    class EmptyException extends Exception {}
    class FullException extends Exception {}
}
```

Функція **percentFull** знаходиться на неправильному рівні абстракції. Існує багато реалізацій стека, в яких концепція заповнення виглядає розумно, проте інші реалізації можуть не знати, наскільки заповнений стек. Отже, ця функція повинна розташовуватися у похідному інтерфейсі, наприклад, **BoundedStack**.


Можливо, ви вважаєте, що для необмеженого стека реалізація може просто повернути 0? Проблема в тому, що абсолютно необмеженого стеку немає. Вам не вдасться запобігти виключенню **OutOfMemoryException**, перевіривши умову
```java
stack.percentFull() < 50.0.
```
Якщо ваша реалізація функції повертає 0, вона просто бреше.
</details>

Суть у тому, що брехня та фікції не здатні компенсувати невірного розміщення абстракцій. Поділ абстракцій — одне з найскладніших завдань, які розв'язують розробники. Якщо вибір зроблено неправильно, не сподівайтеся, що вам вдасться знайти просте обхідне рішення.
</details>
</details>

---

## [G07]: Base Classes Depending on Their Derivatives

The most common reason for partitioning concepts into base and derivative classes is so that the higher level base class concepts can be independent of the lower level derivative class concepts. Therefore, when we see base classes mentioning the names of their derivatives, we suspect a problem. In general, base classes should know nothing about their derivatives.

<details> 
  <summary><b>Exceptions</summary>

There are exceptions to this rule, of course. Sometimes the number of derivatives is strictly fixed, and the base class has code that selects between the derivatives. We see this a lot in finite state machine implementations. However, in that case the derivatives and base class are strongly coupled and always deploy together in the same _jar_ file. In the general case we want to be able to deploy derivatives and bases in different _jar_ files.

Deploying derivatives and bases in different _jar_ files and making sure the base _jar_ files know nothing about the contents of the derivative _jar_ files allow us to deploy our systems in discrete and independent components. When such components are modified, they can be redeployed without having to redeploy the base components. This means that the impact of a change is greatly lessened, and maintaining systems in the field is made much simpler.
</details>

<br>
<details> 
  <summary><b>[G07]: Базовые классы, зависящие от производных<b></summary>
<hr>

   Самая распространенная причина для разбиения концепций на базовые и производные классы состоит в том, чтобы концепции базового класса, относящиеся
к более высокому уровню, были независимы от низкоуровневых концепций производных классов. Следовательно, когда в базовом классе встречаются упоминания имен производных классов, значит, в проектировании что-то сделано не так. В общем случае базовые классы не должны ничего знать о своих производных классах.

<details> 
  <summary><b>Исключения</summary>

Конечно, у этого правила имеются свои исключения. Иногда количество производных классов жестко фиксировано, а в базовом классе присутствует код для
выбора между производными классами. Подобная ситуация часто встречается в реализациях конечных автоматов. Однако в этом случае между базовым и производными классами существует жесткая привязка, и они всегда размещаются вместе в одном файле _jar_. В общем случае нам хотелось бы иметь возможность
размещения производных и базовых классов в разных файлах _jar_.

Размещение производных и базовых классов в разных файлах _jar_, при котором базовые файлы _jar_ ничего не знают о содержимом производных файлов _jar_, позволяет организовать развертывание систем в формате дискретных, независимых компонентов. Если в такие компоненты будут внесены изменения, то они развертываются заново без необходимости повторного развертывания базовых компонентов. Такая архитектура значительно сокращает последствия от вносимых
изменений и упрощает сопровождение систем в условиях реальной эксплуатации.
</details>
</details>

<br>
<details> 
  <summary><b>[G07]: Базові класи, що залежать від похідних<b></summary>
<hr>

   Найпоширеніша причина для розбиття концепцій на базові та похідні класи полягає в тому, щоб концепції базового класу, що стосуються
до вищого рівня були незалежні від низькорівневих концепцій похідних класів. Отже, як у базовому класі зустрічаються згадки імен похідних класів, отже, у проектуванні щось зроблено негаразд. У загальному випадку базові класи не повинні нічого знати про свої похідні класи.

<details> 
  <summary><b>Винятки</summary>

Звичайно, це правило має свої винятки. Іноді кількість похідних класів жорстко фіксована, а в базовому класі є код для
вибору між похідними класами Подібна ситуація часто зустрічається у реалізаціях кінцевих автоматів. Однак у цьому випадку між базовим і похідними класами існує жорстка прив'язка, і вони розміщуються разом у одному файлі _jar_. Загалом нам хотілося б мати можливість
розміщення похідних та базових класів у різних файлах _jar_.

Розміщення похідних та базових класів у різних файлах _jar_, при якому базові файли _jar_ нічого не знають про вміст похідних файлів _jar_, дозволяє організувати розгортання систем у форматі дискретних, незалежних компонентів. Якщо такі компоненти будуть внесені зміни, вони розгортаються заново без необхідності повторного розгортання базових компонентів. Така архітектура значно скорочує наслідки від внесених
змін та спрощує супровід систем в умовах реальної експлуатації.
</details>
</details>

---

## [G08]: Too Much Information

Well-defined modules have very small interfaces that allow you to do a lot with a little. Poorly defined modules have wide and deep interfaces that force you to use many different gestures to get simple things done. A well-defined interface does not offer very many functions to depend upon, so coupling is low. A poorly defined interface provides lots of functions that you must call, so coupling is high.

Limit expose at the interfaces of their classes and modules. The fewer methods a class has, the better. The fewer variables a function knows about, the better. The fewer instance variables a class has, the better.

Hide your data. Hide your utility functions. Hide your constants and your temporaries. Don’t create classes with lots of methods or lots of instance variables. Don’t create lots of protected variables and functions for your subclasses. Concentrate on keeping interfaces very tight and very small. Help keep coupling low by limiting information.

<br>
<details> 
  <summary><b>[G08]: Слишком много информации<b></summary>
<hr>

   Хорошо определенные модули обладают компактными интерфейсами, позволяющими сделать много минимальными средствами. Для плохо определенных модулей характерны широкие, глубокие интерфейсы, которые заставляют пользователя выполнять много разных операций для решения простых задач. Хорошо определенный интерфейс предоставляет относительно небольшое количество функций, поэтому степень логической привязки при его использовании относительно невелика. Плохо определенный интерфейс предоставляет множество функций, которые необходимо вызывать, поэтому его использование сопряжено с высокой степенью логической привязки.

Ограничивайте доступ к интерфейсам своих классов и модулей. Чем меньше методов содержит класс, тем лучше. Чем меньше переменных известно функции, тем лучше. Чем меньше переменных экземпляров содержит класс, тем лучше.

Скрывайте свои данные. Скрывайте вспомогательные функции. Скрывайте константы и временные переменные. Не создавайте классы с большим количеством методов или переменных экземпляров. Не создавайте большого количества защищенных переменных и функций в субклассах. Сосредоточьтесь на создании очень компактных, концентрированных интерфейсов. Сокращайте логические привязки за счет ограничения информации.

</details>

<br>
<details> 
  <summary><b>[G08]: Занадто багато інформації<b></summary>
<hr>

   Добре певні модулі мають компактні інтерфейси, що дозволяють зробити багато мінімальними засобами. Для погано визначених модулів характерні широкі, глибокі інтерфейси, які змушують користувача виконувати багато різних операцій на вирішення простих завдань. Добре певний інтерфейс надає відносно невелику кількість функцій, тому ступінь логічної прив'язки при використанні відносно невелика. Погано певний інтерфейс надає безліч функцій, які необхідно викликати, тому його використання пов'язане з високим рівнем логічної прив'язки.

Обмежуйте доступ до інтерфейсів своїх класів та модулів. Чим менше методів містить клас, тим краще. Чим менше змінних відоме функції, тим краще. Чим менше змінних екземплярів містить клас, тим краще.

Приховуйте дані. Приховуйте допоміжні функції. Приховуйте константи та тимчасові змінні. Не створюйте класи з великою кількістю методів чи змінних екземплярів. Не створюйте велику кількість захищених змінних та функцій у субкласах. Зосередьтеся на створенні компактних, концентрованих інтерфейсів. Зменшуйте логічні прив'язки за рахунок обмеження інформації.

</details>

---

## [G09]: Dead Code

Dead code is code that isn’t executed. You find it in the body of an **if** statement that checks for a condition that can’t happen. You find it in the **catch** block of a **try** that never **throws**. You find it in little utility methods that are never called or **switch/case** conditions that never occur.

The problem with dead code is that after awhile it starts to smell. The older it is, the stronger and sourer the odor becomes. This is because dead code is not completely updated when designs change. It still _compiles_, but it does not follow newer conventions or rules. It was written at a time when the system was _different_. When you find dead code, do the right thing. Give it a decent burial. Delete it from the system.

<br>
<details> 
  <summary><b>[G09]: Мертвый код<b></summary>
<hr>

   Мертвым кодом называется код, не выполняемый в ходе работы программы. Он содержится в теле команды **if**, проверяющей невозможное условие. Он содержится в секции **catch** для блока **try**, никогда не инициирующего **исключения**. Он содержится в маленьких вспомогательных методах, которые никогда не вызываются, или в никогда не встречающихся условиях **switch/case**.

Мертвый код плох тем, что спустя некоторое время он начинает «плохо пахнуть». Чем древнее код, тем сильнее и резче запах. Дело в том, что мертвый код не обновляется при изменении архитектуры. Он _компилируется_, но не соответствует более новым конвенциям и правилам. Он был написан в то время, когда система была _другой_. Обнаружив мертвый код, сделайте то, что положено делать в таких случаях: достойно похороните его. Удалите его из системы.

</details>

<br>
<details> 
  <summary><b>[G09]: Мертвий код<b></summary>
<hr>

   Мертвим кодом називається код, який виконується під час роботи програми. Він міститься в тілі команди **if**, яка перевіряє неможливу умову. Він міститься в секції catch для блоку try, ніколи не ініціюючого виключення. Він міститься в маленьких допоміжних методах, які ніколи не викликаються, або в умовах, що ніколи не зустрічаються **switch/case**.

Мертвий код поганий тим, що через деякий час він починає «погано пахнути». Чим давніший код, тим сильніший і різкіший запах. Справа в тому, що мертвий код не оновлюється при зміні архітектури. Він компілюється, але не відповідає більш новим конвенціям і правилам. Він був написаний у той час, коли система була іншою. Виявивши мертвий код, зробіть те, що потрібно робити в таких випадках: гідно поховайте його. Видаліть його із системи.

</details>

---

## [G10]: Vertical Separation

Variables and function should be defined close to where they are used. Local variables should be declared just above their first usage and should have a small vertical scope. We don’t want local variables declared hundreds of lines distant from their usages.

Private functions should be defined just below their first usage. Private functions belong to the scope of the whole class, but we’d still like to limit the vertical distance between the invocations and definitions. Finding a private function should just be a matter of scanning downward from the first usage.

<br>
<details> 
  <summary><b>[G10]: Вертикальное разделение<b></summary>
<hr>

   Переменные и функции должны определяться вблизи от места их использования. Локальные переменные должны объявляться непосредственно перед первым
использованием и должны обладать небольшой вертикальной областью видимости. Объявление локальной переменной не должно отдаляться от места ее использования на сотню строк.

Приватные функции должны определяться сразу же после первого использования. Приватные функции принадлежат области видимости всего класса, но вертикальное расстояние между вызовами и определениями все равно должно быть минимальным. Приватная функция должна обнаруживаться простым просмотром кода от места первого использования.

</details>

<br>
<details> 
  <summary><b>[G10]: Вертикальний поділ<b></summary>
<hr>

   Змінні та функції повинні визначатися поблизу місця їх використання. Локальні змінні мають оголошуватися безпосередньо перед першим
використанням і повинні мати невелику вертикальну область видимості. Оголошення локальної змінної не повинно віддалятися від місця використання на сотню рядків.

Приватні функції повинні визначатися відразу після першого використання. Приватні функції належать області видимості всього класу, але вертикальна відстань між викликами та визначеннями все одно має бути мінімальною. Приватна функція повинна бути простим переглядом коду від місця першого використання.

</details>

---

## [G11]: Inconsistency

If you do something a certain way, do all similar things in the same way. This goes back to the principle of least surprise. Be careful with the conventions you choose, and once chosen, be careful to continue to follow them.

Simple consistency like this, when reliably applied, can make code much easier to read and modify. 

<details> 
  <summary><b>Example<b></summary>

If within a particular function you use a variable named **response** to hold an **HttpServletResponse**, then use the same variable name consistently in the other functions that use **HttpServletResponse** objects. If you name a method **processVerificationRequest**, then use a similar name, such as 
**processDeletionRequest**, for the methods that process other kinds of requests.
</details>

<br>
<details> 
  <summary><b>[G11]: Непоследовательность<b></summary>
<hr>

   Если некая операция выполняется определенным образом, то и все похожие операции должны выполняться так же. Это правило возвращает нас к «принципу наименьшего удивления». Ответственно подходите к выбору новых схем и обозначений, а если уж выбрали — продолжайте следовать им.

Последовательное соблюдение подобных схем и правил существенно упрощает чтение и модификацию кода.

<details> 
  <summary><b>Пример<b></summary>

Если в функцию включена переменная **response** для хранения данных **HttpServletResponse**, будьте последовательны и используйте такое же имя переменной в других функциях, работающих с объектами **HttpServletResponse**. Если метод называется **processVerificationRequest**, присваивайте похожие имена (например, **processDeletionRequest**) методам, обрабатывающим другие запросы. 
</details>
</details>

<br>
<details> 
  <summary><b>[G11]: Непослідовність<b></summary>
<hr>

   Якщо якась операція виконується певним чином, то всі схожі операції повинні виконуватися так само. Це правило повертає нас до «принципу найменшого подиву». Відповідально підходьте до вибору нових схем та позначень, а якщо вже вибрали - продовжуйте слідувати їм.

Послідовне дотримання подібних схем та правил суттєво спрощує читання та модифікацію коду.

<details> 
  <summary><b>Приклад<b></summary>

Якщо в функцію включена змінна **response** для зберігання даних **HttpServletResponse**, будьте послідовними та використовуйте таке ж ім'я змінної в інших функціях, що працюють з об'єктами **HttpServletResponse**. Якщо метод називається **processVerificationRequest**, надавайте схожі імена (наприклад, **processDeletionRequest**) методам, що обробляє інші запити.
</details>
</details>

---

## [G12]: Clutter

Of what use is a default constructor with no implementation? All it serves to do is clutter up the code with meaningless artifacts. Variables that aren’t used, functions that are never called, comments that add no information, and so forth. All these things are clutter and should be removed. Keep your source files clean, well organized, and free of clutter.

<br>
<details> 
  <summary><b>[G12]: Балласт<b></summary>
<hr>

   Какой прок от конструктора по умолчанию, не имеющего реализации? Он только попусту загромождает код. Неиспользуемые переменные, невызываемые функции, бессодержательные комментарии — все это бесполезный балласт, который следует удалить. Поддерживайте чистоту в своих исходных файлах, следите за их структурой и не допускайте появления балласта.
</details>

<br>
<details> 
  <summary><b>[G12]: Баласт<b></summary>
<hr>

   Яка користь від конструктора за замовчуванням, що не має реалізації? Він тільки марно захаращує код. Змінні, що не використовуються, невикликані функції, беззмістовні коментарі — все це марний баласт, який слід видалити. Підтримуйте чистоту у своїх вихідних файлах, стежте за їхньою структурою і не допускайте появи баласту.
</details>

---

## [G13]: Artificial Coupling

Things that don’t depend upon each other should not be artificially coupled. For example, general **enums** should not be contained within more specific classes because this forces the whole application to know about these more specific classes. The same goes for general purpose **static** functions being declared in specific classes. 

In general an artificial coupling is a coupling between two modules that serves no direct purpose. It is a result of putting a variable, constant, or function in a temporarily convenient, though inappropriate, location. This is lazy and careless.

Take the time to figure out where functions, constants, and variables ought to be declared. Don’t just toss them in the most convenient place at hand and then leave them there.

<br>
<details> 
  <summary><b>[G13]: Искусственные привязки<b></summary>
<hr>

   То, что не зависит друг от друга, не должно объединяться искусственными привязками. Например, обобщенные перечисления не должны содержаться в более конкретных классах, потому что в этом случае информация о конкретном классе должна быть доступна в любой точке приложения, в которой используется **перечисление**. То же относится и к **статическим** функциям общего назначения, объявляемым в конкретных классах.

В общем случае искусственной считается привязка между двумя модулями, не имеющая явной, непосредственной цели. Искусственная привязка возникает в результате размещения переменной, константы или функции во временно удобном, но неподходящем месте. Главные причины для появления искусственных привязок — лень и небрежность.

Не жалейте времени — разберитесь, где должно располагаться объявление той или иной функции, константы или переменной. Слишком часто мы размещаем их в удобном месте «под рукой», а потом оставляем там навсегда.
</details>

<br>
<details> 
  <summary><b>[G13]: Штучні прив'язки<b></summary>
<hr>

   Те, що не залежить одне від одного, не повинно поєднуватися штучними прив'язками. Наприклад, узагальнені перерахування не повинні міститися в більш конкретних класах, тому що в цьому випадку інформація про конкретний клас повинна бути доступна в будь-якій точці програми, в якій використовується перерахування. Те саме стосується і **статичних** функцій загального призначення, що оголошуються в конкретних класах.

У випадку штучної вважається прив'язка між двома модулями, яка має явної, безпосередньої мети. Штучна прив'язка виникає внаслідок розміщення змінної, константи чи функції у тимчасово зручному, але невідповідному місці. Головні причини появи штучних прив'язок — лінь і недбалість.

Не шкодуйте часу — розберіться, де повинне розміщуватися оголошення тієї чи іншої функції, константи чи змінної. Занадто часто ми розміщуємо їх у зручному місці під рукою, а потім залишаємо там назавжди.
</details>

---

## [G14]: Feature Envy

The methods of a class should be interested in the variables and functions of the class they belong to, and not the variables and functions of other classes. When a method uses accessors and mutators of some other object to manipulate the data within that object, then it _envies_ the scope of the class of that other object. It wishes that it were inside that other class so that it could have direct access to the variables it is manipulating. 

<details> 
  <summary><b>Example .java<b></summary>

```java
public class HourlyPayCalculator {
    public Money calculateWeeklyPay(HourlyEmployee e) {
        int tenthRate = e.getTenthRate().getPennies();
        int tenthsWorked = e.getTenthsWorked();
        int straightTime = Math.min(400, tenthsWorked);
        int overTime = Math.max(0, tenthsWorked - straightTime);
        int straightPay = straightTime * tenthRate;
        int overtimePay = (int)Math.round(overTime*tenthRate*1.5);
        return new Money(straightPay + overtimePay);
    }
}
```

The **calculateWeeklyPay** method reaches into the **HourlyEmployee** object to get the data on which it operates. The **calculateWeeklyPay** method _envies_ the scope of **HourlyEmployee**. It “wishes” that it could be inside **HourlyEmployee**.

All else being equal, we want to eliminate Feature Envy because it exposes the internals of one class to another. Sometimes, however, Feature Envy is a necessary evil.Consider the following:

```java
public class HourlyEmployeeReport {
    private HourlyEmployee employee ;
    public HourlyEmployeeReport(HourlyEmployee e) {
        this.employee = e;
    }
    String reportHours() {
        return String.format(
                "Name: %s\tHours:%d.%1d\n",
                employee.getName(),
                employee.getTenthsWorked()/10,
                employee.getTenthsWorked()%10);
    }
}
```
Clearly, the **reportHours** method envies the **HourlyEmployee** class. On the other hand, we don’t want **HourlyEmployee** to have to know about the format of the report. Moving that format string into the **HourlyEmployee** class would violate several principles of object oriented design. It would couple **HourlyEmployee** to the format of the report, exposing it to changes in that format.
</details>

<br>
<details> 
  <summary><b>[G14]: Функциональная зависть<b></summary>
<hr>

Для методов класса должны быть важны переменные и функции того класса, которому они принадлежат, а не переменные и функции других классов. Когда метод использует методы доступа другого объекта для манипуляций с его данными, то он _завидует_ области видимости класса этого объекта. Он словно мечтает находиться в другом классе, чтобы иметь прямой доступ к переменным, с которыми он работает.

<details> 
  <summary><b>Пример .java<b></summary>

```java
public class HourlyPayCalculator {
    public Money calculateWeeklyPay(HourlyEmployee e) {
        int tenthRate = e.getTenthRate().getPennies();
        int tenthsWorked = e.getTenthsWorked();
        int straightTime = Math.min(400, tenthsWorked);
        int overTime = Math.max(0, tenthsWorked - straightTime);
        int straightPay = straightTime * tenthRate;
        int overtimePay = (int)Math.round(overTime*tenthRate*1.5);
        return new Money(straightPay + overtimePay);
    }
}
```

Метод **calculateWeeklyPay** обращается к объекту **HourlyEmployee** за данными для обработки. Метод **calculateWeeklyPay** _завидует_ области видимости **HourlyEmployee**. Он «желает» получить доступ к внутренней реализации **HourlyEmployee**. В общем случае от функциональной зависти следует избавиться, потому что она предоставляет доступ к «внутренностям» класса другому классу. Впрочем, иногда функциональная зависть оказывается неизбежным злом. Следующий пример: 

```java
public class HourlyEmployeeReport {
    private HourlyEmployee employee ;
    public HourlyEmployeeReport(HourlyEmployee e) {
        this.employee = e;
    }
    String reportHours() {
        return String.format(
                "Name: %s\tHours:%d.%1d\n",
                employee.getName(),
                employee.getTenthsWorked()/10,
                employee.getTenthsWorked()%10);
    }
}
```

Очевидно, метод **reportHours** _завидует_ классу **HourlyEmployee**. С другой стороны, мы не хотим, чтобы класс **HourlyEmployee** знал о формате отчета. Перемещение форматной строки в класс **HourlyEmployee** нарушает некоторые принципы объектно-ориентированного проектирования. Такое размещение привязывает **HourlyEmployee** к формату отчета и делает его уязвимым для изменений в этом формате.
</details>
</details>


<br>
<details> 
  <summary><b>[G14]: Функціональна заздрість<b></summary>
<hr>

Для методів класу мають бути важливі змінні та функції того класу, якому вони належать, а не змінні та функції інших класів. Коли метод використовує методи доступу іншого об'єкта для маніпуляцій з його даними, то він заздрить області видимості класу цього об'єкта. Він ніби мріє бути в іншому класі, щоб мати прямий доступ до змінних, з якими він працює.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public class HourlyPayCalculator {
    public Money calculateWeeklyPay(HourlyEmployee e) {
        int tenthRate = e.getTenthRate().getPennies();
        int tenthsWorked = e.getTenthsWorked();
        int straightTime = Math.min(400, tenthsWorked);
        int overTime = Math.max(0, tenthsWorked - straightTime);
        int straightPay = straightTime * tenthRate;
        int overtimePay = (int)Math.round(overTime*tenthRate*1.5);
        return new Money(straightPay + overtimePay);
    }
}
```

Метод **calculateWeeklyPay** звертається до об'єкта **HourlyEmployee** за даними для обробки. Метод **calculateWeeklyPay** _заздрить_ області видимості **HourlyEmployee**. Він "бажає" отримати доступ до внутрішньої реалізації **HourlyEmployee**. У загальному випадку від функціональної заздрості слід позбутися, тому що вона надає доступ до «нутрощів» класу іншого класу. Втім, іноді функціональна заздрість виявляється неминучим злом. Наступний приклад: 

```java
public class HourlyEmployeeReport {
    private HourlyEmployee employee ;
    public HourlyEmployeeReport(HourlyEmployee e) {
        this.employee = e;
    }
    String reportHours() {
        return String.format(
                "Name: %s\tHours:%d.%1d\n",
                employee.getName(),
                employee.getTenthsWorked()/10,
                employee.getTenthsWorked()%10);
    }
}
```

Очевидно, метод **reportHours** _заздрить_ класу **HourlyEmployee**. З іншого боку, ми не хочемо, щоб клас HourlyEmployee знав про формат звіту. Переміщення форматного рядка до класу **HourlyEmployee** порушує деякі принципи об'єктно-орієнтованого проектування. Таке розміщення прив'язує **HourlyEmployee** до формату звіту та робить його вразливим до змін у цьому форматі.
</details>
</details>

---

## [G15]: Selector Arguments

There is hardly anything more abominable than a dangling **false** argument at the end of a function call. What does it mean? What would it change if it were **true**? Not only is the purpose of a selector argument difficult to remember, each selector argument combines many functions into one. Selector arguments are just a lazy way to avoid splitting a large function into several smaller functions. 
<details> 
  <summary><b>Example .java<b></summary>

```java
public int calculateWeeklyPay(boolean overtime) {
    int tenthRate = getTenthRate();
    int tenthsWorked = getTenthsWorked();
    int straightTime = Math.min(400, tenthsWorked);
    int overTime = Math.max(0, tenthsWorked - straightTime);
    int straightPay = straightTime * tenthRate;
    double overtimeRate = overtime ? 1.5 : 1.0 * tenthRate;
    int overtimePay = (int)Math.round(overTime*overtimeRate);
    return straightPay + overtimePay;
}
```

You call this function with a **true** if overtime is paid as time and a half, and with a **false** if overtime is paid as straight time. It’s bad enough that you must remember what **calculateWeeklyPay(false)** means whenever you happen to stumble across it. But the real shame of a function like this is that the author missed the opportunity to write the following:

```java
public int straightPay() {
    return getTenthsWorked() * getTenthRate();
}
public int overTimePay() {
    int overTimeTenths = Math.max(0, getTenthsWorked() - 400);
    int overTimePay = overTimeBonus(overTimeTenths);
    return straightPay() + overTimePay;
}
private int overTimeBonus(int overTimeTenths) {
    double bonus = 0.5 * getTenthRate() * overTimeTenths;
    return (int) Math.round(bonus);
}
```

Of course, selectors need not be **boolean**. They can be enums, integers, or any other type of argument that is used to select the behavior of the function. In general it is better to have many functions than to pass some code into a function to select the behavior.

</details>

<br>
<details> 
  <summary><b>[G15]: Аргументы-селекторы<b></summary>
<hr>

   Ничто так не раздражает, как висящий в конце вызова функции аргумент **false**. Зачем он здесь? Что изменится, если этот аргумент будет равен **true**? Смысл селектора трудно запомнить, но дело не только в этом — селектор указывает на объединение нескольких функций в одну. Аргументы-селекторы помогают ленивому программисту избежать разбиения большой функции на несколько меньших. 

<details> 
  <summary><b>Пример .java<b></summary>

```java
public int calculateWeeklyPay(boolean overtime) {
    int tenthRate = getTenthRate();
    int tenthsWorked = getTenthsWorked();
    int straightTime = Math.min(400, tenthsWorked);
    int overTime = Math.max(0, tenthsWorked - straightTime);
    int straightPay = straightTime * tenthRate;
    double overtimeRate = overtime ? 1.5 : 1.0 * tenthRate;
    int overtimePay = (int)Math.round(overTime*overtimeRate);
    return straightPay + overtimePay;
}
```

Функция вызывается с аргументом **true** при оплате сверхурочной работы по полуторному тарифу или с аргументом **false** при оплате по стандартному тарифу. Каждый раз, когда вы встречаете вызов **calculateWeeklyPay(false)**, вам приходится вспоминать, что он означает, и это само по себе неприятно. Но по-настоящему плохо то, что автор поленился использовать решение следующего вида:

```java
public int straightPay() {
    return getTenthsWorked() * getTenthRate();
}
public int overTimePay() {
    int overTimeTenths = Math.max(0, getTenthsWorked() - 400);
    int overTimePay = overTimeBonus(overTimeTenths);
    return straightPay() + overTimePay;
}
private int overTimeBonus(int overTimeTenths) {
    double bonus = 0.5 * getTenthRate() * overTimeTenths;
    return (int) Math.round(bonus);
}
```

Конечно, селекторы не обязаны быть логическими величинами. Это могут быть элементы перечислений, целые числа или любые другие типы аргументов, в зависимости от которых выбирается поведение функции. В общем случае лучше иметь несколько функций, чем передавать функции признак для выбора поведения.
</details>
</details>

<br>
<details> 
  <summary><b>[G15]: Аргументи-селектори<b></summary>
<hr>

   Ніщо так не дратує, як аргумент **false**, що висить в кінці виклику функції. Для чого він тут? Що зміниться, якщо цей аргумент дорівнюватиме **true**? Сенс селектора важко запам'ятати, але справа не лише в цьому — селектор вказує на об'єднання кількох функцій в одну. Аргументи-селектори допомагають лінивому програмісту уникнути розбиття великої функції на кілька менших. 

<details> 
  <summary><b>Приклад.java<b></summary>

```java
public int calculateWeeklyPay(boolean overtime) {
    int tenthRate = getTenthRate();
    int tenthsWorked = getTenthsWorked();
    int straightTime = Math.min(400, tenthsWorked);
    int overTime = Math.max(0, tenthsWorked - straightTime);
    int straightPay = straightTime * tenthRate;
    double overtimeRate = overtime ? 1.5 : 1.0 * tenthRate;
    int overtimePay = (int)Math.round(overTime*overtimeRate);
    return straightPay + overtimePay;
}
```

Функція викликається з аргументом **true** при оплаті понаднормової роботи за півторним тарифом або з аргументом **false** при оплаті за стандартним тарифом. Щоразу, коли ви зустрічаєте виклик **calculateWeeklyPay(false)**, вам доводиться згадувати, що він означає, і це неприємно. Але по-справжньому погано те, що автор полінувався використати рішення наступного виду:

```java
public int straightPay() {
    return getTenthsWorked() * getTenthRate();
}
public int overTimePay() {
    int overTimeTenths = Math.max(0, getTenthsWorked() - 400);
    int overTimePay = overTimeBonus(overTimeTenths);
    return straightPay() + overTimePay;
}
private int overTimeBonus(int overTimeTenths) {
    double bonus = 0.5 * getTenthRate() * overTimeTenths;
    return (int) Math.round(bonus);
}
```

Звичайно, селектори не повинні бути логічними величинами. Це можуть бути елементи перерахувань, цілі числа чи інші типи аргументів, залежно від яких вибирається поведінка функції. У випадку краще мати кілька функцій, ніж передавати функції ознака вибору поведінки.
</details>
</details>

---

## [G16]: Obscured Intent

We want code to be as expressive as possible. Run-on expressions, Hungarian notation, and magic numbers all obscure the author’s intent.
 
<br>
<details> 
  <summary><b>Example.java<b></summary>
<hr>

Here is the **overTimePay** function as it might have appeared:

```java
public int m_otCalc() {
    return iThsWkd * iThsRte +
            (int) Math.round(0.5 * iThsRte *
                    Math.max(0, iThsWkd - 400)
            );
}
```
Small and dense as this might appear, it’s also virtually impenetrable. 
</details>

It is worth taking the time to make the intent of our code visible to our readers.

<br>
<details> 
  <summary><b>[G16]: Непонятные намерения<b></summary>
<hr>

   Код должен быть как можно более выразительным. Слишком длинные выражения, венгерская запись, «волшебные числа» — все это скрывает намерения автора. 

<details> 
  <summary><b>Пример .java<b></summary>

Приводившаяся ранее функция **overTimePay** могла бы выглядеть и так:

```java
public int m_otCalc() {
    return iThsWkd * iThsRte +
            (int) Math.round(0.5 * iThsRte *
                    Math.max(0, iThsWkd - 400)
            );
}
```
Такая запись выглядит компактной и плотной, но разбираться в ней — сущее мучение. 
</details>

Не жалейте времени на то, чтобы сделать намерения своего кода максимально прозрачными для читателей.
</details>

<br>
<details> 
  <summary><b>[G16]: Незрозумілі наміри<b></summary>
<hr>

   Код має бути якомога виразнішим. Занадто довгі висловлювання, угорський запис, «чарівні числа» — це приховує наміри автора. 

<details> 
  <summary><b>Приклад .java<b></summary>

Функція **overTimePay**, що наводилася раніше, могла б виглядати і так:

```java
public int m_otCalc() {
    return iThsWkd * iThsRte +
            (int) Math.round(0.5 * iThsRte *
                    Math.max(0, iThsWkd - 400)
            );
}
```
Такий запис виглядає компактним і щільним, але розбиратися в ньому — мука.
</details>

Не шкодуйте часу, щоб зробити наміри свого коду максимально прозорими для читачів.
</details>

---

## [G17]: Misplaced Responsibility

One of the most important decisions a software developer can make is where to put code. The principle of least surprise comes into play here. 

<details> 
  <summary><b>Example<b></summary>

Where should the **PI** constant go? Should it be in the **Math** class? Perhaps it belongs in the **Trigonometry** class? Or maybe in the **Circle** class?

Code should be placed where a reader would naturally expect it to be. The **PI** constant should go where the trig functions are declared. The **OVERTIME_RATE** constant should be declared in the **HourlyPayCalculator** class. 
</details>

Sometimes we get “clever” about where to put certain functionality. We’ll put it in a function that’s convenient for us, but not necessarily intuitive to the reader. 

<details> 
  <summary><b>Example<b></summary>

Perhaps we need to print a report with the total of hours that an employee worked. We could sum up those hours in the code that prints the report, or we could try to keep a running total in the code that accepts time cards. 

One way to make this decision is to look at the names of the functions. Let’s say that our report module has a function named **getTotalHours**. Let’s also say that the module that accepts time cards has a **saveTimeCard** function. Which of these two functions, by it’s name, implies that it calculates the total? The answer should be obvious.

Clearly, there are sometimes performance reasons why the total should be calculated as time cards are accepted rather than when the report is printed. That’s fine, but the names of the functions ought to reflect this. For example, there should be a **computeRunningTotalOfHours** function in the timecard module. 
</details>

<br>
<details> 
  <summary><b>[G17]: Неверное размещение<b></summary>
<hr>

Одно из самых важных решений, принимаемых разработчиком, — выбор места для размещения кода. В игру вступает принцип наименьшего удивления. Код следует размещать там, где читатель ожидает его увидеть.

<details> 
  <summary><b>Пример<b></summary>

Где следует объявить константу **PI**? В классе **Math**? А может, ей место в классе **Trigonometry**? Или в классе **Circle**?

Константа PI должна находиться там, где объявляются тригонометрические функции. Константа **OVERTIME_RATE** объявляется в классе **HourlyPayCalculator**.
</details>

Иногда мы пытаемся «творчески» подойти к размещению функциональности. Мы размещаем ее в месте, удобном для нас, но это не всегда выглядит естественно для читателя кода. 

<details> 
  <summary><b>Пример<b></summary>

Предположим, потребовалось напечатать отчет с общим количеством отработанных часов. Мы можем просуммировать часы в коде, печатающем отчет, или же накапливать сумму в коде обработки учетных карточек рабочего времени.

Чтобы принять решение, можно посмотреть на имена функций. Допустим, в модуле отчетов присутствует функция с именем **getTotalHours**, а в модуле обработки учетных карточек присутствует функция **saveTimeCard**. Какая из этих двух функций, если судить по имени, наводит на мысль о вычислении суммы? Ответ очевиден.

Очевидно, по соображениям производительности сумму правильнее вычислять при обработке карточек, а не при печати отчета. Все верно, но этот факт должен быть отражен в именах функций. Например, в модуле обработки учетных карточек должна присутствовать функция **computeRunningTotalOfHours**..
</details>
</details>

<br>
<details> 
  <summary><b>[G17]: Неправильне розміщення<b></summary>
<hr>

Одне з найважливіших рішень, які приймає розробник, - вибір місця для розміщення коду. У гру входить принцип найменшого подиву. Код слід розміщувати там, де читач очікує побачити його.

<details> 
  <summary><b>Приклад<b></summary>

Де слід оголосити константу **PI**? У класі "Math"? А може, їй місце в класі Trigonometry? Або у класі **Circle**?

Константа PI повинна бути там, де оголошуються тригонометричні функції. Константа **OVERTIME_RATE** оголошується у класі **HourlyPayCalculator**.
</details>

Іноді ми намагаємось «творчо» підійти до розміщення функціональності. Ми розміщуємо її в зручному для нас місці, але це не завжди виглядає природно для читача коду.

<details> 
  <summary><b>Приклад<b></summary>

Припустимо, потрібно було надрукувати звіт із загальною кількістю відпрацьованих годин. Ми можемо підсумувати годинник у коді, що друкує звіт, або накопичувати суму в коді обробки облікових карток робочого часу.

Щоб прийняти рішення, можна переглянути імена функцій. Допустимо, у модулі звітів є функція з ім'ям **getTotalHours**, а в модулі обробки облікових карток присутня функція **saveTimeCard**. Яка з цих двох функцій, якщо судити на ім'я, наводить на думку про обчислення суми? Відповідь очевидна.

Вочевидь, з міркувань продуктивності суму правильніше обчислювати під час обробки карток, а чи не під час друку звіту. Все вірно, але цей факт має бути відображений в іменах функцій. Наприклад, у модулі обробки облікових карток має бути функція **computeRunningTotalOfHours**.
</details>
</details>

---

## [G18]: Inappropriate Static

**Math.max(double a, double b)** is a good static method. It does not operate on a single instance; indeed, it would be silly to have to say **new Math().max(a,b)** or even **a.max(b)**. All the data that **max** uses comes from its two arguments, and not from any “owning” object. More to the point, there is almost _no chance_ that we’d want **Math.max** to be polymorphic.

Sometimes, however, we write static functions that should not be static. 

<details> 
  <summary><b>Example .java<b></summary>

```java
HourlyPayCalculator.calculatePay(employee, overtimeRate)
```
Again, this seems like a reasonable static function. It doesn’t operate on any particular object and gets all it’s data from it’s arguments. However, there is a reasonable chance that we’ll want this function to be polymorphic. We may wish to implement several different algorithms for calculating hourly pay, for example, **OvertimeHourlyPayCalculator** and **StraightTimeHourlyPayCalculator**. So in this case the function should not be static. It
should be a nonstatic member function of **Employee**.

</details>

In general you should prefer nonstatic methods to static methods. When in doubt, make the function nonstatic. If you really want a function to be static, make sure that there is no chance that you’ll want it to behave polymorphically.

<br>
<details> 
  <summary><b>[G18]: Неуместные статические методы<b></summary>
<hr>

   **Math.max(double a, double b)** — хороший статический метод. Он работает не с одним экземпляром; в самом деле, запись вида **new Math().max(a,b)** или **даже a.max(b)** выглядела бы довольно глупо. Все данные, используемые **max**, берутся из двух аргументов, а не из некоего объекта-«владельца». А главное, что метод **Math.max** почти наверняка не потребуется делать полиморфным.

Но иногда мы пишем статические функции, которые статическими быть не должны. 

<details>
  <summary><b>Пример .java<b></summary>

```java
HourlyPayCalculator.calculatePay(employee, overtimeRate)
```
Эта статическая функция тоже выглядит вполне разумно. Она не работает ни с каким конкретным объектом и получает все данные из своих аргументов. Однако нельзя исключать, что эту функцию потребуется сделать полиморфной. Возможно, в будущем потребуется реализовать несколько разных алгоритмов для вычисления почасовой оплаты — скажем, **OvertimeHourlyPayCalculator** и **StraightTimeHourlyPayCalculator**. В этом случае данная функция не может быть статической. Ее следует оформить как нестатическую функцию **Employee**.

</details>

В общем случае отдавайте предпочтение нестатическим методам перед статическими. Если сомневаетесь, сделайте функцию нестатической. Если вы твердо уверены, что функция должна быть статической, удостоверьтесь в том, что от нее не потребуется полиморфное поведение.
</details>

<br>
<details> 
  <summary><b>[G18]: Недоречні статичні методи<b></summary>
<hr>

   **Math.max(double a, double b)** — добрий статичний метод. Він працює не з одним екземпляром; насправді, запис виду **new Math().max(a,b)** або **навіть a.max(b)** виглядав би досить безглуздо. Усі дані, що використовуються **max**, беруться з двох аргументів, а не з якогось об'єкта-власника. А головне, що метод **Math.max** майже напевно не потрібно робити поліморфним.

Але іноді ми пишемо статичні функції, які статичними не повинні бути.

<details>
  <summary><b>Приклад.java<b></summary>

```java
HourlyPayCalculator.calculatePay(employee, overtimeRate)
```
Ця статична функція теж виглядає цілком розумно. Вона не працює з жодним конкретним об'єктом і отримує всі дані зі своїх аргументів. Однак не можна виключати, що цю функцію потрібно зробити поліморфною. Можливо, у майбутньому потрібно буде реалізувати кілька різних алгоритмів для обчислення погодинної оплати — скажімо, **OvertimeHourlyPayCalculator** та **StraightTimeHourlyPayCalculator**. У цьому випадку ця функція не може бути статичною. Її слід оформити як нестатичну функцію **Employee**.

</details>

Загалом віддавайте перевагу нестатичним методам перед статичними. Якщо ви сумніваєтеся, зробіть функцію нестатичною. Якщо ви впевнені, що функція повинна бути статичною, переконайтеся, що від неї не вимагатиметься поліморфна поведінка.
</details>

---

## [G19]: Use Explanatory Variables

One of the more powerful ways to make a program readable is to break the calculations up into intermediate values that are held in variables with meaningful names. 

<details> 
  <summary><b>Example .java<b></summary>

```java
Matcher match = headerPattern.matcher(line);
if(match.find())
{
    String key = match.group(1);
    String value = match.group(2);
    headers.put(key.toLowerCase(), value);
}
```
</details>

The simple use of explanatory variables makes it clear that the first matched group is the key, and the second matched group is the _value_.

It is hard to overdo this. More explanatory variables are generally better than fewer. It is remarkable how an opaque module can suddenly become transparent simply by breaking the calculations up into well-named intermediate values.

<br>
<details> 
  <summary><b>[G19]: Используйте пояснительные переменные<b></summary>
<hr>

Один из самых эффективных способов улучшения удобочитаемости программы заключается в том, чтобы разбить обработку данных на промежуточные значения, хранящиеся в переменных с содержательными именами.

<details> 
  <summary><b>пример .java<b></summary>

```java
Matcher match = headerPattern.matcher(line);
if(match.find())
{
    String key = match.group(1);
    String value = match.group(2);
    headers.put(key.toLowerCase(), value);
}
```
</details>

Простое использование пояснительных переменных четко объясняет, что первое совпадение содержит ключ **key**, а второе — значение **value**.
Перестараться в применении пояснительных переменных трудно. Как правило, чем больше пояснительных переменных, тем лучше. Поразительно, насколько очевидным иногда становится самый невразумительный модуль от простого разбиения обработки данных на промежуточные значения с удачно выбранными именами.
</details>

<br>
<details> 
  <summary><b>[G19]: Використовуйте пояснювальні змінні<b></summary>
<hr>

Один з найефективніших способів поліпшення зручності читання програми полягає в тому, щоб розбити обробку даних на проміжні значення, що зберігаються в змінних з змістовними іменами.

<details> 
  <summary><b>Приклад.java<b></summary>

```java
Matcher match = headerPattern.matcher(line);
if(match.find())
{
    String key = match.group(1);
    String value = match.group(2);
    headers.put(key.toLowerCase(), value);
}
```
</details>

Просте використання пояснювальних змінних чітко пояснює, що перший збіг містить ключ **key**, а друге значення **value**.
Перестаратися у застосуванні пояснювальних змінних важко. Як правило, чим більше пояснювальних змінних, тим краще. На диво, наскільки очевидним іноді стає найнезрозуміліший модуль від простого розбиття обробки даних на проміжні значення з вдало обраними іменами.
</details>

---

## [G20]: Function Names Should Say What They Do

If you have to look at the implementation (or documentation) of the function to know what it does, then you should work to find a better name or rearrange the functionality so that it can be placed in functions with better names.

<details> 
  <summary><b>Example .java<b></summary>

```java
Date newDate = date.add(5);
```
Would you expect this to add five days to the date? Or is it weeks, or hours? Is the **date** instance changed or does the function just return a new **Date** without changing the old one? _You can’t tell from the call what the function does._

If the function adds five days to the date and changes the date, then it should be called **addDaysTo** or **increaseByDays**. If, on the other hand, the function returns a new date that is five days later but does not change the date instance, it should be called **daysLater** or **daysSince**.
</details>

<br>
<details> 
  <summary><b>[G20]: Имена функций должны описывать выполняемую операцию<b></summary>
<hr>

Если вам приходится обращаться к реализации (или документации), чтобы понять, что делает та или иная функция, постарайтесь найти более удачное имя или разбейте функциональность на меньшие функции с более понятными именами.

<details> 
  <summary><b>Пример .java<b></summary>

```java
Date newDate = date.add(5);
```
Как вы думаете, что он делает — прибавляет пять дней к **date**? А может, пять недель или часов? Изменяется ли экземпляр **Date**, или функция возвращает новое значение Date без изменения старого? _По вызову невозможно понять, что делает эта функция._

Если функция прибавляет пять дней с изменением даты, то она должна называться **addDaysTo ** или **increaseByDays**. С другой стороны, если функция возвращает новую дату, смещенную на пять дней, но не изменяет исходного экземпляра **date**, то она должна называться **daysLater** или **daysSince**.
</details>
</details>

<br>
<details> 
  <summary><b>[G20]: Імена функцій повинні описувати виконувану операцію<b></summary>
<hr>

Якщо вам доводиться звертатися до реалізації (або документації), щоб зрозуміти, що робить та чи інша функція, постарайтеся знайти вдале ім'я або розбийте функціональність на менші функції з більш зрозумілими іменами.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
Date newDate = date.add(5);
```
Як ви думаєте, що він робить – додає п'ять днів до **date**? А може, п'ять тижнів чи годин? Чи змінюється екземпляр **Date**, чи функція повертає нове значення Date без зміни старого? _За викликом неможливо зрозуміти, що робить ця функція._

Якщо функція додає п'ять днів зі зміною дати, то вона повинна називатися **addDaysTo** або **increaseByDays**. З іншого боку, якщо функція повертає нову дату, зміщену на п'ять днів, але не змінює вихідного екземпляра **date**, то вона має називатися **daysLater** чи **daysSince**.
</details>
</details>

---

## [G21]: Understand the Algorithm

Lots of very funny code is written because people don’t take the time to understand the algorithm. They get something to work by plugging in enough **if** statements and flags, without really stopping to consider what is really going on. 

Programming is often an exploration. You _think_ you know the right algorithm for something, but then you wind up fiddling with it, prodding and poking at it, until you get it to “work.” How do you know it “works”? Because it passes the test cases you can think of.

There is nothing wrong with this approach. Indeed, often it is the only way to get a function to do what you think it should. However, it is not sufficient to leave the quotation marks around the word “work.” 

Before you consider yourself to be done with a function, make sure you understand how it works. It is not good enough that it passes all the tests. You must _know_ that the solution is correct.

 Often the best way to gain this knowledge and understanding is to refactor the function into something that is so clean and expressive that it is _obvious_ how it works.

<br>
<details> 
  <summary><b>[G21]: Понимание алгоритма<b></summary>
<hr>

   Очень много странного кода пишется из-за того, что люди не утруждают себя пониманием алгоритмов. Они заставляют программу работать «грубой силой», набивая ее командами **if** и флагами, вместо того чтобы остановиться и подумать, что же в действительности происходит.

Программирование часто сопряжено с исследованиями. Вы _думаете_, что знаете подходящий алгоритм для решения задачи, но потом вам приходится возиться с ним, подправлять и затыкать щели, пока вы не заставите его «работать». А как вы определили, что он «работает»? Потому что алгоритм прошел все тесты, которые вы смогли придумать.

В этом подходе нет ничего плохого. Более того, часто только так удается заставить функцию делать то, что она должна делать (по вашему мнению). Однако ограничиться «работой» в кавычках недостаточно.

Прежде чем откладывать в сторону готовую функцию, убедитесь в том, что вы понимаете, как она работает. Прохождения всех тестов недостаточно. Вы _должны_ знать, что ваше решение правильно.

Один из лучших способов достичь этого знания и понимания — разбить функцию на фрагменты настолько чистые и выразительные, что вам станет совершенно _очевидно_, как работает данная функция.
</details>

<br>
<details> 
  <summary><b>[G21]: Розуміння алгоритму<b></summary>
<hr>

   Дуже багато дивного коду пишеться через те, що люди не турбують себе розумінням алгоритмів. Вони змушують програму працювати «грубою силою», набиваючи її командами **if** та прапорами, замість того щоб зупинитися та подумати, що ж насправді відбувається.

Програмування часто пов'язане із дослідженнями. Ви думаєте, що знаєте відповідний алгоритм для вирішення завдання, але потім вам доводиться возитися з ним, підправляти і затикати щілини, поки ви не змусите його «працювати». А як ви визначили, що він працює? Тому що алгоритм пройшов усі тести, які ви змогли вигадати.

У цьому підході нема нічого поганого. Більше того, часто тільки так вдається змусити функцію робити те, що вона має робити (на вашу думку). Однак обмежитися «роботою» у лапках недостатньо.

Перш ніж відкладати готову функцію, переконайтеся в тому, що ви розумієте, як вона працює. Проходження всіх тестів недостатньо. Ви повинні знати, що ваше рішення правильно.

Один з кращих способів досягти цього знання та розуміння – розбити функцію на фрагменти настільки чисті та виразні, що вам стане цілком очевидно, як працює дана функція.
</details>

---

## [G22]: Make Logical Dependencies Physical
If one module depends upon another, that dependency should be physical, not just logical. The dependent module should not make assumptions (in other words, logical dependencies) about the module it depends upon. Rather it should explicitly ask that module for all the information it depends upon.

<details> 
  <summary><b>Example .java<b></summary>

Imagine that you are writing a function that prints a plain text report of hours worked by employees. One class named **HourlyReporter** gathers all the data into a convenient form and then passes it to **HourlyReportFormatter** to print it.

<details> 
  <summary><b>HourlyReporter.java<b></summary>

```java
public class HourlyReporter {
    private HourlyReportFormatter formatter;
    private List<LineItem> page;
    private final int PAGE_SIZE = 55;
    public HourlyReporter(HourlyReportFormatter formatter) {
        this.formatter = formatter;
        page = new ArrayList<LineItem>();
    }
    public void generateReport(List<HourlyEmployee> employees) {
        for (HourlyEmployee e : employees) {
            addLineItemToPage(e);
            if (page.size() == PAGE_SIZE)
                printAndClearItemList();
        }
        if (page.size() > 0)
            printAndClearItemList();
    }
    private void printAndClearItemList() {
        formatter.format(page);
        page.clear();
    }
    private void addLineItemToPage(HourlyEmployee e) {
        LineItem item = new LineItem();
        item.name = e.getName();
        item.hours = e.getTenthsWorked() / 10;
        item.tenths = e.getTenthsWorked() % 10;
        page.add(item);
    }
    public class LineItem {
        public String name;
        public int hours;
        public int tenths;
    }
}
```
</details>

This code has a logical dependency that has not been physicalized. It is the constant **PAGE_SIZE**. Why should the **HourlyReporter** know the size of the page? Page size should be the responsibility of the **HourlyReportFormatter**.

The fact that PAGE_SIZE is declared in **HourlyReporter** represents a misplaced responsibility [G17] that causes HourlyReporter to assume that it knows what the page size ought to be. Such an assumption is a logical dependency. **HourlyReporter** depends on the fact that **HourlyReportFormatter** can deal with page sizes of 55. If some implementation of **HourlyReportFormatter** could not deal with such sizes, then there would be an error.

We can physicalize this dependency by creating a new method in **HourlyReportFormatter** named **getMaxPageSize()**. **HourlyReporter** will then call that function rather than using the **PAGE_SIZE** constant.
</details>

<br>
<details> 
  <summary><b>[G22]: Преобразование логических зависимостей в физические<b></summary>
<hr>

   Если один модуль зависит от другого, зависимость должна быть не только логической, но и физической. Зависимый модуль не должен делать никаких предположений (иначе говоря, создавать логические зависимости) относительно того модуля, от которого он зависит. Вместо этого он должен явно запросить у этого модуля всю необходимую информацию.

<details> 
  <summary><b>Пример .java<b></summary>

Допустим, вы пишете функцию, которая выводит текстовый отчет об отработанном времени. Класс с именем **HourlyReporter** собирает все данные в удобной форме и передает их классу **HourlyReportFormatter** для вывода.

<details> 
  <summary><b>HourlyReporter.java<b></summary>

```java
public class HourlyReporter {
    private HourlyReportFormatter formatter;
    private List<LineItem> page;
    private final int PAGE_SIZE = 55;
    public HourlyReporter(HourlyReportFormatter formatter) {
        this.formatter = formatter;
        page = new ArrayList<LineItem>();
    }
    public void generateReport(List<HourlyEmployee> employees) {
        for (HourlyEmployee e : employees) {
            addLineItemToPage(e);
            if (page.size() == PAGE_SIZE)
                printAndClearItemList();
        }
        if (page.size() > 0)
            printAndClearItemList();
    }
    private void printAndClearItemList() {
        formatter.format(page);
        page.clear();
    }
    private void addLineItemToPage(HourlyEmployee e) {
        LineItem item = new LineItem();
        item.name = e.getName();
        item.hours = e.getTenthsWorked() / 10;
        item.tenths = e.getTenthsWorked() % 10;
        page.add(item);
    }
    public class LineItem {
        public String name;
        public int hours;
        public int tenths;
    }
}
```
</details>

У этого кода имеется логическая зависимость, лишенная физического воплощения. Речь идет о константе **PAGE_SIZE**. Почему класс **HourlyReporter** должен знать размер страницы? За размер страницы должен отвечать класс **HourlyReportFormatter**.

Факт объявления **PAGE_SIZE** в **HourlyReporter** указывает на неверное размещение [G17]. Разработчик полагает, что классу **HourlyReporter** необходимо знать размер страницы. Такое предположение является логической зависимостью. Работа **HourlyReporter** зависит от того факта, что **HourlyReportFormatter** поддерживает размер страницы до 55. Если какая-то реализация **HourlyReportFormatter** не сможет работать с такими страницами, произойдет ошибка.

Чтобы создать физическое представление этой зависимости, мы можем включить в **HourlyReportFormatter** новый метод с именем **getMaxPageSize()**. В дальнейшем **HourlyReporter** вызывает эту функцию вместо того, чтобы использовать константу **PAGE_SIZE**.
</details>
</details>

<br>
<details> 
  <summary><b>[G22]: Перетворення логічних залежностей на фізичні<b></summary>
<hr>

   Якщо один модуль залежить від іншого, залежність має бути не лише логічною, а й фізичною. Залежний модуль не повинен робити жодних припущень (інакше кажучи, створювати логічні залежності) щодо модуля, від якого він залежить. Натомість він повинен явно запросити у цього модуля всю необхідну інформацію.

<details> 
  <summary><b>Приклад .java<b></summary>

Допустимо, ви пишете функцію, яка виводить текстовий звіт про відпрацьований час. Клас з ім'ям **HourlyReporter** збирає всі дані у зручній формі та передає їх класу **HourlyReportFormatter** для виведення.

<details> 
  <summary><b>HourlyReporter.java<b></summary>

```java
public class HourlyReporter {
    private HourlyReportFormatter formatter;
    private List<LineItem> page;
    private final int PAGE_SIZE = 55;
    public HourlyReporter(HourlyReportFormatter formatter) {
        this.formatter = formatter;
        page = new ArrayList<LineItem>();
    }
    public void generateReport(List<HourlyEmployee> employees) {
        for (HourlyEmployee e : employees) {
            addLineItemToPage(e);
            if (page.size() == PAGE_SIZE)
                printAndClearItemList();
        }
        if (page.size() > 0)
            printAndClearItemList();
    }
    private void printAndClearItemList() {
        formatter.format(page);
        page.clear();
    }
    private void addLineItemToPage(HourlyEmployee e) {
        LineItem item = new LineItem();
        item.name = e.getName();
        item.hours = e.getTenthsWorked() / 10;
        item.tenths = e.getTenthsWorked() % 10;
        page.add(item);
    }
    public class LineItem {
        public String name;
        public int hours;
        public int tenths;
    }
}
```
</details>

Цей код має логічна залежність, позбавлена фізичного втілення. Йдеться про константу **PAGE_SIZE**. Чому клас **HourlyReporter** повинен знати розмір сторінки? За розмір сторінки має відповідати клас **HourlyReportFormatter**.

Факт оголошення **PAGE_SIZE** у **HourlyReporter** вказує на неправильне розміщення [G17]. Розробник вважає, що класу **HourlyReporter** необхідно знати розмір сторінки. Таке припущення є логічною залежністю. Робота **HourlyReporter** залежить від того факту, що **HourlyReportFormatter** підтримує розмір сторінки до 55. Якщо якась реалізація **HourlyReportFormatter** не зможе працювати з такими сторінками, буде помилка.

Щоб створити фізичне подання цієї залежності, ми можемо включити до **HourlyReportFormatter** новий метод з ім'ям **getMaxPageSize()**. Надалі **HourlyReporter** викликає цю функцію замість використання константу **PAGE_SIZE**.
</details>
</details>

---

## [G23]: Prefer Polymorphism to If/Else or Switch/Case

First, most people use switch statements because it’s the obvious brute force solution, not because it’s the right solution for the situation. So this heuristic is here to remind us to consider polymorphism before using a switch.

Second, the cases where functions are more volatile than types are relatively rare. So every switch statement should be suspect.

I use the following “ONE SWITCH” rule: _There may be no more than one switch statement for a given type of selection. The cases in that switch statement must create polymorphic objects that take the place of other such switch statements in the rest of the system._

<br>
<details> 
  <summary><b>[G23]: Используйте полиморфизм вместо if/Else или switch/Case<b></summary>
<hr>

Во-первых, команды **switch** чаще всего используются только потому, что они представляют очевидное решение методом «грубой силы», а не самое уместное решение для конкретной ситуации. Таким образом, это эвристическое правило напоминает нам о том, что до применения **switch** следует рассмотреть возможность применения полиморфизма.

Во-вторых, ситуации, в которых состав функций менее стабилен, чем состав типов, встречаются относительно редко. Следовательно, к каждой конструкции switch следует относиться с подозрением.

Я использую правило «ОДНОЙ КОМАНДЫ SWITCH»: _для каждого типа выбора программа не должна содержать более одной команды switch. Множественные конструкции switch следует заменять полиморфными объектами._
</details>

<br>
<details> 
  <summary><b>[G23]: Використовуйте поліморфізм замість if/Else або switch/Case<b></summary>
<hr>

По-перше, команди **switch** найчастіше використовуються тільки тому, що вони представляють очевидне рішення методом «грубою сили», а не найдоречніше рішення для конкретної ситуації. Таким чином, це евристичне правило нагадує нам про те, що до застосування **switch** слід розглянути можливість застосування поліморфізму.

По-друге, ситуації, у яких склад функцій менш стабільний, ніж склад типів, трапляються щодо рідко. Отже, до кожної конструкції switch слід ставитись з підозрою.

Я використовую правило "ОДНІЙ КОМАНДИ SWITCH": _для кожного типу вибору програма не повинна містити більше однієї команди switch. Множинні конструкції switch слід замінювати поліморфними об'єктами.
</details>

---

## [G24]: Follow Standard Conventions

Every team should follow a coding standard based on common industry norms. This coding standard should specify things like where to declare instance variables; how to name classes, methods, and variables; where to put braces; and so on. The team should not need a document to describe these conventions because their code provides the examples.

Everyone on the team should follow these conventions. This means that each team member must be mature enough to realize that it doesn’t matter a whit where you put your braces so long as you all agree on where to put them.

<br>
<details> 
  <summary><b>[G24]: Соблюдайте стандартные конвенции<b></summary>
<hr>

   Все рабочие группы должны соблюдать единые стандарты кодирования, основанные на отраслевых нормах. Стандарт кодирования определяет, где объявляются переменные экземпляров; как присваиваются имена классов, методов и переменных; где размещаются фигурные скобки и т. д. Документ с явным описанием этих правил не нужен — сам код служит примером оформления.

Правила должны соблюдаться всеми участниками группы. Это означает, что каждый участник группы должен быть достаточно разумным, чтобы понимать: неважно, как именно размещаются фигурные скобки, если только все согласились размещать их одинаковым образом.
</details>

<br>
<details> 
  <summary><b>[G24]: Дотримуйтесь стандартних конвенцій<b></summary>
<hr>

   Усі робочі групи повинні дотримуватись єдиних стандартів кодування, заснованих на галузевих нормах. Стандарт кодування визначає, де оголошуються змінні екземплярів; як присвоюються імена класів, методів та змінних; де розміщуються фігурні дужки тощо. буд. Документ із явним описом цих правил не потрібен — сам код є прикладом оформлення.

Правила повинні дотримуватись усіма учасниками групи. Це означає, що кожен учасник групи повинен бути достатньо розумним, щоб розуміти: неважливо, як саме розміщуються фігурні дужки, якщо всі погодилися розміщувати їх однаковим чином.
</details>

---

## [G25]: Replace Magic Numbers with Named Constants

In general it is a bad idea to have raw numbers in your code. You should hide them behind well-named constants. 

<details> 
  <summary><b>Example<b></summary>

The number 86,400 should be hidden behind the constant **SECONDS_PER_DAY**. If you are printing 55 lines per page, then the constant 55 should be hidden behind the constant **LINES_PER_PAGE**.
</details>

Some constants are so easy to recognize that they don’t always need a named constant to hide behind so long as they are used in conjunction with very self-explanatory code.

<details> 
  <summary><b>Example .java<b></summary>

```java
double milesWalked = feetWalked/5280.0;
int dailyPay = hourlyRate * 8;
double circumference = radius * Math.PI * 2;
```
Do we really need the constants **FEET_PER_MILE**, **WORK_HOURS_PER_DAY**, and **TWO** in the above examples? Clearly, the last case is absurd. There are some formulae in which constants are simply better written as raw numbers. You might quibble about the WORK_HOURS_PER_DAY case because the laws or conventions might change. On the other hand, that formula reads so nicely with the 8 in it that I would be reluctant to add 17 extra characters to the readers’ burden. And in the **FEET_PER_MILE** case, the number 5280 is so very well known and so unique a constant that readers would recognize it even if it stood
alone on a page with no context surrounding it. 

Constants like 3.141592653589793 are also very well known and easily recognizable. However, the chance for error is too great to leave them raw. Every time someone sees 3.1415927535890793, they know that it is ***p***, and so they fail to scrutinize it. We also don’t want people using 3.14, 3.14159, 3.142, and so forth. Therefore, it is a good thing that **Math.PI** has already been defined for us.
</details>

The term “Magic Number” does not apply only to numbers. It applies to any token that has a value that is not self-describing.

<details> 
  <summary><b>Example .java<b></summary>

```java
assertEquals(7777, Employee.find(“John Doe”).employeeNumber());
```
There are two magic numbers in this assertion. The first is obviously 7777, though what it might mean is not obvious. The second magic number is "**John Doe**" and again the intent is not clear.

It turns out that "**John Doe**" is the name of employee #7777 in a well-known test database created by our team. Everyone in the team knows that when you connect to this database, it will have several employees already cooked into it with well-known values and attributes. It also turns out that "**John Doe**" represents the sole hourly employee in that test database. So this test should really read:
```java
assertEquals(
  HOURLY_EMPLOYEE_ID,
  Employee.find(HOURLY_EMPLOYEE_NAME).employeeNumber());
```
</details>

<br>
<details> 
  <summary><b>[G25]: Заменяйте «волшебные числа» именованными константами<b></summary>
<hr>

 В общем случае присутствие «сырых» чисел в коде нежелательно. Числа следует скрыть в константах с содержательными именами.

<details> 
  <summary><b>Пример<b></summary>

Число 86,400 следует скрыть в константе **SECONDS_PER_DAY**. Если в странице отчета выводится 55 строк, число 55 следует скрыть в константе **LINES_PER_ PAGE**.
</details>

Некоторые числа так легко узнаются, что их не обязательно скрывать за именованными константами — при условии, что они используются в сочетании с предельно ясным кодом.

<details> 
  <summary><b>Пример .java<b></summary>

```java
double milesWalked = feetWalked/5280.0;
int dailyPay = hourlyRate * 8;
double circumference = radius * Math.PI * 2;
```
Нужны ли константы **FEET_PER_MILE**, **WORK_HOURS_PER_DAY** и **TWO** в этих примерах? Разумеется, последний случай выглядит особенно абсурдно. В некоторых формулах константы попросту лучше воспринимаются в числовой записи. По поводу WORK_HOURS_PER_DAY можно спорить, потому что законы и нормативы могут изменяться. С другой стороны, формула с числом 8 читается настолько удобно, что мне просто не хочется нагружать читателя кода лишними 17 символами. А число 5280 — количество футов в миле — настолько хорошо известно и уникально, что читатель сразу узнает его, даже если оно будет располагаться вне какого-либо контекста.

Такие константы, как 3.141592653589793, тоже хорошо известны и легко узнаваемы. Однако вероятность ошибки слишком велика, чтобы оставлять их в числовой форме. Встречая значение 3.1415927535890793, вы сразу догадываетесь, что перед вами число ***π***, и не проверяете его. Также мы не хотим, чтобы в программах использовались сокращения 3.14, 3.14159, 3.142 и т. д. К счастью, значение **Math.PI** уже определено за нас.
</details>


Термин «волшебное число» относится не только к числам. Он распространяется на все лексемы, значения которых не являются самодокументирующимися.
<details> 
  <summary><b>Пример .java<b></summary>

Пример:
```java
assertEquals(7777, Employee.find("John Doe").employeeNumber());
```
В этом проверочном условии задействованы два «волшебных числа». Очевидно, первое — 7777, хотя его смысл далеко не так очевиден. Второе «волшебное число» — строка "**John Doe**". Ее смысл тоже выглядит весьма загадочно.

Оказывается, "**John Doe**" — имя работника с табельным номером 7777 в тестовой базе данных, созданной нашей группой. Все участники группы знают, как подключаться к этой базе данных. В базе уже хранятся тестовые записи с заранее известными значениями и атрибутами. Также выясняется, что "**John Doe**" — единственный работник с почасовой оплатой в тестовой базе данных. Следовательно, эта проверка должна выглядеть так:
```java
assertEquals(
 HOURLY_EMPLOYEE_ID,
 Employee.find(HOURLY_EMPLOYEE_NAME).employeeNumber());
```
</details>

</details>

<br>
<details> 
  <summary><b>[G25]: Замінюйте «чарівні числа» іменованими константами<b></summary>
<hr>

Загалом присутність «сирих» чисел у коді небажана. Числа слід приховати у константах із змістовними іменами.

<details> 
  <summary><b>Приклад<b></summary>

Число 86,400 слід приховати у константі **SECONDS_PER_DAY**. Якщо у сторінці звіту виводиться 55 рядків, число 55 слід приховати у константі **LINES_PER_ PAGE**.
</details>

Деякі числа так легко впізнаються, що їх не обов'язково приховувати за іменованими константами - за умови, що вони використовуються в поєднанні з ясним кодом.

<details> 
  <summary><b>Приклад.java<b></summary>

```java
double milesWalked = feetWalked/5280.0;
int dailyPay = hourlyRate * 8;
double circumference = radius * Math.PI * 2;
```
Чи потрібні константи **FEET_PER_MILE**, **WORK_HOURS_PER_DAY** та **TWO** у цих прикладах? Зрозуміло, останній випадок має особливо абсурдний вигляд. У деяких формулах константи просто краще сприймаються в числовому записі. Щодо WORK_HOURS_PER_DAY можна сперечатися, тому що закони та нормативи можуть змінюватися. З іншого боку, формула з числом 8 читається настільки зручно, що просто не хочеться навантажувати читача коду зайвими 17 символами. А число 5280 — кількість футів у милі — настільки добре відоме й унікальне, що читач одразу впізнає його, навіть якщо воно розташовуватиметься поза будь-яким контекстом.

Такі константи, як 3.141592653589793, теж добре відомі і легко впізнавані. Однак ймовірність помилки занадто велика, щоб залишати їх у числовій формі. Зустрічаючи значення 3.1415927535890793, ви відразу здогадуєтеся, що перед вами число ***π***, і не перевіряєте його. Також ми не хочемо, щоб у програмах використовувалися скорочення 3.14, 3.14159, 3.142 тощо. На щастя, значення **Math.PI** вже визначено за нас.
</details>


Термін "чарівне число" відноситься не тільки до чисел. Він поширюється на всі лексеми, значення яких не є самодокументуючими.
<details> 
  <summary><b>Приклад .java<b></summary>

Пример:
```java
assertEquals(7777, Employee.find("John Doe").employeeNumber());
```
У цій перевірочній умові задіяно два «чарівні числа». Очевидно, перше — 7777, хоча його сенс далеко не такий очевидний. Друге "чарівне число" - рядок "John Doe". Її зміст теж виглядає дуже загадково.

Виявляється, "** John Doe**" - ім'я працівника з табельним номером 7777 у тестовій базі даних, створеній нашою групою. Усі учасники групи знають, як підключатися до цієї бази даних. В базі вже зберігаються тестові записи із заздалегідь відомими значеннями та атрибутами. Також з'ясовується, що "John Doe" - єдиний працівник з погодинною оплатою в тестовій базі даних. Отже, ця перевірка має виглядати так:
```java
assertEquals(
 HOURLY_EMPLOYEE_ID,
 Employee.find(HOURLY_EMPLOYEE_NAME).employeeNumber());
```
</details>
</details>

---

## [G26]: Be Precise

Expecting the first match to be the _only_ match to a query is probably naive. Using floating point numbers to represent currency is almost criminal. Avoiding locks and/or transaction management because you don’t think concurrent update is likely is lazy at best. Declaring a variable to be an **ArrayList** when a **List** will due is overly constraining. Making all variables **protected** by default is not constraining enough.

When you make a decision in your code, make sure you make it _precisely_. Know why you have made it and how you will deal with any exceptions. Don’t be lazy about the precision of your decisions. If you decide to call a function that might return **null**, make sure you check for **null**. If you query for what you think is the only record in the database, make sure your code checks to be sure there aren’t others. If you need to deal with currency, use integers11 and deal with rounding appropriately. If there is the possibility of concurrent update, make sure you implement some kind of locking mechanism.

Ambiguities and imprecision in code are either a result of disagreements or laziness. In either case they should be eliminated. 

<br>
<details> 
  <summary><b>[G26]: Будьте точны<b></summary>
<hr>

   Наивно ожидать, что первая запись, возвращаемая по запросу, является единственной. Использовать числа c плавающей точкой для представления денежных сумм — почти преступление. Отсутствие блокировок и/или управления транзакциями только потому, что вы думаете, что одновременное обновление маловероятно — в лучшем случае халатность. Объявление переменной с типом **ArrayList** там, где более уместен тип **List** — чрезмерное ограничение. Объявление всех переменных защищенными по умолчанию — недостаточное ограничение.

Принимая решение в своем коде, убедитесь в том, что вы действуете предельно _точно_ и _аккуратно_. Знайте, почему принимается решение, и как вы собираетесь поступать с исключениями из правила. Не ленитесь обеспечивать точность своих решений. Если вы решили вызвать функцию, которая может вернуть **null** — проверьте **возвращаемое значение**. Если вы запрашиваете из базы данных запись, которая, по вашему мнению, является единственной — проверьте, не вернул ли запрос дополнительные записи. Если вам нужно работать с денежными суммами, используйте целые числа и округляйте результат по действующим правилам. Если в программе существует возможность одновременного объявления, реализуйте ту или иную разновидность блокировки. Неоднозначности и неточности в коде объясняются либо недопониманием, либо ленью. В любом случае от них следует избавиться.
</details>

<br>
<details> 
  <summary><b>[G26]: Будьте точні<b></summary>
<hr>

   Наївно очікувати, що перший запис, який повертається на запит, є єдиним. Використовувати числа з плаваючою точкою для подання грошових сум – майже злочин. Відсутність блокувань та/або керування транзакціями лише тому, що ви думаєте, що одночасне оновлення малоймовірне — у кращому разі недбалість. Оголошення змінної з типом **ArrayList** там, де доречніший тип **List** — надмірне обмеження. Оголошення всіх змінних захищеними за умовчанням – недостатнє обмеження.

Приймаючи рішення у своєму коді, переконайтеся, що ви дієте гранично _точно_ і _акуратно_. Знайте, чому приймається рішення, і як ви збираєтеся діяти з винятками з правила. Не лінуйтеся забезпечувати точність своїх рішень. Якщо ви вирішили викликати функцію, яка може повернути **null** — перевірте **повертане значення**. Якщо ви запитуєте з бази даних запис, який, на вашу думку, єдиний — перевірте, чи не повернув запит додаткові записи. Якщо вам потрібно працювати з грошовими сумами, використовуйте цілі числа та округляйте результат за чинними правилами. Якщо у програмі існує можливість одночасного оголошення, реалізуйте той чи інший різновид блокування. Неоднозначності та неточності в коді пояснюються або непорозумінням, або лінню. У будь-якому випадку їх слід позбутися.
</details>

---

## [G27]: Structure over Convention

Enforce design decisions with structure over convention. Naming conventions are good, but they are inferior to structures that force compliance. For example, **switch/cases** with nicely named enumerations are inferior to base classes with abstract methods. No one is forced to implement the **switch/case** statement the same way each time; but the base classes do enforce that concrete classes have all abstract methods implemented. 

<br>
<details> 
  <summary><b>[G27]: Структура важнее конвенций<b></summary>
<hr>

   Воплощайте архитектурные решения на уровне структуры кода; она важнее стандартов и конвенций. Содержательные имена полезны, но структура, заставляющая пользователя соблюдать установленные правила, важнее. Например, конструкции **switch/case** с хорошо выбранными именами элементов перечисления уступают базовым классам с абстрактными методами. Ничто не вынуждает пользователя применять одинаковую реализацию **switch/case** во всех случаях; с другой стороны, базовые классы заставляют его реализовать все абстрактные методы в конкретных классах.
</details>

<br>
<details> 
  <summary><b>[G27]: Структура важливіша за конвенції<b></summary>
<hr>

   Втілюйте архітектурні рішення лише на рівні структури коду; вона важливіша за стандарти та конвенції. Змістові імена корисні, але структура, яка змушує користувача дотримуватися встановлених правил, важливіше. Наприклад, конструкції **switch/case** з добре вибраними іменами елементів перерахування поступаються базовим класам з абстрактними методами. Ніщо не змушує користувача застосовувати однакову реалізацію **switch/case** у всіх випадках; з іншого боку, базові класи змушують його реалізувати всі абстрактні методи у конкретних класах.
</details>

---

## [G28]: Encapsulate Conditionals

Boolean logic is hard enough to understand without having to see it in the context of an **if** or **while** statement. Extract functions that explain the intent of the conditional.

<details> 
  <summary><b>Example .java</summary>

```java
if (shouldBeDeleted(timer))
```
is preferable to
```java
if (timer.hasExpired() && !timer.isRecurrent())
```
</details>

<br>
<details> 
  <summary><b>[G28]: Инкапсулируйте условные конструкции<b></summary>
<hr>

В булевой логике достаточно трудно разобраться и вне контекста команд **if** или **while**. Выделите в программе функции, объясняющие намерения условной конструкции. 

<details> 
  <summary><b>Пример .java</summary>

```java
if (shouldBeDeleted(timer))
```
выразительнее команды
```java
if (timer.hasExpired() && !timer.isRecurrent())
```
</details>
</details>

<br>
<details> 
  <summary><b>[G28]: Інкапсулюйте умовні конструкції<b></summary>
<hr>

У булевій логіці досить важко розібратися і поза контекстом команд **if** чи **while**. Виділіть у програмі функції, які пояснюють наміри умовної конструкції.

<details> 
  <summary><b>Приклад .java</summary>

```java
if (shouldBeDeleted(timer))
```
виразніше команди
```java
if (timer.hasExpired() && !timer.isRecurrent())
```
</details>
</details>

---

## [G29]: Avoid Negative Conditionals

Negatives are just a bit harder to understand than positives. So, when possible, conditionals should be expressed as positives. 

 <details> 
  <summary><b>Example .java</summary>

```java
if (buffer.shouldCompact())
```
is preferable to
```java
if (!buffer.shouldNotCompact())
```
</details>

<br>
<details> 
  <summary><b>[G29]: Избегайте отрицательных условий<b></summary>
<hr>

   Отрицательные условия немного сложнее для понимания, чем положительные. Таким образом, по возможности старайтесь формулировать положительные условия.
 <details> 
  <summary><b>Пример .java</summary>

```java
if (buffer.shouldCompact())
```
предпочтительнее записи
```java
if (!buffer.shouldNotCompact())
```
</details>
</details>

<br>
<details> 
  <summary><b>[G29]: Уникайте негативних умов<b></summary>
<hr>

   Негативні умови трохи складніші для розуміння, ніж позитивні. Таким чином, наскільки можна намагайтеся формулювати позитивні умови.
 <details> 
  <summary><b>Приклад.java</summary>

```java
if (buffer.shouldCompact())
```
краще запису
```java
if (!buffer.shouldNotCompact())
```
</details>
</details>

---

## [G30]: Functions Should Do One Thing

It is often tempting to create functions that have multiple sections that perform a series of operations. Functions of this kind do more than one _thing_, and should be converted into many smaller functions, each of which does one _thing_.

<details> 
  <summary><b>Example .java<b></summary>

```java
public void pay() {
    for (Employee e : employees) {
        if (e.isPayday()) {
            Money pay = e.calculatePay();
            e.deliverPay(pay);
        }
    }
}
```
This bit of code does three things. It loops over all the employees, checks to see whether each employee ought to be paid, and then pays the employee. This code would be better written as:
```java
public void pay() {
    for (Employee e : employees)
        payIfNecessary(e);
}
private void payIfNecessary(Employee e) {
    if (e.isPayday())
        calculateAndDeliverPay(e);
}
private void calculateAndDeliverPay(Employee e) {
    Money pay = e.calculatePay();
    e.deliverPay(pay);
}
```
Each of these functions does one thing.
</details>

<br>
<details> 
  <summary><b>[G30]: Функции должны выполнять одну операцию<b></summary>
<hr>

   Часто возникает искушение разделить свою функцию на несколько секций для выполнения _разных операций_. Такие функции выполняют несколько операций; их следует преобразовать в группу меньших функций, каждая из которых выполняет только одну _операцию_.

<details> 
  <summary><b>Пример .java<b></summary>

```java
public void pay() {
    for (Employee e : employees) {
        if (e.isPayday()) {
            Money pay = e.calculatePay();
            e.deliverPay(pay);
        }
    }
}
```
Эта функция выполняет сразу три операции: она перебирает всех работников; проверяет, начислены ли работнику какие-то выплаты; и наконец, производит оплату. Код лучше записать в следующем виде:

```java
public void pay() {
    for (Employee e : employees)
        payIfNecessary(e);
}
private void payIfNecessary(Employee e) {
    if (e.isPayday())
        calculateAndDeliverPay(e);
}
private void calculateAndDeliverPay(Employee e) {
    Money pay = e.calculatePay();
    e.deliverPay(pay);
}
```
Каждая из этих функций выполняет только одну операцию.
</details>

</details>

<br>
<details> 
  <summary><b>[G30]: Функції повинні виконувати одну операцію<b></summary>
<hr>

   Часто виникає спокуса розділити свою функцію на кілька секцій для виконання різних операцій. Такі функції виконують кілька операцій; їх слід перетворити на групу менших функцій, кожна з яких виконує лише одну _операцию_.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public void pay() {
    for (Employee e : employees) {
        if (e.isPayday()) {
            Money pay = e.calculatePay();
            e.deliverPay(pay);
        }
    }
}
```
Ця функція виконує відразу три операції: вона перебирає всіх працівників; перевіряє, чи нараховано працівникові якісь виплати; і, нарешті, здійснює оплату. Код краще записати у такому вигляді:

```java
public void pay() {
    for (Employee e : employees)
        payIfNecessary(e);
}
private void payIfNecessary(Employee e) {
    if (e.isPayday())
        calculateAndDeliverPay(e);
}
private void calculateAndDeliverPay(Employee e) {
    Money pay = e.calculatePay();
    e.deliverPay(pay);
}
```
Кожна з цих функцій виконує лише одну операцію.
</details>
</details>

---

## [G31]: Hidden Temporal Couplings

Temporal couplings are often necessary, but you should not hide the coupling. Structure the arguments of your functions such that the order in which they should be called is obvious.

<details> 
  <summary><b>Example .java<b></summary>

```java
public class MoogDiver {
    Gradient gradient;
    List<Spline> splines;
    public void dive(String reason) {
        saturateGradient();
        reticulateSplines();
        diveForMoog(reason);
    }
 ...
}
```
The order of the three functions is important. You must saturate the gradient before you can reticulate the splines, and only then can you dive for the moog. Unfortunately, the code does not enforce this temporal coupling. Another programmer could call **reticulateSplines** before **saturateGradient** was called, leading to an **UnsaturatedGradientException**.

A better solution is:
```java
public class MoogDiver {
    Gradient gradient;
    List<Spline> splines;
    public void dive(String reason) {
        Gradient gradient = saturateGradient();
        List<Spline> splines = reticulateSplines(gradient);
        diveForMoog(splines, reason);
    }
 ...
}
```
This exposes the temporal coupling by creating a bucket brigade. Each function produces a result that the next function needs, so there is no reasonable way to call them out of order.

You might complain that this increases the complexity of the functions, and you’d be right. But that extra syntactic complexity exposes the true temporal complexity of the situation.

Note that I left the instance variables in place. I presume that they are needed by private methods in the class. Even so, I want the arguments in place to make the temporal coupling explicit.
</details>

<br>
<details> 
  <summary><b>[G31]: Скрытые временные привязки<b></summary>
<hr>

   Временные привязки часто необходимы, но они не должны скрываться. Структура аргументов функций должна быть такой, чтобы последовательность вызова была абсолютно очевидной. 

<details> 
  <summary><b>Пример .java<b></summary>

```java
public class MoogDiver {
    Gradient gradient;
    List<Spline> splines;
    public void dive(String reason) {
        saturateGradient();
        reticulateSplines();
        diveForMoog(reason);
    }
 ...
}
```
Порядок вызова трех функций важен. Сначала вызывается saturateGradient(), затем reticulateSplines() и только после этого diveForMoog(). К сожалению, код не обеспечивает принудительного соблюдения временной привязки. Ничто не мешает другому программисту вызвать reticulateSplines до saturateGradient, и все кончится исключением UnsaturatedGradientException.

Более правильное решение выглядит так:
```java
public class MoogDiver {
    Gradient gradient;
    List<Spline> splines;
    public void dive(String reason) {
        Gradient gradient = saturateGradient();
        List<Spline> splines = reticulateSplines(gradient);
        diveForMoog(splines, reason);
    }
 ...
}
```
Временная привязка реализуется посредством создания «эстафеты». Каждая функция выдает результат, необходимый для работы следующей функции, и вызвать эти функции с нарушением порядка сколько-нибудь разумным способом уже не удастся.

Пожалуй, кто-то сочтет, что это увеличивает сложность функций, и это действительно так. Однако дополнительные синтаксические сложности лишь выявляют реальную сложность ситуации, обусловленную необходимостью согласования по времени.

Обратите внимание: переменные экземпляров остались на своих местах. Предполагается, что они используются приватными методами класса. Использование
их в аргументах лишь явно выражает факт существования временной привязки.
</details>
</details>

<br>
<details> 
  <summary><b>[G31]: Приховані тимчасові прив'язки<b></summary>
<hr>

   Тимчасові прив'язки часто потрібні, але вони не повинні ховатися. Структура аргументів функцій має бути такою, щоб послідовність виклику була абсолютно очевидною.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public class MoogDiver {
    Gradient gradient;
    List<Spline> splines;
    public void dive(String reason) {
        saturateGradient();
        reticulateSplines();
        diveForMoog(reason);
    }
 ...
}
```
Порядок виклику трьох функцій є важливим. Спочатку викликається saturateGradient(), потім reticulateSplines() і тільки після цього diveForMoog(). На жаль, код не забезпечує примусового дотримання тимчасової прив'язки. Ніщо не заважає іншому програмісту викликати reticulateSplines до saturateGradient, і все закінчиться винятком UnsaturatedGradientException.

Більш правильне рішення виглядає так:
```java
public class MoogDiver {
    Gradient gradient;
    List<Spline> splines;
    public void dive(String reason) {
        Gradient gradient = saturateGradient();
        List<Spline> splines = reticulateSplines(gradient);
        diveForMoog(splines, reason);
    }
 ...
}
```
Тимчасова прив'язка реалізується у вигляді створення «естафети». Кожна функція видає результат, необхідний роботи наступної функції, і викликати ці функції з порушенням порядку скільки-небудь розумним способом не вдасться.

Мабуть, хтось визнає, що це збільшує складність функцій, і це справді так. Однак додаткові синтаксичні складності лише виявляють реальну складність ситуації, зумовлену необхідністю узгодження часу.

Зверніть увагу: змінні екземплярів залишились на своїх місцях. Передбачається, що вони використовуються приватними методами класу. Використання
їх у аргументах лише явно висловлює факт існування тимчасової прив'язки.
</details>
</details>

---

## [G32]: Don’t Be Arbitrary

Have a reason for the way you structure your code, and make sure that reason is communicated by the structure of the code. If a structure appears arbitrary, others will feel empowered to change it. If a structure appears consistently throughout the system, others will use it and preserve the convention.

<details> 
  <summary><b>Example .java<b></summary>

```java
public class AliasLinkWidget extends ParentWidget
{
    public static class VariableExpandingWidgetRoot {
 ...
}
```
The problem with this was that **VariableExpandingWidgetRoot** had no need to be inside the scope of **AliasLinkWidget**. Moreover, other unrelated classes made use of **AliasLinkWidget.VariableExpandingWidgetRoot**. These classes had no need to know about **AliasLinkWidget**.

Perhaps the programmer had plopped the **VariableExpandingWidgetRoot** into **AliasWidget** as a matter of convenience, or perhaps he thought it really needed to be scoped inside **AliasWidget**. Whatever the reason, the result wound up being arbitrary. Public classes that are not utilities of some other class should not be scoped inside another class. The convention is to make them public at the top level of their package. 
</details>

<br>
<details> 
  <summary><b>[G32]: Структура кода должна быть обоснована<b></summary>
<hr>

   Структура кода должна выбираться не произвольно, а по строго определенным причинам. Позаботьтесь о том, чтобы эти причины были выражены в структуре кода. Если при чтении кода создается впечатление, что его структура выбрана произвольно, другим пользователям может показаться, что ее можно изменить. Если во всей системе последовательно используется единая структура кода, другие пользователи примут ее и сохранят действующие правила.

<details> 
  <summary><b>Пример .java<b></summary>

```java
public class AliasLinkWidget extends ParentWidget
{
    public static class VariableExpandingWidgetRoot {
 ...
}
```
Проблема в том, что **VariableExpandingWidgetRoot** незачем находиться в области видимости **AliasLinkWidget**. Более того, класс **AliasLinkWidget.VariableExpandingWidgetRoot** использовался посторонними классами, которые не имели никакого отношения к **AliasLinkWidget**.

Возможно, программист разместил **VariableExpandingWidgetRoot** в **AliasWidget** по соображениям удобства, а может, он действительно полагал, что область видимости этого класса должна находиться внутри области видимости **AliasWidget**. Какими бы причинами он ни руководствовался, результат выглядит необоснованным. Открытые классы, не являющиеся вспомогательными по отношению к другому классу (то есть используемыми только в его внутренних операциях), не должны размещаться внутри других классов. По стандартным правилам такие классы объявляются на верхнем уровне своих пакетов.
</details>
</details>


<br>
<details> 
  <summary><b>[G32]: Структура коду має бути обґрунтована<b></summary>
<hr>

   Структура коду повинна вибиратися не довільно, а з певних причин. Подбайте про те, щоб ці причини були виражені у структурі коду. Якщо при читанні коду створюється враження, що його структура обрана довільно, іншим користувачам може здатися, що її можна змінити. Якщо у всій системі послідовно використовується єдина структура коду, інші користувачі ухвалять її та збережуть чинні правила.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public class AliasLinkWidget extends ParentWidget
{
    public static class VariableExpandingWidgetRoot {
 ...
}
```
Проблема в тому, що **VariableExpandingWidgetRoot** нема чого знаходитися в області видимості **AliasLinkWidget**. Більш того, клас **AliasLinkWidget.VariableExpandingWidgetRoot** використовувався сторонніми класами, які не мали жодного відношення до **AliasLinkWidget**.

Можливо, програміст розмістив **VariableExpandingWidgetRoot** в **AliasWidget** з міркувань зручності, а може, він дійсно вважав, що область видимості цього класу повинна знаходитися всередині області видимості **AliasWidget**. Хоч би якими причинами він керувався, результат виглядає необґрунтованим. Відкриті класи, які не є допоміжними по відношенню до іншого класу (тобто використовуються тільки в його внутрішніх операціях), не повинні розміщуватись усередині інших класів. За стандартними правилами такі класи оголошуються верхньому рівні своїх пакетів.
</details>
</details>


---

## [G33]: Encapsulate Boundary Conditions

Boundary conditions are hard to keep track of. Put the processing for them in one place. Don’t let them leak all over the code. We don’t want swarms of **+1**s and **-1**s scattered hither and yon. 

<details> 
  <summary><b>Example .java<b></summary>

```java
if(level + 1 < tags.length)
{
    parts = new Parse(body, tags, level + 1, offset + endTag);
    body = null;
}
```
Notice that **level+1** appears twice. This is a boundary condition that should be encapsulated within a variable named something like **nextLevel**.
```java
int nextLevel = level + 1;
if(nextLevel < tags.length)
{
    parts = new Parse(body, tags, nextLevel, offset + endTag);
    body = null;
}
```
</details>

<br>
<details> 
  <summary><b>[G33]: Инкапсулируйте граничные условия<b></summary>
<hr>

   Отслеживать граничные условия нелегко. Разместите их обработку в одном месте. Не позволяйте им «растекаться» по всему коду. Не допускайте, чтобы в вашей программе кишели многочисленные **+1** и **–1**.

<details> 
  <summary><b>Пример .java<b></summary>

```java
if(level + 1 < tags.length)
{
    parts = new Parse(body, tags, level + 1, offset + endTag);
    body = null;
}
```
Обратите внимание: **level+1** здесь встречается дважды. Это граничное условие, которое следует инкапсулировать в переменной — например, с именем **nextLevel**:
```java
int nextLevel = level + 1;
if(nextLevel < tags.length)
{
    parts = new Parse(body, tags, nextLevel, offset + endTag);
    body = null;
}
```
</details>
</details>

<br>
<details> 
  <summary><b>[G33]: Інкапсулюйте граничні умови<b></summary>
<hr>

   Відстежувати граничні умови нелегко. Розмістіть їхню обробку в одному місці. Не дозволяйте їм розтікатися по всьому коду. Не допускайте, щоб у вашій програмі кишели численні **+1** та **–1**.

<details> 
  <summary><b>Приклад.java<b></summary>

```java
if(level + 1 < tags.length)
{
    parts = new Parse(body, tags, level + 1, offset + endTag);
    body = null;
}
```
Зверніть увагу: **level+1** тут зустрічається двічі. Це гранична умова, яку слід інкапсулювати у змінній - наприклад, з ім'ям **nextLevel**:
```java
int nextLevel = level + 1;
if(nextLevel < tags.length)
{
    parts = new Parse(body, tags, nextLevel, offset + endTag);
    body = null;
}
```
</details>
</details>

---

## [G34]: Functions Should Descend Only One Level of Abstraction

The statements within a function should all be written at the same level of abstraction, which should be one level below the operation described by the name of the function.

<details> 
  <summary><b>Example .java<b></summary>

```java
public String render() throws Exception
{
    StringBuffer html = new StringBuffer("<hr");
    if(size > 0)
        html.append(" size=\"").append(size + 1).append("\"");
    html.append(">");
    return html.toString();
}

```
A moment’s study and you can see what’s going on. This function constructs the HTML tag that draws a horizontal rule across the page. The height of that rule is specified in the **size** variable. 

Now look again. This method is mixing at least two levels of abstraction. The first is the notion that a horizontal rule has a size. The second is the syntax of the **HR** tag itself. This code comes from the **HruleWidget** module in FitNesse. This module detects a row of four or more dashes and converts it into the appropriate HR tag. The more dashes, the larger the size.

I refactored this bit of code as follows. Note that I changed the name of the size field to reflect its true purpose. It held the number of extra dashes.

```java
public String render() throws Exception
{
    HtmlTag hr = new HtmlTag("hr");
    if (extraDashes > 0)
        hr.addAttribute("size", hrSize(extraDashes));
    return hr.html();
}
private String hrSize(int height)
{
    int hrSize = height + 1;
    return String.format("%d", hrSize);
}
```
This change separates the two levels of abstraction nicely. The **render** function simply constructs an HR tag, without having to know anything about the HTML syntax of that tag. The **HtmlTag** module takes care of all the nasty syntax issues. 

Indeed, by making this change I caught a subtle error. The original code did not put the closing slash on the HR tag, as the XHTML standard would have it. The **HtmlTag** module had been changed to conform to XHTML long ago.

Separating levels of abstraction is one of the most important functions of refactoring, and it’s one of the hardest to do well. As an example, look at the code below. This was my first attempt at separating the abstraction levels in the **HruleWidget.render method**.
```java
public String render() throws Exception
{
    HtmlTag hr = new HtmlTag("hr");
    if (size > 0) {
        hr.addAttribute("size", ""+(size+1));
    }
    return hr.html();
}
```
My goal, at this point, was to create the necessary separation and get the tests to pass. I accomplished that goal easily, but the result was a function that _still_ had mixed levels of abstraction. In this case the mixed levels were the construction of the HR tag and the interpretation and formatting of the **size** variable. This points out that when you break a function along lines of abstraction, you often uncover new lines of abstraction that were
obscured by the previous structure. 
</details>

<br>
<details> 
  <summary><b>[G34]: Функции должны быть написаны на одном уровне абстракции<b></summary>
<hr>

Все команды функции должны быть сформулированы на одном уровне абстракции, который расположен одним уровнем ниже операции, описываемой именем функции.

<details> 
  <summary><b>Пример .java<b></summary>

```java
public String render() throws Exception
{
    StringBuffer html = new StringBuffer("<hr");
    if(size > 0)
        html.append(" size=\"").append(size + 1).append("\"");
    html.append(">");
    return html.toString();
}
```
Разобраться в происходящем несложно. Функция конструирует тег **HTML**, который рисует на странице горизонтальную линию. Толщина линии задается переменной **size**.

А теперь взгляните еще раз. В этом методе смешиваются минимум два уровня абстракции. Первый уровень — наличие толщины у горизонтальной линии. Второй уровень — синтаксис тега **HR**. Модуль распознает строку из четырех и более дефисов и преобразует ее в соответствующий тег **HR**. Чем больше дефисов, тем больше толщина.

Обратите внимание: имя поля **size** изменено в соответствии с его истинным назначением (в нем хранится количество дополнительных дефисов).
```java
public String render() throws Exception
{
    HtmlTag hr = new HtmlTag("hr");
    if (extraDashes > 0)
        hr.addAttribute("size", hrSize(extraDashes));
    return hr.html();
}
private String hrSize(int height)
{
    int hrSize = height + 1;
    return String.format("%d", hrSize);
}
```
Изменение разделяет два уровня абстракции. Функция **render** просто конструирует тег **HR**, ничего не зная о синтаксисе **HTML** этого тега. Модуль **HtmlTag** берет на себя все хлопоты с синтаксисом.

Исходный код не закрывал тег HR косой чертой, как того требует стандарт XHTML, хотя модуль **HtmlTag** был давно приведен в соответствие со стандартом XHTML.

Разделение уровней абстракции — одна из самых важных и одновременно самых сложных в реализации функций рефакторинга. В качестве примера возьмем следующий код — мою первую попытку разделения уровней абстракции в методе **HruleWidget.render**.

```java
public String render() throws Exception
{
    HtmlTag hr = new HtmlTag("hr");
    if (size > 0) {
        hr.addAttribute("size", ""+(size+1));
    }
    return hr.html();
}
```
На этой стадии я стремился к тому, чтобы создать необходимое разделение, и обеспечить прохождение тестов. Мне удалось легко добиться этой цели, но в созданной функции по-прежнему смешивались разные уровни абстракции — на этот раз конструирование тега HR и интерпретация/форматирование переменной **size**. Таким образом, при разбиении функции по уровням абстракции иногда обнаруживаются новые уровни, скрытые прежней структурой.
</details>
</details>

<br>
<details> 
  <summary><b>[G34]: Функції мають бути написані на одному рівні абстракції<b></summary>
<hr>

Усі команди функції повинні бути сформульовані на одному рівні абстракції, який розташований одним рівнем нижче операції, що описується ім'ям функції.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public String render() throws Exception
{
    StringBuffer html = new StringBuffer("<hr");
    if(size > 0)
        html.append(" size=\"").append(size + 1).append("\"");
    html.append(">");
    return html.toString();
}
```
Розібратися в тому, що відбувається, нескладно. Функція конструює тег "HTML", який малює на сторінці горизонтальну лінію. Товщина лінії визначається змінною **size**.

А тепер погляньте ще раз. У цьому методі поєднуються мінімум два рівні абстракції. Перший рівень – наявність товщини у горизонтальній лінії. Другий рівень – синтаксис тегу **HR**. Модуль розпізнає рядок з чотирьох і більше дефісів і перетворює його на відповідний тег **HR**. Чим більше дефісів, тим більша товщина.

Зверніть увагу: ім'я поля **size** змінено відповідно до його справжнього призначення (у ньому зберігається кількість додаткових дефісів).
```java
public String render() throws Exception
{
    HtmlTag hr = new HtmlTag("hr");
    if (extraDashes > 0)
        hr.addAttribute("size", hrSize(extraDashes));
    return hr.html();
}
private String hrSize(int height)
{
    int hrSize = height + 1;
    return String.format("%d", hrSize);
}
```
Зміна розділяє два рівні абстракції. Функція **render** просто конструює тег **HR**, нічого не знаючи про синтаксис HTML цього тега. Модуль **HtmlTag** бере на себе весь клопіт із синтаксисом.

Вихідний код не закривав тег HR косою рисою, як того вимагає стандарт XHTML, хоча модуль **HtmlTag** був давно приведений у відповідність до стандарту XHTML.

Поділ рівнів абстракції - одна з найважливіших і одночасно найскладніших у реалізації функцій рефакторингу. Як приклад візьмемо наступний код - мою першу спробу поділу рівнів абстракції у методі **HruleWidget.render**.

```java
public String render() throws Exception
{
    HtmlTag hr = new HtmlTag("hr");
    if (size > 0) {
        hr.addAttribute("size", ""+(size+1));
    }
    return hr.html();
}
```
На цій стадії я прагнув створити необхідний поділ і забезпечити проходження тестів. Мені вдалося легко досягти цієї мети, але у створеній функції, як і раніше, змішувалися різні рівні абстракції — цього разу конструювання тега HR та інтерпретація/форматування змінної **size**. Таким чином, при розбитті функції за рівнем абстракції іноді виявляються нові рівні, приховані колишньою структурою.
</details>
</details>

---

## [G35]: Keep Configurable Data at High Levels

If you have a constant such as a default or configuration value that is known and expected at a high level of abstraction, do not bury it in a low-level function. Expose it as an argument to that low-level function called from the high-level function.

<details> 
  <summary><b>Example .java<b></summary> 

```java
public static void main(String[] args) throws Exception
{
    Arguments arguments = parseCommandLine(args);
...
}
public class Arguments
{
    public static final String DEFAULT_PATH = ".";
    public static final String DEFAULT_ROOT = "FitNesseRoot";
    public static final int DEFAULT_PORT = 80;
    public static final int DEFAULT_VERSION_DAYS = 14;
...
}
```

The command-line arguments are parsed in the very first executable line. The default values of those arguments are specified at the top of the Argument class. You don’t have to go looking in low levels of the system for statements like this one:

```java
if (arguments.port == 0) // use 80 by default
```

The configuration constants reside at a very high level and are easy to change. They get passed down to the rest of the application. The lower levels of the application do not own the values of these constants.
</details>

<br>
<details> 
  <summary><b>[G35]: Храните конфигурационные данные на высоких уровнях<b></summary>
<hr>

Если в программе имеется константа, определяющая значение по умолчанию или параметр конфигурации, и эта константа известна на высоких уровнях абстракции, — не прячьте ее в низкоуровневой функции. Передайте ее в аргументе низкоуровневой функции, вызываемой из функции высокого уровня.

<details> 
  <summary><b>Пример .java<b></summary>

```java
public static void main(String[] args) throws Exception
{
    Arguments arguments = parseCommandLine(args);
...
}
public class Arguments
{
    public static final String DEFAULT_PATH = ".";
    public static final String DEFAULT_ROOT = "FitNesseRoot";
    public static final int DEFAULT_PORT = 80;
    public static final int DEFAULT_VERSION_DAYS = 14;
...
}
```

</details>

Аргументы командной строки разбираются в самой первой исполняемой строке. Значения аргументов по умолчанию задаются в начале класса Argument. Читателю не приходится спускаться на нижние уровни системы за командами следующего вида: 
  
```java
if (arguments.port == 0) // 80 по умолчанию

```
Конфигурационные константы находятся на очень высоком уровне. Если потребуется, их можно легко изменить. Их значения передаются на более низкие уровни иерархии другим компонентам приложения. Значения этих констант не принадлежат нижним уровням приложения.
</details>

<br>
<details> 
  <summary><b>[G35]: Зберігайте конфігураційні дані на найвищих рівнях<b></summary>
<hr>

Якщо у програмі є константа, яка визначає значення за промовчанням або параметр конфігурації, і ця константа відома на високих рівнях абстракції, не ховайте її в низькорівневій функції. Передайте її в аргументі низькорівневої функції, що викликається з високого рівня.

<details> 
  <summary><b>Приклад .java<b></summary>

```java
public static void main(String[] args) throws Exception
{
    Arguments arguments = parseCommandLine(args);
...
}
public class Arguments
{
    public static final String DEFAULT_PATH = ".";
    public static final String DEFAULT_ROOT = "FitNesseRoot";
    public static final int DEFAULT_PORT = 80;
    public static final int DEFAULT_VERSION_DAYS = 14;
...
}
```

</details>

Аргументи командного рядка розбираються в першому виконуваному рядку. Значення аргументів за замовчуванням задаються на початку класу Argument. Читачеві не доводиться спускатися на нижні рівні системи за командами такого виду:
  
```java
if (arguments.port == 0) // 80 за замовчуванням

```
Конфігураційні константи перебувають у дуже рівні. Якщо потрібно, їх можна легко змінити. Їхні значення передаються на нижчі рівні ієрархії іншим компонентам програми. Значення цих констант не належать нижнім рівням програми.
</details>

---

## [G36]: Avoid Transitive Navigation

In general we don’t want a single module to know much about its collaborators. More specifically, if A collaborates with B, and B collaborates with C, we don’t want modules that use A to know about C. (For example, we don’t want **a.getB().getC().doSomething();**).

This is sometimes called the Law of Demeter. The Pragmatic Programmers call it “Writing Shy Code.” In either case it comes down to making sure that modules know only about their immediate collaborators and do not know the navigation map of the whole system.

If many modules used some form of the statement **a.getB().getC()**, then it would be difficult to change the design and architecture to interpose a Q between B and C. You’d have to find every instance of **a.getB().getC()** and convert it to **a.getB().getQ().getC()**. This is how architectures become rigid. Too many modules know too much about the architecture.

Rather we want our immediate collaborators to offer all the services we need. We should not have to roam through the object graph of the system, hunting for the method we want to call. Rather we should simply be able to say:

```java
myCollaborator.doSomething().
```

<br>
<details> 
  <summary><b>[G36]: Избегайте транзитивных обращений<b></summary>
<hr>

В общем случае модуль не должен обладать слишком полной информацией о тех компонентах, с которыми он взаимодействует. Точнее, если A взаимодействует с B, а B взаимодействует с C, то модули, использующие A, не должны знать о C (то есть нежелательны конструкции вида **a.getB().getC().doSomething();**). 

Иногда это называется «законом Деметры». Прагматичные программисты используют термин «умеренный код». В любом случае все сводится к тому, что модули должны обладать информацией только о тех модулях, с которыми они непосредственно взаимодействуют, а не располагать навигационной картой всей системы.   

Если в нескольких модулях используется та или иная форма команды **a.getB(). getC()**, то в дальнейшем вам будет трудно изменить архитектуру системы, вставив между B и C промежуточный компонент Q. Придется найти каждое вхождение **a.getB().getC()** и преобразовать его в **a.getB().getQ().getC()**. Так образуются жесткие, закостеневшие архитектуры. Слишком многие модули располагают слишком подробной информацией о системе.

Весь необходимый сервис должен предоставляться компонентами, с которыми напрямую взаимодействует модуль. Не заставляйте пользователя странствовать по графу объектов системы в поисках нужного метода. Проблема должна решаться простыми вызовами вида

```java
myCollaborator.doSomething()
```
</details>

<br>
<details> 
  <summary><b>[G36]: Уникайте транзитивних звернень<b></summary>
<hr>

У загальному випадку модуль не повинен мати надто повну інформацію про ті компоненти, з якими він взаємодіє. Точніше, якщо A взаємодіє з B, а B взаємодіє з C, то модулі, що використовують A, не повинні знати про C (тобто небажані конструкції виду **a.getB().getC().doSomething();**) .

Іноді це називається "законом Деметри". Прагматичні програмісти використовують термін "помірний код". У будь-якому випадку все зводиться до того, що модулі повинні мати інформацію тільки про ті модулі, з якими вони безпосередньо взаємодіють, а не мати навігаційну карту всієї системи.  

Якщо у кількох модулях використовується та чи інша форма команди **a.getB(). getC()**, то надалі вам буде важко змінити архітектуру системи, вставивши між B і C проміжний компонент Q. Доведеться знайти кожне входження **a.getB().getC()** і перетворити його на **a. getB().getQ().getC()**. Так утворюються жорсткі, закостенілі архітектури. Занадто багато модулів мають занадто докладну інформацію про систему.

Весь необхідний сервіс повинен надаватися компонентами, з якими взаємодіє модуль. Не змушуйте користувача мандрувати графом об'єктів системи у пошуках потрібного методу. Проблема повинна вирішуватись простими викликами виду

```java
myCollaborator.doSomething()
```
</details>

---