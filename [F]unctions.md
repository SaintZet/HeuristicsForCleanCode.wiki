> “Programming is about breaking something big and impossible into something small and quite real.”

― Jazzwant

---

## [F01]: Too Many Arguments

Functions should have a small number of arguments. No argument is best, followed by one, two, and three. More than three is very questionable and should be avoided with prejudice.

Example: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF01%5D%20Too%20Many%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF01%5D%20Too%20Many%20Arguments.java)

<br>
<details> 
  <summary><b>[F01]: Слишком много аргументов<b></summary>
<hr>

   Функции должны иметь небольшое количество аргументов. Лучше всего, когда аргументов вообще нет; далее следуют функции с одним, двумя и тремя аргументами. Функции с четырьмя и более аргументами весьма сомнительны; старайтесь не использовать их в своих программах.

Пример: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF01%5D%20Too%20Many%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF01%5D%20Too%20Many%20Arguments.java)

</details>

<br>
<details> 
  <summary><b>[F01]: Занадто багато аргументів<b></summary>
<hr>

   Функції повинні мати невелику кількість аргументів. Найкраще, коли аргументів взагалі немає; далі йдуть функції з одним, двома та трьома аргументами. Функції з чотирма та більше аргументами дуже сумнівні; намагайтеся не використовувати їх у своїх програмах.

Приклад: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF01%5D%20Too%20Many%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF01%5D%20Too%20Many%20Arguments.java)

</details>

---

## [F02]: Output Arguments

Output arguments are counterintuitive. Readers expect arguments to be inputs, not outputs. If your function must change the state of something, have it change the state of the object it is called on.

Example: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF02%5D%20Output%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF02%5D%20Output%20Arguments.java)

<br>
<details> 
  <summary><b>[F02]: Выходные аргументы<b></summary>
<hr>

   Выходные аргументы противоестественны. Читатель кода ожидает, что аргументы используются для передачи входной, а не выходной информации. Если ваша функция должна изменять чье-либо состояние, пусть она изменяет состояние объекта, для которого она вызывалась.

Пример: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF02%5D%20Output%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF02%5D%20Output%20Arguments.java)

</details>

<br>
<details> 
  <summary><b>[F02]: Вихідні аргументи<b></summary>
<hr>

   Вихідні аргументи є протиприродними. Читач коду очікує, що аргументи використовуються передачі вхідний, а чи не вихідний інформації. Якщо ваша функція повинна змінювати стан, нехай вона змінює стан об'єкта, для якого вона викликалася.

Приклад: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF02%5D%20Output%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF02%5D%20Output%20Arguments.java)

</details>

---

## [F03]: Flag Arguments

Boolean arguments loudly declare that the function does more than one thing. They are confusing and should be eliminated.

Example: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF03%5D%20Flag%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF03%5D%20Flag%20Arguments.java)

<br>
<details> 
  <summary><b>[F03]: Флаги в аргументах<b></summary>
<hr>

   Логические аргументы явно указывают на то, что функция выполняет более одной операции. Они сильно запутывают код. Исключите их из своих программ.

Пример: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF03%5D%20Flag%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF03%5D%20Flag%20Arguments.java)

</details>

<br>
<details> 
  <summary><b>[F03]: Прапори в аргументах<b></summary>
<hr>

   Логічні аргументи явно вказують на те, що функція виконує більше однієї операції. Вони сильно заплутують код. Виключіть їх зі своїх програм.

Приклад: [C#](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/C%23/%5BF%5Dunctions/%5BF03%5D%20Flag%20Arguments.cs) | [Java](https://github.com/SaintZet/HeuristicsForClearCode/blob/master/Java/%5BF%5Dunctions/%5BF03%5D%20Flag%20Arguments.java)

</details>

---

## [F04]: Dead Function

Methods that are never called should be discarded. Keeping dead code around is wasteful. Don’t be afraid to delete the function. Remember, your source code control system still remembers it.

<br>
<details> 
  <summary><b> [F04]: Мертвые функции<b></summary>
<hr>

   Если метод ни разу не вызывается в программе, то его следует удалить. Хранить «мертвый код» расточительно. Не бойтесь удалять мертвые функции. Не забудьте, что система управления исходным кодом позволит восстановить их в случае необходимости.
</details>

<br>
<details> 
  <summary><b> [F04]: Мертві функції<b></summary>
<hr>
   Якщо метод жодного разу не викликається у програмі, його слід видалити. Зберігати «мертвий код» марнотратно. Не бійтеся видаляти мертві функції. Не забудьте, що система керування вихідним кодом дозволить відновити їх у разі потреби.

</details>

---