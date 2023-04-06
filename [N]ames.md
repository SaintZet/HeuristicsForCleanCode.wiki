> “The bad name of the method is akin to the election promises of politicians. It seems to be talking about something, but if you think about it, it’s not clear what it is.”

― C. MacConnell

---

## [N01]: Choose Descriptive Names

Don’t be too quick to choose a name. Make sure the name is descriptive. Remember that meanings tend to drift as software evolves, so frequently reevaluate the appropriateness of the names you choose.

This is not just a “feel-good” recommendation. Names in software are 90 percent of what make software readable. You need to take the time to choose them wisely and keep them relevant. Names are too important to treat carelessly.

The power of carefully chosen names is that they overload the structure of the code with description. That overloading sets the readers’ expectations about what the other functions in the module do.

<details> 
  <summary><b>Example .java<b></summary>

Consider the code below. What does it do? If I show you the code with well-chosen names, it will make perfect sense to you, but like this it’s just a hodge-podge of symbols and magic numbers.

```java
public int score() {
    int score = 0;
    int frame = 0;
    for (int frameNumber = 0; frameNumber < 10; frameNumber++) {
        if (isStrike(frame)) {
            score += 10 + nextTwoBallsForStrike(frame);
            frame += 1;
        } else if (isSpare(frame)) {
            score += 10 + nextBallForSpare(frame);
            frame += 2;
        } else {
            score += twoBallsInFrame(frame);
            frame += 2;
        }
    }
    return score;
}
```
Here is the code the way it should be written. This snippet is actually less complete than the one above. Yet you can infer immediately what it is trying to do, and you could very likely write the missing functions based on that inferred meaning. The magic numbers are no longer magic, and the structure of the algorithm is compellingly descriptive.

```java
public int score() {
    int score = 0;
    int frame = 0;
    for (int frameNumber = 0; frameNumber < 10; frameNumber++) {
        if (isStrike(frame)) {
            score += 10 + nextTwoBallsForStrike(frame);
            frame += 1;
        } else if (isSpare(frame)) {
            score += 10 + nextBallForSpare(frame);
            frame += 2;
        } else {
            score += twoBallsInFrame(frame);
            frame += 2;
        }
    }
    return score;
}
```

 You can infer the implementation of **isStrike()** by looking at the code above. When you read the **isStrike** method, it will be “pretty much what you expected.”

```java
private boolean isStrike(int frame) {
    return rolls[frame] == 10;
}
```
</details> 

<br>
<details> 
  <summary><b>[N01]: Используйте содержательные имена<b></summary>
<hr>

Не торопитесь с выбором имен. Позаботьтесь о том, чтобы имена были содержательными. Помните, что смысл может изменяться в ходе развития программного продукта; почаще переосмысливайте уместность выбранных вами имен.

Не рассматривайте это как дополнительный «фактор комфортности». Имена в программных продуктах на 90% определяют удобочитаемость кода. Не жалейте времени на то, чтобы выбрать их осмысленно, и поддерживайте их актуальность. Имена слишком важны, чтобы относиться к ним легкомысленно.

Сила хорошо выбранных имен заключается в том, что они дополняют структуру кода описаниями. На основании этих описаний у читателя формируются определенные предположения по поводу того, что делают другие функции модуля.

<details> 
  <summary><b>Пример .java<b></summary>

Возьмем следующий код. Что он делает? Когда я представлю вам тот же код с нормально выбранными именами, вы моментально поймете его смысл, но в этом виде он представляет собой мешанину из символов и «волшебных чисел».

```java
public int x() {
    int q = 0;
    int z = 0;
    for (int kk = 0; kk < 10; kk++) {
        if (l[z] == 10)
        {
            q += 10 + (l[z + 1] + l[z + 2]);
            z += 1;
        }
        else if (l[z] + l[z + 1] == 10)
        {
            q += 10 + l[z + 2];
            z += 2;
        } else {
            q += l[z] + l[z + 1];
            z += 2;
        }
    }
    return q;
}
```

А вот как должен был выглядеть этот код. Вообще говоря, этот фрагмент чуть менее полон, чем приведенный выше. И все же вы сразу догадаетесь, что мы пытаемся сделать, и с большой вероятностью сможете написать отсутствующие функции, основываясь на своих предположениях. «Волшебные числа» перестали быть волшебными, а структура алгоритма радует своей очевидностью.
```java
public int score() {
    int score = 0;
    int frame = 0;
    for (int frameNumber = 0; frameNumber < 10; frameNumber++) {
        if (isStrike(frame)) {
            score += 10 + nextTwoBallsForStrike(frame);
            frame += 1;
        } else if (isSpare(frame)) {
            score += 10 + nextBallForSpare(frame);
            frame += 2;
        } else {
            score += twoBallsInFrame(frame);
            frame += 2;
        }
    }
    return score;
}
```
Взглянув на приведенный код, вы сможете представить себе примерную реализацию **isStrike()**. А при чтении метода **isStrike()** становится очевидно, что
он делает «примерно то, что предполагалось».
```java
private boolean isStrike(int frame) {
    return rolls[frame] == 10;
}
```
</details> 
</details>

<br>
<details>
   <summary><b>[N01]: Використовуйте змістовні імена<b></summary>
<hr>

Не поспішайте із вибором імен. Подбайте про те, щоб імена були змістовними. Пам'ятайте, що сенс може змінюватися під час розвитку програмного продукту; частіше переосмислюйте доречність вибраних вами імен.

Не розглядайте це як додатковий фактор комфортності. Імена в програмних продуктах на 90% визначають зручність читання коду. Не шкодуйте часу на те, щоб вибрати їх осмислено, та підтримуйте їхню актуальність. Імена надто важливі, щоб ставитись до них легковажно.

Сила добре вибраних імен у тому, що вони доповнюють структуру коду описами. На підставі цих описів у читача формуються певні припущення щодо того, що роблять інші функції модуля.

<details>
   <summary><b>Приклад .java<b></summary>

Візьмемо наступний код. Що він робить? Коли я представлю вам той же код з нормально вибраними іменами, ви моментально зрозумієте його зміст, але в цьому виді він є змішаною із символів і «чарівних чисел».

```java
public int x() {
     int q = 0;
     int z = 0;
     for (int kk = 0; kk < 10; kk ++) {
         if (l[z] == 10)
         {
             q + = 10 + (l [z + 1] + l [z + 2]);
             z += 1;
         }
         else if (l[z] + l[z + 1] == 10)
         {
             q += 10 + l [z + 2];
             z += 2;
         } else {
             q + = l [z] + l [z + 1];
             z += 2;
         }
     }
     return q;
}
```

А ось як мав виглядати цей код. Взагалі кажучи, цей фрагмент трохи менший, ніж наведений вище. І все-таки ви відразу здогадаєтеся, що ми намагаємося зробити, і з великою ймовірністю зможете написати відсутні функції, ґрунтуючись на своїх припущеннях. «Чарівні числа» перестали бути чарівними, а структура алгоритму тішить своєю очевидністю.
```java
public int score() {
     int score = 0;
     int frame = 0;
     for (int frameNumber = 0; frameNumber < 10; frameNumber++) {
         if (isStrike(frame)) {
             score += 10 + nextTwoBallsForStrike(frame);
             frame += 1;
         } else if (isSpare(frame)) {
             score += 10 + nextBallForSpare(frame);
             frame += 2;
         } else {
             score += twoBallsInFrame(frame);
             frame += 2;
         }
     }
     return score;
}
```
Поглянувши на наведений код, ви зможете уявити приблизну реалізацію isStrike(). А при читанні методу **isStrike()** стає очевидним, що
він робить "приблизно те, що передбачалося".
```java
private boolean isStrike(int frame) {
     return rolls[frame] == 10;
}
```
</details>
</details>

---

## [N02]: Choose Names at the Appropriate Level of Abstraction

Don’t pick names that communicate implementation; choose names the reflect the level of abstraction of the class or function you are working in. This is hard to do. Again, people are just too good at mixing levels of abstractions. Each time you make a pass over your code, you will likely find some variable that is named at too low a level. You should take the opportunity to change those names when you find them. Making code readable requires a dedication to continuous improvement.

<details> 
  <summary><b>Example .java<b></summary>

 Consider the Modem interface below:
```java
public interface Modem {
    boolean dial(String phoneNumber);
    boolean disconnect();
    boolean send(char c);
    char recv();
    String getConnectedPhoneNumber();
}
```
At first this looks fine. The functions all seem appropriate. Indeed, for many applications they are. But now consider an application in which some modems aren’t connected by dialling. Rather they are connected permanently by hard wiring them together (think of the cable modems that provide Internet access to most homes nowadays). Perhaps some are connected by sending a port number to a switch over a USB connection. Clearly the notion of phone numbers is at the wrong level of abstraction. A better naming strategy for this scenario might be:
```java
public interface Modem {
    boolean connect(String connectionLocator);
    boolean disconnect();
    boolean send(char c);
    char recv();
    String getConnectedLocator();
}
```
Now the names don’t make any commitments about phone numbers. They can still be used for phone numbers, or they could be used for any other kind of connection strategy. 
</details> 

<br>
<details> 
  <summary><b>[N02]: Выбирайте имена на подходящем уровне абстракции<b></summary>
<hr>

Не используйте имена, передающие информацию о реализации. Имена должны отражать уровень абстракции, на котором работает класс или функция. Сделать это непросто — и снова потому, что люди слишком хорошо справляются со смешением разных уровней абстракции. При каждом просмотре кода вам с большой вероятностью попадется переменная, имя которой выбрано на слишком низком уровне. Воспользуйтесь случаем и измените его. Чтобы ваш код хорошо читался, вы должны серьезно относиться к его непрерывному совершенствованию. 

<details> 
  <summary><b>Пример .java<b></summary>

Возьмем следующий интерфейс Modem:
```java
public interface Modem {
    boolean dial(String phoneNumber);
    boolean disconnect();
    boolean send(char c);
    char recv();
    String getConnectedPhoneNumber();
}
```
На первый взгляд все хорошо — имена функций выглядят разумно. В самом деле, во многих приложениях они точно соответствуют выполняемым операциям. А если для установления связи используется не коммутируемое подключение, а какой-то другой механизм? Например, модемы могут связываться на физическом уровне (как кабельные модемы, обеспечивающие доступ к Интернету во многих домах). А может быть, связь устанавливается посредством отправки номера порта коммутатору через интерфейс USB. Разумеется, концепция телефонных номеров в таких случаях относится к неверному уровню абстракции.

Более правильная стратегия выбора имен в таких сценариях может выглядеть так:
```java
public interface Modem {
    boolean connect(String connectionLocator);
    boolean disconnect();
    boolean send(char c);
    char recv();
    String getConnectedLocator();
}
```
Теперь имена функций никак не ассоциируются с телефонными номерами. Они могут использоваться как для подключения по телефонной линии, так и для любой другой стратегии подключения.
</details> 
</details> 

<br>
<details>
   <summary><b>[N02]: Вибирайте імена на відповідному рівні абстракції<b></summary>
<hr>

Не використовуйте імена, які передають інформацію про реалізацію. Імена повинні відображати рівень абстракції, на якому працює клас чи функція. Зробити це непросто — і знову тому, що люди надто добре впораються зі змішуванням різних рівнів абстракції. При кожному перегляді коду вам з великою ймовірністю трапиться змінна, ім'я якої вибрано надто низькому рівні. Скористайтеся нагодою та змініть його. Щоб ваш код добре читався, ви повинні серйозно ставитись до його безперервного вдосконалення.

<details>
   <summary><b>Приклад .java<b></summary>

Візьмемо наступний інтерфейс Modem:
```java
public interface Modem {
     boolean dial(String phoneNumber);
     boolean disconnect();
     boolean send(char c);
     char recv ();
     String getConnectedPhoneNumber();
}
```
На перший погляд, все добре — імена функцій виглядають розумно. Справді, у багатьох додатках вони точно відповідають операціям, що виконуються. А якщо для встановлення зв'язку використовується не комутоване підключення, а якийсь інший механізм? Наприклад, модеми можуть зв'язуватися фізично (як кабельні модеми, що забезпечують доступ до Інтернету в багатьох будинках). Можливо, зв'язок встановлюється за допомогою відправки номера порту комутатору через інтерфейс USB. Зрозуміло, концепція телефонних номерів у разі стосується неправильного рівня абстракції.

Більш правильна стратегія вибору імен у таких сценаріях може мати такий вигляд:
```java
public interface Modem {
     boolean connect(String connectionLocator);
     boolean disconnect();
     boolean send(char c);
     char recv ();
     String getConnectedLocator();
}
```
Тепер імена функцій не асоціюються з телефонними номерами. Вони можуть використовуватися як для підключення телефонної лінії, так і для будь-якої іншої стратегії підключення.
</details>
</details>

---

## [N03]: Use Standard Nomenclature Where Possible

Names are easier to understand if they are based on existing convention or usage. For example, if you are using the DECORATOR pattern, you should use the word **Decorator** in the names of the decorating classes. For example, **AutoHangupModemDecorator** might be the name of a class that decorates a **Modem** with the ability to automatically hang up at the end of a session.

Patterns are just one kind of standard. In Java, for example, functions that convert objects to string representations are often named **toString**. It is better to follow conventions like these than to invent your own.

Teams will often invent their own standard system of names for a particular project. Eric Evans refers to this as a ubiquitous language for the project. Your code should use the terms from this language extensively. In short, the more you can use names that are overloaded with special meanings that are relevant to your project, the easier it will be for readers to know what your code is talking about.

<br>
<details> 
  <summary><b>[N03]: По возможности используйте стандартную номенклатуру<b></summary>
<hr>

Имена проще понять, если они основаны на существующих конвенциях или стандартных обозначениях. Например, при использовании паттерна ДЕКОРАТОР можно включить в имена декорирующих классов слово **Decorator**. Например, имя **AutoHangupModemDecorator** может быть присвоено классу, который дополняет класс **Modem** возможностью автоматического разрыва связи в конце сеанса.

Паттерны составляют лишь одну разновидность стандартов. Например, в языке Java функции, преобразующие объекты в строковые представления, часто называются **toString**. Лучше следовать подобным стандартным конвенциям, чем изобретать их заново.

Группы часто разрабатывают собственные стандартные системы имен для конкретного проекта. Эрик Эванс (Eric Evans) называет их всеобщим языком проекта. Широко используйте термины этого языка в своем коде. Чем больше вы используете имена, переопределенные специальным смыслом, относящимся к вашему конкретному проекту, тем проще читателю понять, о чем идет речь в вашем коде.
</details> 

<br>
<details>
   <summary><b>[N03]: По можливості використовуйте стандартну номенклатуру<b></summary>
<hr>

Імена простіше зрозуміти, якщо вони ґрунтуються на існуючих конвенціях або стандартних позначеннях. Наприклад, при використанні патерна ДЕКОРАТОР можна включити в імена класів декоруючих слово **Decorator**. Наприклад, ім'я **AutoHangupModemDecorator** може бути надано класу, який доповнює клас **Modem** можливістю автоматичного розриву зв'язку в кінці сеансу.

Паттерни становлять лише один різновид стандартів. Наприклад, у мові Java функції, що перетворюють об'єкти на рядкові уявлення, часто називаються **toString**. Краще слідувати подібним стандартним конвенціям, ніж винаходити їх наново.

Групи часто розробляють власні стандартні системи для конкретного проекту. Ерік Еванс (Eric Evans) називає їх загальною мовою проекту. Широко використовуйте терміни цієї мови у коді. Чим більше ви використовуєте імена, перевизначені спеціальним змістом, що стосуються вашого конкретного проекту, тим простіше читачеві зрозуміти, про що йдеться у вашому коді.
</details>

---

## [N04]: Unambiguous Names
Choose names that make the workings of a function or variable unambiguous.

<details> 
  <summary><b>Example .java<b></summary>

```java
private String doRename() throws Exception
{
    if(refactorReferences)
        renameReferences();
    renamePage();
    pathToRename.removeNameFromEnd();
    pathToRename.addNameToEnd(newName);
    return PathParser.render(pathToRename);
}
```
The name of this function does not say what the function does except in broad and vague terms. This is emphasized by the fact that there is a function named **renamePage** inside the function named **doRename**! What do the names tell you about the difference between the two functions? Nothing.

A better name for that function is **renamePageAndOptionallyAllReferences**. This may seem long, and it is, but it’s only called from one place in the module, so it’s explanatory value outweighs the length. 
</details> 

<br>
<details> 
  <summary><b>[N04]: Недвусмысленные имена<b></summary>
<hr>

Выбирайте имена, которые максимально недвусмысленно передают назначение функции или переменной.

<details> 
  <summary><b>Пример .java<b></summary>

```java
private String doRename() throws Exception
{
    if(refactorReferences)
        renameReferences();
    renamePage();
    pathToRename.removeNameFromEnd();
    pathToRename.addNameToEnd(newName);
    return PathParser.render(pathToRename);
}
```
Имя функции получилось слишком общим и расплывчатым; оно ничего не говорит о том, что делает функция. Ситуацию усугубляет тот факт, что в функции с именем **doRename** находится функция **renamePage**! Что можно сказать о различиях между этими функциями по их именам? Ничего.

Функцию было бы правильнее назвать **renamePageAndOptionallyAllReferences**. На первый взгляд имя кажется слишком длинным, но функция вызывается только
из одной точки модуля, поэтому ее документирующая ценность перевешивает длину.

</details> 
</details> 

<br>
<details>
   <summary><b>[N04]: Недвозначні імена<b></summary>
<hr>

Вибирайте імена, які максимально недвозначно передають призначення функції або змінної.
<details>
   <summary><b>Приклад .java<b></summary>

```java
private String doRename() throws Exception
{
     if(refactorReferences)
         renameReferences();
     renamePage();
     pathToRename.removeNameFromEnd();
     pathToRename.addNameToEnd(newName);
     return PathParser.render(pathToRename);
}
```
Ім'я функції вийшло занадто загальним та розпливчастим; воно нічого не говорить про те, що виконує функція. Ситуацію посилює той факт, що у функції з ім'ям **doRename** знаходиться функція **renamePage**! Що можна сказати про відмінності між цими функціями за їхніми іменами? Нічого.

Функцію було б правильніше назвати **renamePageAndOptionallyAllReferences**. На перший погляд, ім'я здається занадто довгим, але функція викликається тільки
з однієї точки модуля, тому її цінність, що документує, переважує довжину.

</details>
</details>

---

## [N05]: Use Long Names for Long Scopes

The length of a name should be related to the length of the scope. You can use very short variable names for tiny scopes, but for big scopes you should use longer names. 

Variable names like i and j are just fine if their scope is five lines long. 

<details> 
  <summary><b>Example .java<b></summary>

Consider this snippet from the old standard “Bowling Game”:
```java
private void rollMany(int n, int pins)
{
    for (int i=0; i<n; i++)
        g.roll(pins);
}
```
This is perfectly clear and would be obfuscated if the variable i were replaced with something annoying like rollCount. On the other hand, variables and functions with short names lose their meaning over long distances. So the longer the scope of the name, the longer and more precise the name should be.
</details> 

<br>
<details> 
  <summary><b>[N05]: Используйте длинные имена для длинных областей видимости<b></summary>
<hr>

Длина имени должна соответствовать длине его области видимости. Переменным с крошечной областью видимости можно присваивать очень короткие имена, но у переменных с большей областью видимости имена должны быть длинными.

Если область видимости переменной составляет всего пять строк, то переменной можно присвоить имя i или j.

<details> 
  <summary><b>Пример .java<b></summary>

Возьмем следующий фрагмент из старой стандартной игры «Bowling»:
```java
private void rollMany(int n, int pins)
{
    for (int i=0; i<n; i++)
        g.roll(pins);
}
```
Смысл переменной **i** абсолютно очевиден. Какое-нибудь раздражающее имя вида **rollCount** только затемнило бы смысл этого тривиального кода. С другой стороны, смысл коротких имен переменных и функций рассеивается на длинных дистанциях. Таким образом, чем длиннее область видимости имени, тем более длинным и точным должно быть ее имя.

</details> 
</details> 

<br>
<details>
   <summary><b>[N05]: Використовуйте довгі імена для довгих областей видимості<b></summary>
<hr>

Довжина імені має відповідати довжині його області видимості. Змінним з крихітною областю видимості можна надавати дуже короткі імена, але у змінних з більшою областю видимості імена мають бути довгими.

Якщо область видимості змінної становить лише п'ять рядків, то змінній можна присвоїти ім'я i або j.

<details>
   <summary><b>Приклад .java<b></summary>

Візьмемо наступний фрагмент зі старої стандартної гри Bowling:
```java
private void rollMany(int n, int pins)
{
     for (int i=0; i<n; i++)
         g.roll(pins);
}
```
Сенс змінної **i** абсолютно очевидний. Якесь дратівливе ім'я виду **rollCount** тільки затемнило б зміст цього тривіального коду. З іншого боку, сенс коротких імен змінних та функцій розсіюється на довгих дистанціях. Таким чином, чим довша область видимості імені, тим довшим і точним має бути її ім'я.

</details>
</details>

---

## [N06]: Avoid Encodings
Names should not be encoded with type or scope information. Prefixes such as **m_** or **f** are useless in today’s environments. Also project and/or subsystem encodings such as **vis_** (for visual imaging system) are distracting and redundant. Again, today’s environments provide all that information without having to mangle the names. Keep your names free of Hungarian pollution.

<br>
<details> 
  <summary><b>[N06]: Избегайте кодирования<b></summary>
<hr>

Информация о типе или области видимости не должна кодироваться в именах. Префиксы вида **m_** или **f** бессмысленны в современных средах. Кроме того, информация о проекте и/или подсистеме (например, префикс **vis_** для подсистемы визуализации) также отвлекает читателя и является избыточной. Cовременные среды разработки позволяют получить всю необходимую информацию без уродования имен. Поддерживайте чистоту в своих именах, не загрязняйте их венгерской записью.

</details> 

<br>
<details>
   <summary><b>[N06]: Уникайте кодування<b></summary>
<hr>

Інформація про тип або область видимості не повинна кодуватись в іменах. Префікси виду m_** або **f** безглузді в сучасних середовищах. Крім того, інформація про проект та/або підсистему (наприклад, префікс **vis_** для підсистеми візуалізації) також відволікає читача та є надмірною. Сучасні середовища розробки дозволяють отримати всю необхідну інформацію без спотворень імен. Підтримуйте чистоту у своїх іменах, не забруднюйте їх угорським записом.

</details>

---

## [N07]: Names Should Describe Side-Effects

Names should describe everything that a function, variable, or class is or does. Don’t hide side effects with a name. Don’t use a simple verb to describe a function that does more than just that simple action. 

<details> 
  <summary><b>Example .java<b></summary>

```java
public ObjectOutputStream getOos() throws IOException {
    if (m_oos == null) {
        m_oos = new ObjectOutputStream(m_socket.getOutputStream());
    }
    return m_oos;
}
```
This function does a bit more than get an “oos”; it creates the “oos” if it hasn’t been created already. Thus, a better name might be **createOrReturnOos**.
</details> 

<br>
<details> 
  <summary><b>[N07]: Имена должны описывать побочные эффекты<b></summary>
<hr>

Имена должны описывать все, что делает функция, переменная или класс. Не скрывайте побочные эффекты за именами. Не используйте простые глаголы для
описания функции, которая делает что-то помимо этой простой операции. 

<details> 
  <summary><b>Пример .java<b></summary>

```java
public ObjectOutputStream getOos() throws IOException {
    if (m_oos == null) {
        m_oos = new ObjectOutputStream(m_socket.getOutputStream());
    }
    return m_oos;
}
```

Функция не ограничивается простым получением **m_oos**; она создает объект **m_oos**, если он не был создан ранее. Таким образом, эту функцию было бы правильнее назвать **createOrReturnOos**.
</details> 
</details> 

<br>
<details>
   <summary><b>[N07]: Імена повинні описувати побічні ефекти<b></summary>
<hr>

Імена повинні описувати все, що робить функція, змінна чи клас. Не приховуйте побічні ефекти за іменами. Не використовуйте прості дієслова для
опис функції, яка робить щось крім цієї простої операції.

<details>
   <summary><b>Приклад .java<b></summary>

```java
public ObjectOutputStream getOos() throws IOException {
     if (m_oos == null) {
         m_oos = новий ObjectOutputStream(m_socket.getOutputStream());
     }
     return m_oos;
}
```
Функція не обмежується простим отриманням m_oos; вона створює об'єкт m_oos, якщо він не був створений раніше. Таким чином, цю функцію було б правильніше назвати CreateOrReturnOos.
</details>
</details>

---