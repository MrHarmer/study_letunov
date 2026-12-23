# Основные принципы разработки ПО

## 📑 Содержание

- [Что такое ТРПО](#что-такое-трпо)
- [Принципы чистого кода](#принципы-чистого-кода)
  - [KISS](#1-kiss-keep-it-simple-stupid)
  - [YAGNI](#2-yagni-you-arent-gonna-need-it)
  - [DRY](#3-dry-dont-repeat-yourself)
  - [Бритва Оккама](#4-бритва-оккама-occams-razor)
  - [BDUF](#5-bduf-big-design-up-front)
  - [APO](#6-apo-avoid-premature-optimization)
  - [Принцип наименьшего удивления](#7-принцип-наименьшего-удивления)
  - [Закон Деметры (LoD)](#8-закон-деметры-law-of-demeter)
  - [Measure Twice, Cut Once](#9-measure-twice-and-cut-once)
- [Принципы SOLID](#-принципы-solid)
- [Этапы разработки ПО](#-этапы-разработки-по)
- [Принципы работы команды](#-принципы-работы-команды)
- [Инструменты разработки](#-инструменты-разработки)
- [Тенденции 2026–2027](#-тенденции-20262027)
- [FAQ](#-faq)

---

## Что такое ТРПО

**Технология разработки ПО (ТРПО)** — это система инженерных принципов, методов и процессов для создания надёжного, эффективного и экономичного программного продукта с заданными характеристиками.

**Принципы нужны чтобы:**
- Управлять сложностью проекта
- Делать код понятным для команды
- Упрощать тестирование и поддержку
- Вносить изменения без катастрофических затрат

---

## Принципы чистого кода

### 1. KISS (Keep It Simple, Stupid)

> «Будь проще, Саймон»

- Код должен быть **простым и понятным**
- Методы — **должны содержать не более 40–50 строк**
- Каждый метод решает **только одну задачу**
- Сложные условия нужно разбивать на мелкие блоки

**Плюсы:** лёгкость выявления ошибок, простота модификации\
**Минусы:** риск чрезмерного упрощения до потери функциональности

>Предположим, у нас есть задача по созданию простой программы для вычисления факториала числа. Мы хотим следовать принципу KISS и написать программу максимально простую и понятную.
```cpp
#include <iostream>


// Директива для использования пространства имен std
using namespace std;


// Функция для вычисления факториала числа
unsigned long long factorial(int n) {
   unsigned long long result = 1;
   // Используем цикл для умножения чисел от 2 до n
   for (int i = 2; i <= n; ++i) {
       result *= i;
   }
   return result;
}


int main() {
   int num;
   cout << "Enter a number: ";
   cin >> num;


   // Проверка на отрицательные числа
   if (num < 0) {
       cout << "Factorial is not defined for negative numbers." << endl;
   } else {
       // Вывод результата вычисления факториала
       cout << "Factorial of " << num << " is: " << factorial(num) << endl;
   }


   return 0;
}
```

---

### 2. YAGNI (You Aren't Gonna Need It)

> «Вам это не понадобится»

- **Не писать код «на вырост»**
- Начинать с минимальной функциональности
- Добавлять функции только при реальной необходимости
- Тесно связан с гибкими методологиями

**Плюсы:** снижение сложности, гибкость, экономия ресурсов\
**Минусы:** риск недооценки будущих потребностей
>Предположим, у нас есть простая программа, которая должна показать приветствие пользователю. Вместо того, чтобы сразу добавлять директиву using namespace std, функциональность для разных языков, мы начнем с минимальной реализации только на английском языке.
```cpp
#include <iostream>


int main() {
   std::cout << "Hello, world!" << std::endl;
   return 0;
}
```
---

### 3. DRY (Don't Repeat Yourself)

> «Не повторяйся»

- **Любое знание — единственное представление в системе**
- Избегать копирования кода
- Выносить общую логику в функции/классы
- Автоматизировать всё, что можно автоматизировать

**Плюсы:** упрощение поддержки, меньше ошибок\
**Минусы:** излишние абстракции могут усложнить код

---

### 4. Бритва Оккама (Occam's Razor)

> В группе гипотез выбирать ту, что имеет наименьшее количество предположений

- Начинать с **максимально простого кода**
- Увеличивать сложность только при необходимости
- Простой код легче представить, разработать, протестировать и исправить

**Плюсы:** понятность, производительность, меньше ошибок\
**Минусы:** не всегда простое решение — наилучшее
>Предположим, у нас есть программа для определения является ли введенное число простым. Мы можем использовать простой и эффективный алгоритм, который проверяет делится ли число на целые числа от 2 до корня из этого числа. Этот подход следует принципу Бритвы Оккама, так как мы используем наименьшее количество предположений для решения задачи.
```cpp
#include <iostream>
#include <cmath>


// Функция для проверки, является ли число простым
bool isPrime(int num) {
   if (num <= 1) {
       return false;
   }
   int sqrtNum = sqrt(num);
   for (int i = 2; i <= sqrtNum; ++i) {
       if (num % i == 0) {
           return false;
       }
   }
   return true;
}


int main() {
   int num;
   std::cout << "Enter a number: ";
   std::cin >> num;


   if (isPrime(num)) {
       std::cout << num << " is a prime number." << std::endl;
   } else {
       std::cout << num << " is not a prime number." << std::endl;
   }


   return 0;
}
```

---

### 5. BDUF (Big Design Up Front)

> «Сначала большое проектирование»

- **Завершить проектирование до начала реализации**
- Позволяет выявить проблемы на стадии требований
- Изменения требований могут сделать дизайн устаревшим

**Рекомендация:** создать общую архитектуру → разделить требования по приоритетам → реализовывать поэтапно

**Плюсы:** полное понимание системы, снижение рисков\
**Минусы:** недостаточная гибкость, затраты на переработку
>Предположим, у нас есть задача по созданию простого приложения для записи заметок. Вместо того, чтобы сразу создавать подробный план всего приложения с описанием каждой функции и интерфейса, мы начнем с минимального прототипа, который позволит пользователю добавлять и просматривать заметки.
```cpp
#include <iostream>
#include <vector>
#include <string>


class Note {
private:
   std::string content;
public:
   Note(const std::string& content) : content(content) {}


   void display() const {
       std::cout << "Note: " << content << std::endl;
   }
};


class Notebook {
private:
   std::vector<Note> notes;
public:
   void add(const std::string& content) {
       notes.push_back(Note(content));
   }


   void displayAll() const {
       std::cout << "All Notes:" << std::endl;
       for (const auto& note : notes) {
           note.display();
       }
   }
};


int main() {
   Notebook notebook;
   notebook.add("First note");
   notebook.add("Second note");


   notebook.displayAll();


   return 0;
}
```

---

### 6. APO (Avoid Premature Optimization)

> «Избегайте преждевременной оптимизации» — Дональд Кнут

- Корень всего зла в программировании — **преждевременная оптимизация**
- Сначала — **функциональность**, потом — оптимизация
- Оптимизировать только на основе **реальных измерений**

**Плюсы:** скорость разработки, читаемость кода\
**Минусы:** риск упустить возможности оптимизации
>Предположим, у нас есть задача по написанию программы для нахождения суммы элементов в массиве. Мы начнем с простой и понятной реализации, а затем, если это будет необходимо, проведем оптимизацию кода.
```cpp
#include <iostream>
#include <vector>


// Функция для нахождения суммы элементов в массиве
int sum(const std::vector<int>& array) {
   int result = 0;
   for (int num : array) {
       result += num;
   }
   return result;
}


int main() {
   std::vector<int> array = {1, 2, 3, 4, 5};


   // Вывод суммы элементов массива
   std::cout << "Sum of elements: " << sum(array) << std::endl;


   return 0;
}
```

---

### 7. Принцип наименьшего удивления

- Компоненты системы должны вести себя **так, как ожидают пользователи**
- Результаты должны быть **очевидны, предсказуемы и последовательны**
- Стремиться соответствовать **ментальным моделям** людей
- Внимание современных пользователей резко упало — привлекать его быстро

---

### 8. Закон Деметры (Law of Demeter)

> Принцип минимальной связности

- Объект должен иметь доступ только к **своим непосредственным «друзьям»**
- **Не обращаться к «друзьям друзей»** через поля
- Уменьшать связанность между классами

**Рекомендации:**
- Обеспечить независимость объектов
- Помещать связанные классы в один пакет/модуль
- Использовать интерфейсы для взаимодействия

**Плюсы:** гибкость, тестируемость, поддерживаемость\
**Минусы:** увеличение количества классов
>Предположим, у нас есть класс Person, который представляет человека, и класс Job, который представляет рабочую должность. Мы хотим, чтобы Person имел метод для установки рабочей должности, но мы не хотим, чтобы Person напрямую имел доступ к деталям класса Job. Вместо этого мы можем передать только необходимую информацию о должности.
```cpp
#include <iostream>
#include <string>
// Класс для представления рабочей должности
class Job {
private:
   std::string title;
public:
   Job(const std::string& t) : title(t) {}


   const std::string& getTitle() const {
       return title;
   }
};
// Класс для представления человека
class Person {
private:
   std::string name;
   Job* job;
public:
   Person(const std::string& n) : name(n), job(nullptr) {}
   void setJobTitle(const std::string& title) {
       // Создаем объект Job с переданным названием должности
       Job newJob(title);
       // Передаем только необходимую информацию (название должности)
       setJob(&newJob);
   }
   void setJob(Job* newJob) {
       job = newJob;
   }
   void displayInfo() const {
       std::cout << "Name: " << name << std::endl;
       if (job) {
           std::cout << "Job title: " << job->getTitle() << std::endl;
       } else {
           std::cout << "No job assigned" << std::endl;
       }
   }
};


int main() {
   Person person("Alice");
   person.setJobTitle("Software Engineer");
   person.displayInfo();
   return 0;
}
```

---

### 9. Measure Twice and Cut Once

> «Дважды отмерь и один раз отрежь»

- Некачественный этап требований → **более 50% проблем**
- Дважды проверять все требования
- Тестировать проект **с самых основ**
- Разработать системный подход к процессу

---

## 🧱 Принципы SOLID

> Пять принципов объектно-ориентированного программирования и дизайна. Сформулированы **Робертом Мартином (Uncle Bob)**.

| Принцип | Расшифровка | Суть |
|---------|-------------|------|
| **S** — SRP | Single Responsibility Principle | У класса должна быть **только одна причина для изменения** |
| **O** — OCP | Open/Closed Principle | Открыт для расширения, **закрыт для модификации** |
| **L** — LSP | Liskov Substitution Principle | Подтипы должны **заменять базовые классы** без потери корректности |
| **I** — ISP | Interface Segregation Principle | Клиенты **не должны зависеть** от неиспользуемых методов |
| **D** — DIP | Dependency Inversion Principle | Зависимости строятся на **абстракциях**, а не на реализациях |

---

### S — SRP (Принцип единственной ответственности)

> Каждый объект должен иметь **одну и только одну причину для изменения**

**Пример:**
- ❌ Плохо: класс управляет подключением к БД **и** выполняет SQL-запросы
- ✅ Хорошо: разделить на два класса — `FileReader` и `FileWriter`

```cpp
class FileReader {
public:
   std::string read(const std::string& filename) {
       std::ifstream file(filename);
       std::string content;
       if (file.is_open()) {
           std::getline(file, content, '\0');
           file.close();
       }
       return content;
   }
};

class FileWriter {
public:
   void write(const std::string& filename, const std::string& content) {
       std::ofstream file(filename);
       if (file.is_open()) {
           file << content;
           file.close();
       }
   }
};

int main() {
   FileReader reader;
   std::string content = reader.read("example.txt");
   std::cout << "Read from file: " << content << std::endl;

   FileWriter writer;
   writer.write("output.txt", "Hello, World!");

   return 0;
}
```

---

### O — OCP (Принцип открытости/закрытости)

> Программные сущности **открыты для расширения**, но **закрыты для модификации**

*Плохой пример:* Изменение кода фильтрации для добавления новых условий.

*Хороший пример:* Создание набора фильтров, каждый из которых реализует конкретное условие фильтрации. Новые фильтры могут быть добавлены без изменения существующего кода.

```cpp
#include <iostream>

class Shape {
public:
   virtual double calculateArea() const = 0;
};

class Rectangle : public Shape {
private:
   double width;
   double height;
public:
   Rectangle(double w, double h) : width(w), height(h) {}
   double calculateArea() const override {
       return width * height;
   }
};

class Circle : public Shape {
private:
   double radius;
public:
   Circle(double r) : radius(r) {}
   double calculateArea() const override {
       return 3.14 * radius * radius;
   }
};

int main() {
   Rectangle rect(5, 10);
   std::cout << "Area of rectangle: " << rect.calculateArea() << std::endl;

   Circle circle(7);
   std::cout << "Area of circle: " << circle.calculateArea() << std::endl;

   return 0;
}
```

---

### L — LSP (Принцип подстановки Барбары Лисков)

> Объекты должны быть **заменяемыми** на экземпляры их подтипов без изменения правильности программы

**Пример:**
- ❌ Плохо: `Penguin` наследует `Bird` с методом `fly()`, но не летает
- ✅ Хорошо: выделить интерфейс `FlyingBird` для летающих птиц

```cpp
#include <iostream>


class Bird {
public:
   virtual void fly() const {
       std::cout << "Flying..." << std::endl;
   }
};


class Penguin : public Bird {
public:
   void fly() const override {
       std::cout << "I can't fly!" << std::endl;
   }
};


void makeBirdFly(const Bird& bird) {
   bird.fly();
}


int main() {
   Bird bird;
   Penguin penguin;


   makeBirdFly(bird);
   makeBirdFly(penguin);


   return 0;
}
```

---

### I — ISP (Принцип разделения интерфейса)

> Клиенты **не должны зависеть** от методов, которые они не используют

**Пример:**
- ❌ Плохо: один интерфейс `Worker` с методами `work()` и `eat()`
- ✅ Хорошо: разделить на `Worker` и `Eater`

```cpp
#include <iostream>


class Worker {
public:
   virtual void work() const = 0;
};


class Eater {
public:
   virtual void eat() const = 0;
};


class OfficeWorker : public Worker {
public:
   void work() const override {
       std::cout << "Working in the office..." << std::endl;
   }
};


class FactoryWorker : public Worker, public Eater {
public:
   void work() const override {
       std::cout << "Working in the factory..." << std::endl;
   }


   void eat() const override {
       std::cout << "Eating lunch..." << std::endl;
   }
};


int main() {
   OfficeWorker officeWorker;
   officeWorker.work();


   FactoryWorker factoryWorker;
   factoryWorker.work();
   factoryWorker.eat();


   return 0;
}
```

---

### D — DIP (Принцип инверсии зависимостей)

> Модули верхнего уровня **не должны зависеть** от модулей нижнего уровня. Оба должны зависеть от **абстракций**.

**Пример:** класс `Switch` зависит от интерфейса `Switchable`, а не от конкретного `Light`

```cpp
#include <iostream>


class Switchable {
public:
   virtual void turnOn() const = 0;
   virtual void turnOff() const = 0;
};


class Light : public Switchable {
public:
   void turnOn() const override {
       std::cout << "Light is on" << std::endl;
   }


   void turnOff() const override {
       std::cout << "Light is off" << std::endl;
   }
};


class Switch {
private:
   const Switchable& device;
public:
   Switch(const Switchable& s) : device(s) {}


   void toggle() {
       // Some logic to toggle the device
       if (isOn) {
           device.turnOff();
           isOn = false;
       } else {
           device.turnOn();
           isOn = true;
       }
   }
private:
   bool isOn = false;
};


int main() {
   Light light;
   Switch lightSwitch(light);


   lightSwitch.toggle();
   lightSwitch.toggle();


   return 0;
}
```

---

## 🔄 Этапы разработки ПО

1. **Проектирование** — определение общей концепции, приоритетов
2. **Планирование** — бюджет, инфраструктура, инструменты, постановка задач
3. **Разработка** — написание кода, создание решений
4. **Сборка и тестирование** — проверка работоспособности
5. **Развёртывание** — поставка готового кода
6. **Техобслуживание и поддержка** — сопровождение в эксплуатации
7. **Контроль** — доработка в процессе использования

---

## 🛠 Инструменты разработки

| Инструмент | Назначение |
|------------|------------|
| **Agile** | Управление процессом разработки |
| **DevOps** | Автоматизация, интеграция команд |
| **Confluence** | Обмен проектной документацией |
| **Jira Software** | Управление задачами и проектами |
| **Trello** | Упорядочивание и отслеживание задач |
| **CI/CD** | Автоматизация интеграции и развёртывания |
| **Bitbucket** | Совместная проверка кода, управление Git |
| **Google Cloud** | Хостинг для размещения кода |
| **Jira Service Management** | Регистрация и решение запросов клиентов |
| **Compass** | Универсальная программа для разработчиков |

---

## 🚀 Тенденции 2026–2027

- **ИИ-ассистенты** — помощь в написании кода, поиске ошибок, архитектурных решениях
- **DevSecOps** — безопасность встраивается во все этапы разработки
- **Low-code / No-code** — создание приложений без глубоких знаний программирования
- **Баланс классики и новизны** — успешен тот, кто сочетает фундаментальные принципы с новыми инструментами

---

## ❓ FAQ

**Что важнее — принципы или сроки?**
> На ранних этапах можно пожертвовать некоторыми принципами ради скорости. Но для долгосрочного продукта игнорирование принципов приведёт к техническому долгу и ещё большим задержкам.

**Можно ли нарушать SOLID?**
> Можно, но нужно понимать последствия. SOLID — не догма, а руководство. Нарушение в изолированном участке кода может быть оправдано.

**Как внедрить принципы в legacy-проект?**
> Начинать с малого: выделить проблемный участок, причесать его. Использовать принцип бойскаута: оставлять код чище, чем нашли. Постепенно добавлять тесты, выделять модули, рефакторить.

**Обязательно ли знать все принципы новичку?**
> Знать — обязательно. Применять все сразу — не нужно. Начать с KISS и DRY, понимания основ тестирования. По мере опыта SOLID станет естественным инструментом.

---

## 📌 Итог

Принципы разработки ПО помогают:
- Бороться со сложностью
- Создавать надёжные и гибкие системы
- Снижать затраты на поддержку
- Ускорять вывод новых функций на рынок
- Работать слаженно и с меньшим стрессом

> **Умение применять фундаментальные принципы — главный навык, отделяющий профессионала от любителя.**

---

## 📚 Источники

1. [Принципы разработки ПО 2026-2027: методологии проектирования программного обеспечения](https://www.calend.ru/articles/principy-razrabotki-po-2026-2027-metodologii-proektirovaniya-programmnogo-obespecheniya/)
2. [10 важнейших принципов разработки программного обеспечения](https://habr.com/ru/articles/589489/)
3. [Основные принципы разработки (SOLID, KISS и т. д.)](https://habr.com/ru/articles/810941/)
4. [Этапы, основные принципы и инструменты разработки программного обеспечения](https://vitvet.com/articles/principy_i_instrumenty_razrabotki_programmnogo_obespecheniya/)
