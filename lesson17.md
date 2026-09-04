# Лекция 17: Декораторы

![dekorators.jpeg](images/dekorators.jpeg)

## Введение

В прошлой лекции мы продолжили изучать объектно-ориентированное программирование и познакомились с множественным наследованием, MRO, mixins и магическими методами. Теперь ненадолго вернёмся к функциям, потому что в Python они умеют гораздо больше, чем просто хранить набор инструкций.

Мы уже привыкли писать функцию и вызывать её:

```python
def greet():
    print("Привет!")


greet()
```

Но в Python функция - это объект. Её можно сохранить в переменную, передать другой функции, вернуть из функции и создать внутри другой функции. Именно эти возможности лежат в основе декораторов.

---

## Функции как объекты

Чтобы понять декораторы, сначала нужно разобраться, что значит фраза «функция является объектом». Это означает, что с функцией можно работать почти так же, как с другими значениями: хранить ссылку на неё, передавать её в аргументы и возвращать из других функций.

### Функцию можно сохранить в переменную

```python
def greet():
    return "Привет!"


hello = greet

print(hello())
```

Результат:

```text
Привет!
```

Переменная `hello` не содержит отдельную копию функции. Она ссылается на тот же объект функции, что и имя `greet`.

Важно различать:

```python
hello = greet
```

и:

```python
hello = greet()
```

В первом случае мы сохраняем **саму функцию**, а во втором сначала вызываем `greet()` и сохраняем уже результат её выполнения.

---

### Функцию можно передать другой функции

Поскольку функция является объектом, её можно передать как обычный аргумент.

```python
def apply_function(func):
    func()


def say_hello():
    print("Я функция, которую передали!")


apply_function(say_hello)
```

Результат:

```text
Я функция, которую передали!
```

В вызове:

```python
apply_function(say_hello)
```

мы снова передаём `say_hello` без круглых скобок. Внутри `apply_function()` параметр `func` начинает ссылаться на переданную функцию, а строка:

```python
func()
```

вызывает её.

Такой подход позволяет одной функции работать с разным поведением, которое передаётся ей снаружи.

---

### Функцию можно вернуть из другой функции

Python также позволяет создать функцию внутри другой функции и вернуть её наружу.

```python
def outer():
    def inner():
        return "Я внутренняя функция!"

    return inner


new_function = outer()

print(new_function())
```

Результат:

```text
Я внутренняя функция!
```

Здесь:

```python
return inner
```

возвращает саму функцию. Если бы мы написали:

```python
return inner()
```

то наружу вернулся бы результат её выполнения.

---

### Вложенные функции и замыкания

Функция, объявленная внутри другой функции, называется **вложенной функцией**. Она может использовать значения из внешней функции.

```python
def outer(name):
    def inner():
        return f"Привет, {name}!"

    return inner


hello = outer("Алиса")

print(hello())
```

Результат:

```text
Привет, Алиса!
```

Функция `outer()` уже завершилась, но возвращённая функция `inner()` продолжает помнить значение `name`. Такой механизм называется **замыканием**.

Ещё один пример - создание функций с заранее заданным множителем:

```python
def multiplier(factor):
    def multiply(number):
        return number * factor

    return multiply


double = multiplier(2)
triple = multiplier(3)

print(double(10))
print(triple(10))
```

Результат:

```text
20
30
```

`double()` запоминает `factor = 2`, а `triple()` - `factor = 3`.

Замыкания важны для декораторов, потому что декоратор часто создаёт внутреннюю функцию, которая должна продолжать помнить исходную функцию после завершения внешней.

---

## Декораторы

![dekorator_python.png](images/dekorator_python.png)

**Декоратор** - это функция, которая принимает другую функцию и возвращает новую функцию с дополнительным поведением. При этом исходный код декорируемой функции менять не требуется.

С помощью декораторов можно, например:

- логировать вызовы;
- измерять время выполнения;
- проверять данные;
- проверять права доступа;
- кэшировать результаты;
- выполнять дополнительный код до или после функции.

Можно представить декоратор как обёртку вокруг другой функции.

![dekorator_memes.png](images/dekorator_memes.png)

### Первый декоратор

Создадим обычную функцию:

```python
def say_hello():
    print("Привет, мир!")
```

Теперь напишем декоратор:

```python
def my_decorator(func):
    def wrapper():
        print("До вызова функции")

        func()

        print("После вызова функции")

    return wrapper
```

Применим его вручную:

```python
decorated_hello = my_decorator(say_hello)

decorated_hello()
```

Результат:

```text
До вызова функции
Привет, мир!
После вызова функции
```

Разберём пример. Функция `say_hello` передаётся в `my_decorator()` и попадает в параметр `func`. Затем создаётся вложенная функция `wrapper()`, которая добавляет код до и после вызова `func()`. В конце возвращается именно функция `wrapper`, а не результат её вызова.

После строки:

```python
decorated_hello = my_decorator(say_hello)
```

переменная `decorated_hello` ссылается на `wrapper()`. При этом `wrapper()` продолжает помнить исходную функцию `say_hello` благодаря замыканию.

---

### Синтаксис `@decorator`

Постоянно писать:

```python
say_hello = my_decorator(say_hello)
```

неудобно, поэтому Python предоставляет специальный синтаксис:

```python
@my_decorator
def say_hello():
    print("Привет, мир!")
```

Эта запись эквивалентна:

```python
def say_hello():
    print("Привет, мир!")


say_hello = my_decorator(say_hello)
```

Теперь:

```python
say_hello()
```

вызовет уже функцию-обёртку, внутри которой будет вызвана исходная `say_hello()`.

Главное, что нужно понимать:

```text
@my_decorator
↓
say_hello = my_decorator(say_hello)
```

Символ `@` не создаёт отдельный механизм. Это удобная запись обычного вызова декоратора.

---

## Декораторы и аргументы функции

Наш первый `wrapper()` работает только с функциями без аргументов. Если декорируемая функция принимает параметры, обёртка должна принять их и передать дальше.

Например:

```python
def add(a, b):
    return a + b
```

Универсальная обёртка обычно использует `*args` и `**kwargs`:

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("До вызова функции")

        result = func(*args, **kwargs)

        print("После вызова функции")

        return result

    return wrapper
```

Теперь декоратор можно применить к функции с аргументами:

```python
@my_decorator
def add(a, b):
    return a + b


print(add(5, 10))
```

Результат:

```text
До вызова функции
После вызова функции
15
```

Когда вызывается:

```python
add(5, 10)
```

на самом деле запускается `wrapper(5, 10)`. Аргументы попадают в `args` и `kwargs`, а затем передаются исходной функции:

```python
func(*args, **kwargs)
```

Так один декоратор может работать с функциями с разным количеством аргументов.

---

### Важно возвращать результат

Одна из частых ошибок - вызвать исходную функцию, но не вернуть её результат.

Неправильно:

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        func(*args, **kwargs)

    return wrapper
```

Если функция `add()` возвращает `15`, то `wrapper()` всё равно вернёт `None`, потому что в нём нет `return`.

Правильно:

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)

        return result

    return wrapper
```

Или короче:

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)

    return wrapper
```

Для большинства универсальных декораторов важно помнить две вещи: передать аргументы исходной функции и вернуть её результат.

---

## `functools.wraps`

После декорирования имя функции начинает ссылаться на `wrapper()`. Из-за этого Python может потерять часть информации об исходной функции.

Рассмотрим пример:

```python
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"Вызов функции: {func.__name__}")

        return func(*args, **kwargs)

    return wrapper


@logger
def greet(name):
    """Функция приветствия пользователя."""
    return f"Привет, {name}!"
```

Проверим:

```python
print(greet.__name__)
print(greet.__doc__)
```

Без дополнительной обработки можно получить:

```text
wrapper
None
```

Чтобы сохранить имя, документацию и другую служебную информацию исходной функции, используется `functools.wraps`.

```python
from functools import wraps


def logger(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Вызов функции: {func.__name__}")

        return func(*args, **kwargs)

    return wrapper
```

Теперь:

```python
@logger
def greet(name):
    """Функция приветствия пользователя."""
    return f"Привет, {name}!"


print(greet("Анна"))
print(greet.__name__)
print(greet.__doc__)
```

Результат:

```text
Вызов функции: greet
Привет, Анна!
greet
Функция приветствия пользователя.
```

Поэтому хорошая основа функционального декоратора обычно выглядит так:

```python
from functools import wraps


def decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)

    return wrapper
```

---

## Декораторы с параметрами

Иногда настройки нужно передать не в декорируемую функцию, а в сам декоратор. Например:

```python
@log("DEBUG")
def create_user(name):
    ...
```

Здесь строка `"DEBUG"` является параметром декоратора `log()`. Для этого нужен ещё один уровень вложенности.

```python
from functools import wraps


def log(level):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print(
                f"[{level}] Вызов функции {func.__name__}"
            )

            return func(*args, **kwargs)

        return wrapper

    return decorator
```

Использование:

```python
@log("DEBUG")
def create_user(name):
    print(f"Пользователь {name} создан")


create_user("Anna")
```

Результат:

```text
[DEBUG] Вызов функции create_user
Пользователь Anna создан
```

Запись:

```python
@log("DEBUG")
def create_user(name):
    ...
```

эквивалентна:

```python
create_user = log("DEBUG")(create_user)
```

Здесь у каждой функции своя задача:

```text
log(level)
↓
получает параметры декоратора

decorator(func)
↓
получает декорируемую функцию

wrapper(*args, **kwargs)
↓
получает аргументы при вызове функции
```

Не нужно запоминать три вложенные функции механически. Важно понимать последовательность: сначала создаётся настроенный декоратор, затем ему передаётся функция, а уже потом вызывается получившаяся обёртка.

---

### Настройка через константу

Параметр декоратора может приходить из настроек программы.

```python
DEBUG_MODE = True

LOG_LEVEL = "DEBUG" if DEBUG_MODE else "INFO"
```

После этого:

```python
@log(LOG_LEVEL)
def create_user(name):
    print(f"Пользователь {name} создан")
```

При `DEBUG_MODE = True` функция будет декорирована как:

```python
@log("DEBUG")
```

Важно помнить: аргумент декоратора вычисляется в момент объявления и декорирования функции. Если позже просто изменить `LOG_LEVEL`, уже созданная декорированная функция автоматически не перестроится.

---

## Несколько декораторов

К одной функции можно применить несколько декораторов.

```python
@decorator1
@decorator2
def my_function():
    ...
```

Такая запись эквивалентна:

```python
my_function = decorator1(
    decorator2(my_function)
)
```

То есть декораторы **применяются снизу вверх**.

При вызове функции первым начинает выполняться внешний декоратор.

### Пример

```python
from functools import wraps


def uppercase_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)

        return result.upper()

    return wrapper


def exclamation_decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)

        return result + "!!!"

    return wrapper


@uppercase_decorator
@exclamation_decorator
def greet():
    return "Привет, мир"


print(greet())
```

Результат:

```text
ПРИВЕТ, МИР!!!
```

Сначала исходная функция передаётся в `exclamation_decorator`, а затем получившаяся обёртка передаётся в `uppercase_decorator`.

При вызове порядок выглядит так:

```text
uppercase.wrapper()
↓
exclamation.wrapper()
↓
greet()
```

После выполнения исходной функции результат возвращается обратно через обе обёртки.

---

### Практический пример: логирование и время

```python
import time

from functools import wraps


def logger(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(
            f"[LOG] Вызов функции {func.__name__}"
        )

        return func(*args, **kwargs)

    return wrapper


def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start_time = time.perf_counter()

        result = func(*args, **kwargs)

        end_time = time.perf_counter()

        print(
            f"[TIMER] {func.__name__}: "
            f"{end_time - start_time:.5f} сек."
        )

        return result

    return wrapper


@logger
@timer
def slow_function():
    time.sleep(1)
    print("Функция завершила работу!")


slow_function()
```

Результат будет примерно таким:

```text
[LOG] Вызов функции slow_function
Функция завершила работу!
[TIMER] slow_function: 1.00012 сек.
```

Здесь `timer` применяется первым, а затем его оборачивает `logger`. Поэтому при вызове сначала работает внешний `logger`, внутри него - `timer`, а затем исходная функция.

---

## Кэширование результатов

Иногда функция несколько раз получает одинаковые аргументы и каждый раз выполняет одно и то же вычисление. В такой ситуации результат можно сохранить и при следующем вызове вернуть готовое значение. Такой подход называется **кэшированием**.

Создадим простой декоратор:

```python
from functools import wraps


def cache_result(func):
    stored_results = {}

    @wraps(func)
    def wrapper(n):
        if n in stored_results:
            print("Берём из кэша:", n)

            return stored_results[n]

        print("Вычисляем значение:", n)

        result = func(n)
        stored_results[n] = result

        return result

    return wrapper
```

Применим его к факториалу:

```python
@cache_result
def factorial(n):
    if n == 0:
        return 1

    return n * factorial(n - 1)


print(factorial(5))
print(factorial(5))
```

При первом вызове значения будут вычислены и сохранены. При повторном `factorial(5)` результат уже находится в словаре `stored_results`.

Словарь не исчезает после завершения `cache_result()`, потому что функция `wrapper()` продолжает ссылаться на него. Это снова пример замыкания.

В реальном проекте часто не нужно писать такой декоратор самостоятельно. В стандартной библиотеке есть готовый:

```python
from functools import cache


@cache
def factorial(n):
    if n == 0:
        return 1

    return n * factorial(n - 1)
```

Собственный вариант полезен прежде всего для понимания механизма.

---

## Декораторы для методов класса

Метод класса тоже является функцией, поэтому к нему можно применять обычные декораторы. Главное - помнить, что при вызове обычного метода Python автоматически передаёт объект через `self`.

```python
from functools import wraps


def log_method(func):
    @wraps(func)
    def wrapper(self, *args, **kwargs):
        print(f"Вызов метода: {func.__name__}")

        result = func(self, *args, **kwargs)

        print(
            f"Метод {func.__name__} завершил работу"
        )

        return result

    return wrapper
```

Применим декоратор:

```python
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

    @log_method
    def deposit(self, amount):
        self.balance += amount

        return self.balance
```

Использование:

```python
account = BankAccount("Anna", 1000)

print(account.deposit(500))
```

Результат:

```text
Вызов метода: deposit
Метод deposit завершил работу
1500
```

При вызове:

```python
account.deposit(500)
```

объект `account` автоматически попадает в параметр `self`, а `500` - в `args`.

Декоратор можно написать и через:

```python
def wrapper(*args, **kwargs):
```

Тогда `self` просто окажется первым элементом `args`. Отдельный параметр `self` полезен, если декоратору нужен явный доступ к объекту.

---

## Декоратор в виде класса

Декоратор необязательно писать функцией. Его можно реализовать классом, если объект этого класса умеет вызываться через `__call__()`.

```python
class Log:
    def __init__(self, func):
        self.func = func

    def __call__(self, *args, **kwargs):
        print(f"До: {self.func.__name__}")

        result = self.func(*args, **kwargs)

        print(f"После: {self.func.__name__}")

        return result
```

Использование:

```python
@Log
def hello(name):
    print(f"Привет, {name}!")


hello("Алиса")
```

Результат:

```text
До: hello
Привет, Алиса!
После: hello
```

Запись:

```python
@Log
def hello(name):
    ...
```

эквивалентна:

```python
hello = Log(hello)
```

При создании объекта `Log` метод `__init__()` сохраняет исходную функцию, а при вызове `hello(...)` Python запускает `__call__()`.

Класс-декоратор особенно удобен, если декоратору нужно хранить состояние между вызовами, например количество вызовов функции.

---

## Встроенные декораторы для методов класса

Кроме собственных декораторов, в Python есть встроенные механизмы, которые изменяют способ работы методов класса. В этой лекции нам важны три из них:

- `@staticmethod`;
- `@classmethod`;
- `@property`.

Они решают разные задачи и помогают точнее описывать назначение методов.

---

### `@staticmethod`

Обычный метод автоматически получает объект через `self`. Но иногда функция логически относится к классу, при этом ей не нужны данные ни конкретного объекта, ни самого класса.

В таком случае можно использовать `@staticmethod`.

```python
class Product:
    @staticmethod
    def is_valid_price(price):
        return price >= 0
```

Метод можно вызвать без создания объекта:

```python
print(Product.is_valid_price(100))
print(Product.is_valid_price(-50))
```

Результат:

```text
True
False
```

`@staticmethod` не получает автоматически ни `self`, ни `cls`. Он работает только с теми аргументами, которые мы передали сами.

Статические методы удобно использовать для вспомогательной логики, которая относится к классу по смыслу: валидации, преобразования данных или небольших вычислений.

---

### `@classmethod`

`@classmethod` нужен, когда методу требуется доступ к самому классу. В качестве первого параметра такой метод получает `cls`.

```python
class Product:
    tax_rate = 0.2

    @classmethod
    def set_tax_rate(cls, new_rate):
        cls.tax_rate = new_rate
```

Использование:

```python
Product.set_tax_rate(0.25)

print(Product.tax_rate)
```

Результат:

```text
0.25
```

Здесь `cls` ссылается на класс `Product`, а не на конкретный объект.

Одно из самых полезных применений `@classmethod` - альтернативные конструкторы.

```python
class User:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    @classmethod
    def from_string(cls, user_string):
        name, age = user_string.split(", ")

        return cls(name, int(age))
```

Теперь объект можно создать двумя способами:

```python
user1 = User("Alice", 30)

user2 = User.from_string(
    "Bob, 25"
)
```

Использовать:

```python
return cls(...)
```

лучше, чем:

```python
return User(...)
```

потому что `cls` корректно работает и с наследниками.

```python
class Admin(User):
    pass


admin = Admin.from_string(
    "Alex, 35"
)
```

В этом вызове `cls` будет ссылаться уже на `Admin`, поэтому создастся объект `Admin`.

---

### `@staticmethod` и `@classmethod`

Разницу удобно запомнить так:

| Метод | Что получает автоматически | Когда использовать |
| --- | --- | --- |
| обычный метод | `self` | нужна работа с конкретным объектом |
| `@staticmethod` | ничего | нужна вспомогательная логика |
| `@classmethod` | `cls` | нужна работа с самим классом |

---

### `@property`

`@property` позволяет обращаться к методу так, будто это обычный атрибут. Это удобно, когда за простым чтением или изменением значения должна скрываться дополнительная логика.

Например:

```python
class Person:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname

    @property
    def full_name(self):
        return f"{self.name} {self.surname}"
```

Использование:

```python
person = Person(
    "Иван",
    "Петров"
)

print(person.full_name)
```

Результат:

```text
Иван Петров
```

Мы обращаемся:

```python
person.full_name
```

без круглых скобок, хотя внутри класса `full_name` является методом.

---

### `@property` и setter

Если свойство нужно не только читать, но и изменять, для него можно создать setter.

```python
class Person:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname

    @property
    def full_name(self):
        return f"{self.name} {self.surname}"

    @full_name.setter
    def full_name(self, value):
        name, surname = value.split()

        self.name = name
        self.surname = surname
```

Теперь:

```python
person = Person(
    "Иван",
    "Петров"
)

person.full_name = "Андрей Смирнов"

print(person.full_name)
```

Результат:

```text
Андрей Смирнов
```

Снаружи это выглядит как обычное присваивание, но на самом деле Python вызывает метод, помеченный `@full_name.setter`.

---

### `@property` для валидации

Одно из самых полезных применений `@property` - контроль изменения данных.

```python
class Product:
    def __init__(self, price):
        self.price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        if value < 0:
            raise ValueError(
                "Цена не может быть отрицательной"
            )

        self._price = value
```

Создадим объект:

```python
product = Product(100)

print(product.price)

product.price = 150

print(product.price)
```

Результат:

```text
100
150
```

При попытке:

```python
product.price = -10
```

Python вызовет setter и получит:

```text
ValueError: Цена не может быть отрицательной
```

Обратите внимание, реальное значение хранится в:

```python
self._price
```

А внешний код работает через:

```python
product.price
```

Если внутри getter написать:

```python
return self.price
```

он снова вызовет этот же getter и приведёт к бесконечной рекурсии. Поэтому внутри свойства обычно используют отдельный внутренний атрибут, например `_price`.

---

### Сравнение встроенных декораторов

| Декоратор | Что получает | Основная задача |
| --- | --- | --- |
| `@staticmethod` | только переданные аргументы | вспомогательная логика |
| `@classmethod` | `cls` | работа с классом и альтернативные конструкторы |
| `@property` | `self` | контролируемый доступ к данным объекта |

Эти механизмы часто встречаются в реальном Python-коде, поэтому важно понимать не только их синтаксис, но и задачу, которую каждый из них решает.

---

## Практика

### Система товаров интернет-магазина

Разработайте класс `Product` для работы с товарами интернет-магазина.

Товар должен хранить:

- название;
- цену;
- количество на складе.

Цена должна храниться во внутреннем атрибуте `_price`, а доступ к ней должен происходить через `@property`. При попытке установить отрицательную цену программа должна выбрасывать `ValueError`.

Добавьте статический метод:

```python
is_valid_quantity()
```

который проверяет, что количество является целым числом и не меньше `0`.

Добавьте альтернативный конструктор:

```python
Product.from_string(
    "Keyboard, 1500, 10"
)
```

Он должен использовать `@classmethod` и создавать объект через `cls(...)`.

Создайте декоратор с параметром:

```python
@log("INFO")
```

который выводит уровень логирования и имя вызываемой функции. Используйте `functools.wraps`.

Добавьте в `Product` метод:

```python
sell(quantity)
```

Он должен проверять количество, запрещать продажу большего числа товаров, чем есть на складе, уменьшать остаток и возвращать новое количество. Примените к нему `@log("INFO")`.

Также создайте декоратор:

```python
@timer
```

который измеряет время через `time.perf_counter()`.

Создайте функцию:

```python
process_products(products)
```

и примените к ней сразу два декоратора:

```python
@log("DEBUG")
@timer
def process_products(products):
    ...
```

Создайте несколько товаров:

```python
product1 = Product(
    "Mouse",
    700,
    15
)

product2 = Product.from_string(
    "Keyboard, 1500, 10"
)
```

Проверьте изменение цены, проверку количества, продажу товара и обработку списка товаров.

В конце выведите:

```python
print(product1.sell.__name__)
```

и убедитесь, что благодаря `@wraps` сохранилось имя метода `sell`.

### Дополнительно

Создайте класс-декоратор:

```python
CountCalls
```

который считает количество вызовов функции. Для возможности вызывать объект как функцию используйте `__call__()`.

---

## Практика с AI

Ниже представлен код с несколькими ошибками и спорными решениями:

```python
from functools import wraps


DEBUG_MODE = True
LOG_LEVEL = "DEBUG" if DEBUG_MODE else "INFO"


def log(level):
    def decorator(func):
        def wrapper(*args, **kwargs):
            print(
                f"[{level}] Вызов функции"
            )

            func(*args, **kwargs)

        return wrapper

    return decorator


class Product:
    tax_rate = 0.2

    def __init__(self, name, price, quantity):
        self.name = name
        self.price = price
        self.quantity = quantity

    @staticmethod
    def is_valid_quantity(self, quantity):
        return quantity >= 0

    @classmethod
    def from_string(self, product_string):
        name, price, quantity = product_string.split(", ")

        return Product(
            name,
            price,
            quantity
        )

    @property
    def price(self):
        return self.price

    @price.setter
    def price(self, value):
        if value < 0:
            print("Некорректная цена")

        self.price = value

    @log(LOG_LEVEL)
    def sell(self, quantity):
        if quantity > self.quantity:
            return "Недостаточно товара"

        self.quantity -= quantity

        return self.quantity
```

Используйте AI как помощника для анализа программы, но не просите его сразу переписать весь код.

Попросите AI проверить:

1. Почему в `log()` не используется `@wraps(func)`.
2. Что произойдёт с результатом декорируемой функции.
3. Что неправильно в сигнатуре `@staticmethod`.
4. Почему первым параметром `@classmethod` принято использовать `cls`.
5. Почему в `from_string()` лучше писать `cls(...)`, а не `Product(...)`.
6. Что произойдёт при чтении `self.price` внутри getter.
7. Что произойдёт при `self.price = value` внутри setter.
8. Где лучше хранить настоящее значение цены.
9. Какие дополнительные проверки нужны методу `sell()`.
10. Когда вычисляется `LOG_LEVEL` в записи `@log(LOG_LEVEL)`.

Работайте по принципу:

```text
найти проблему
↓
объяснить причину
↓
предложить направление исправления
↓
исправить самостоятельно
```

После исправления программа должна корректно создавать товары, проверять количество, защищать цену через `@property`, создавать объекты через `@classmethod`, логировать `sell()` и сохранять настоящее имя метода благодаря `@wraps`.

> Не используйте код, который вы не можете самостоятельно объяснить, изменить и проверить.

---

## Домашнее задание

### 1. Декоратор `@welcome`

Создайте декоратор, который перед вызовом функции выводит:

```text
Добро пожаловать!
```

а после выполнения:

```text
Работа функции завершена
```

Он должен работать с `*args`, `**kwargs`, возвращать результат исходной функции и использовать `@wraps`.

---

### 2. Декоратор с параметром

Создайте:

```python
@log("INFO")
```

который выводит уровень логирования и имя функции.

Примените его минимум к двум функциям с разными уровнями логирования.

---

### 3. Декоратор `@timer`

Создайте декоратор, который измеряет время выполнения функции через:

```python
time.perf_counter()
```

Примените его к функции с `time.sleep()` или большим циклом.

---

### 4. Несколько декораторов

Создайте:

```python
@logger
@timer
```

и примените их к одной функции.

Затем поменяйте порядок:

```python
@timer
@logger
```

Сравните результат и объясните разницу между порядком применения декораторов и порядком выполнения обёрток.

---

### 5. Класс `User`

Создайте класс `User`, который хранит имя, email и возраст.

Добавьте:

```python
@staticmethod
def is_valid_age(age):
    ...
```

Возраст должен быть целым числом больше `0`.

Добавьте альтернативный конструктор:

```python
@classmethod
def from_string(cls, user_string):
    ...
```

который создаёт пользователя из строки:

```text
Anna, anna@gmail.com, 25
```

Возраст храните во внутреннем атрибуте `_age` и управляйте им через `@property` и setter.

---

### 6. Класс-декоратор `CountCalls`

Создайте класс-декоратор, который считает количество вызовов функции.

Пример:

```python
@CountCalls
def send_message(message):
    print(message)
```

После трёх вызовов должно выводиться:

```text
Вызов №1
Вызов №2
Вызов №3
```

---

### 7. Система банковского счёта

Создайте класс:

```python
BankAccount
```

Он должен хранить имя владельца, баланс и валюту. Баланс храните во внутреннем атрибуте `_balance` и управляйте им через `@property`.

Добавьте методы:

```python
deposit(amount)
withdraw(amount)
```

Нельзя пополнять или снимать отрицательную сумму, а также снимать больше денег, чем есть на балансе.

Создайте:

```python
@log_operation("INFO")
```

и примените его к `deposit()` и `withdraw()`.

Добавьте:

```python
@staticmethod
def is_valid_amount(amount):
    ...
```

и альтернативный конструктор:

```python
@classmethod
def empty_account(cls, owner, currency):
    ...
```

который создаёт счёт с балансом `0`.

---

### Дополнительно

Создайте декоратор:

```python
@repeat(3)
```

который выполняет функцию указанное количество раз и работает с функциями, принимающими аргументы.

---

## Итоги

На этой лекции мы разобрали декораторы и механизмы Python, на которых они строятся.

| Тема | Главное |
| --- | --- |
| Функции как объекты | функцию можно сохранить, передать и вернуть |
| Замыкание | внутренняя функция может помнить значения внешней |
| Декоратор | принимает функцию и возвращает функцию-обёртку |
| `*args`, `**kwargs` | позволяют передавать аргументы исходной функции |
| `return result` | сохраняет результат декорируемой функции |
| `@wraps` | сохраняет информацию об исходной функции |
| Декоратор с параметрами | позволяет передавать настройки самому декоратору |
| Несколько декораторов | применяются снизу вверх |
| Кэширование | сохраняет уже вычисленные результаты |
| Декоратор метода | должен корректно передавать `self` |
| Класс-декоратор | использует `__call__()` |
| `@staticmethod` | метод не получает автоматически `self` или `cls` |
| `@classmethod` | метод получает класс через `cls` |
| `@property` | позволяет управлять доступом к данным как к атрибуту |

Главная идея обычного функционального декоратора выглядит так:

```python
from functools import wraps


def decorator(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)

    return wrapper
```

Важно понимать не только синтаксис:

```python
@decorator
```

но и то, что фактически происходит:

```python
func = decorator(func)
```

Декораторы становятся намного понятнее, если помнить последовательность: функция передаётся декоратору, внутри создаётся обёртка, а затем эта обёртка заменяет исходную функцию и при вызове добавляет к ней новое поведение.

В следующей лекции мы перейдём от возможностей отдельных классов к проектированию системы и разберём **композицию, абстракцию и архитектуру классов**.
