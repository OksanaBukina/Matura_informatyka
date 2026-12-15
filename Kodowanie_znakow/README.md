# Стандарты кодирования символов
*Standardy kodowania znaków*

**Тема:** как компьютер представляет буквы, цифры и специальные символы в виде чисел и двоичных кодов.  
*Temat: W jaki sposób komputer reprezentuje litery, cyfry i znaki specjalne za pomocą liczb i kodów binarnych.*

---

## 1. Зачем нужно кодирование символов? (Dlaczego kodowanie znaków jest potrzebne?)

Человек воспринимает информацию в виде букв, цифр и знаков (*litery, cyfry i znaki*): A, B, C; а, б, в; 1, 2, 3; !, ?, @, #; €, ł, ą, ż.

Но компьютер не понимает буквы непосредственно. Он работает с двоичными данными (*dane binarne*) — последовательностями нулей и единиц.

Поэтому каждый символ (*znak*) должен быть представлен определённым числовым кодом (*kod liczbowy*).

### Как символ попадает в компьютер?

**Символ (Znak):** A  
↓  
**Таблица кодирования (Tabela kodowania)**  
↓  
**Числовой код (Kod liczbowy):** 65  
↓  
**Двоичный код (Kod binarny):** 01000001

Таким образом, буква A хранится в виде последовательности битов `01000001` (в 8-битном представлении).

**Главная идея:** кодирование символов (*kodowanie znaków*) — это установление соответствия между символами и числовыми кодами.

---

## 2. Основные понятия (Podstawowe pojęcia)

| Русский термин | Polski termin | Объяснение |
|---|---|---|
| Бит | Bit | Минимальная единица информации: 0 или 1 |
| Байт | Bajt | Обычно 8 бит |
| Символ | Znak | Буква, цифра или специальный знак |
| Код | Kod | Числовое представление символа |
| Кодирование | Kodowanie | Процесс преобразования информации в определённый код |
| Кодировка | Kodowanie / sposób kodowania | Правило преобразования символов в байты |
| Набор символов | Zestaw znaków | Совокупность символов |
| Кодовая позиция | Punkt kodowy | Числовой номер символа в таблице кодирования или наборе символов (например, в Unicode) |
| Кодовая таблица | Tablica kodowa | Таблица соответствия символов и кодов |
| Двоичная система | System binarny | Система счисления с основанием 2 |
| Десятичная система | System dziesiętny | Система счисления с основанием 10 |
| Шестнадцатеричная система | System szesnastkowy | Система счисления с основанием 16 |
| Последовательность битов | Sekwencja bitów | Последовательность нулей и единиц |

### Сколько информации можно закодировать?

Если у нас есть 1 бит (*bit*), возможны два значения: 0 и 1. Если 2 бита (*2 bity*), возможны четыре комбинации: 00, 01, 10, 11.

Количество возможных комбинаций рассчитывается по формуле:

$$N = 2^n$$

Где:
- $N$ — количество комбинаций (*liczba kombinacji*);
- $n$ — количество битов (*liczba bitów*).

| Количество бит (Liczba bitów) | Возможных комбинаций (Liczba kombinacji) |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 4 | 16 |
| 7 | 128 |
| 8 | 256 |
| 16 | 65 536 |

**Пример задачи (Przykładowe zadanie)**

*Ile różnych znaków można zakodować za pomocą 8 bitów?*

Сколько различных символов можно закодировать с помощью 8 бит?

$$N = 2^8 = 256$$

Ответ (*Odpowiedź*): 256 символов (*256 znaków*).

---

## 3. ASCII — American Standard Code for Information Interchange

**ASCII — один из первых распространённых стандартов кодирования текста (standard kodowania tekstu).**

Появился в 1963 году и использует 7 бит для каждого символа (в памяти 7-битный код обычно дополняют ведущим нулём до 8 бит, то есть до 1 байта).

С помощью 7 бит можно закодировать:

$$2^7 = 128$$

То есть 128 кодовых позиций (*punktów kodowych / pozycji kodowych*): от 0 до 127.

ASCII включает:
- английские заглавные и строчные буквы (*wielkie i małe litery*);
- цифры от 0 до 9 (*cyfry*);
- знаки препинания (*znaki interpunkcyjne*);
- специальные управляющие символы (*znaki sterujące*).

### Таблица основных символов ASCII (Tabela podstawowych znaków ASCII)

| Символ (Znak) | Десятичный код (Kod dziesiętny) | Двоичный код (Kod binarny, 8 bitów) |
|---|---:|---|
| A | 65 | 01000001 |
| B | 66 | 01000010 |
| C | 67 | 01000011 |
| a | 97 | 01100001 |
| b | 98 | 01100010 |
| 0 | 48 | 00110000 |
| 1 | 49 | 00110001 |
| Пробел (Spacja) | 32 | 00100000 |
| ! | 33 | 00100001 |

Обрати внимание:
- Заглавная A имеет код 65.
- Строчная a имеет код 97.
- Цифра 0 имеет код 48.

Очень важно: символ `0` и числовое значение 0 — не одно и то же. Символ `0` в ASCII имеет код 48.

### Как устроена нумерация букв? (Numeracja liter)

Английские заглавные буквы идут последовательно:

| Буква (Litera) | Код (Kod) |
|---|---:|
| A | 65 |
| B | 66 |
| C | 67 |
| D | 68 |
| ... | ... |
| Z | 90 |

Строчные буквы:

| Буква (Litera) | Код (Kod) |
|---|---:|
| a | 97 |
| b | 98 |
| c | 99 |
| ... | ... |
| z | 122 |

Код строчной латинской буквы на 32 больше кода соответствующей заглавной буквы:

$$97 - 65 = 32$$

### Недостаток ASCII (Wady ASCII)

ASCII не содержит:
- русских букв (*liter cyrylicy*);
- польских букв ą, ć, ę, ł, ń, ó, ś, ź, ż;
- большинства символов других языков.

Поэтому появились расширенные и другие кодировки (*rozszerzone kodowania*).

---

## 4. Расширенные кодировки — Extended ASCII (Rozszerzone kodowania)

В некоторых системах использовалось 8 бит на символ.

$$2^8 = 256$$

Это позволило использовать 256 кодовых позиций вместо 128. Дополнительные позиции применялись для национальных алфавитов (*alfabety narodowe*), специальных знаков (*znaki specjalne*) и других символов.

Но возникла проблема: **не существовало одной универсальной расширенной ASCII-кодировки.** Разные системы использовали разные таблицы.

| Кодировка | Назначение |
|---|---|
| Windows-1251 | Кириллица (*cyrylica*) |
| Windows-1250 | Центральноевропейские языки (*języki środkowoeuropejskie*), включая польский |
| ISO-8859-2 | Центральноевропейские языки |
| KOI8-R | Кириллица |

Один и тот же байт (*bajt*) мог обозначать разные символы в разных кодировках.

### Пример проблемы (Przykład problemu)

Представим, что текст записан в Windows-1251, а открывается программой, которая ожидает Windows-1250. В результате вместо нормальных букв могут появиться непонятные символы.

Это называется проблемой несовместимости кодировок (*problem niezgodności kodowań*).

---

## 5. Unicode — универсальный стандарт символов (Uniwersalny standard znaków)

Unicode создан для того, чтобы разные языки и системы могли использовать единый стандарт символов.

Unicode содержит кодовые позиции (*punkty kodowe*) для символов практически всех письменностей мира, а также:
- математические символы (*symbole matematyczne*);
- валюты (*waluty*);
- музыкальные знаки (*znaki muzyczne*);
- эмодзи (*emoji*);
- специальные технические символы (*specjalne symbole techniczne*).

Каждому символу присваивается уникальная кодовая позиция (*unikalny punkt kodowy*).

### Примеры кодов Unicode (Przykłady kodów Unicode)

| Символ (Znak) | Название (Nazwa) | Unicode |
|---|---|---|
| A | Latin Capital Letter A | U+0041 |
| a | Latin Small Letter A | U+0061 |
| А | Cyrillic Capital Letter A | U+0410 |
| Б | Cyrillic Capital Letter Be | U+0411 |
| я | Cyrillic Small Letter Ya | U+044F |
| ł | Latin Small Letter L with Stroke | U+0142 |
| € | Euro Sign | U+20AC |
| 😀 | Grinning Face | U+1F600 |

Обрати внимание: латинская A и русская А выглядят почти одинаково, но имеют разные коды:
- Латинская A — U+0041.
- Русская А — U+0410.

Это разные символы (*różne znaki*).

### Что означает U+0041?

Это запись Unicode-кода в шестнадцатеричной системе счисления (*system szesnastkowy*).
- U+ — обозначение Unicode-кодовой позиции;
- 0041 — значение в шестнадцатеричной системе.

Переведём 41 из шестнадцатеричной системы в десятичную:

$$4 \cdot 16 + 1 = 65$$

Следовательно, кодовой позиции `U+0041` соответствует десятичное число 65 ($0041_{16} = 65_{10}$).

---

## 6. UTF-8, UTF-16 и UTF-32

Здесь очень важно не путать Unicode и UTF-8.

**Unicode определяет кодовые позиции символов, а UTF-8, UTF-16 и UTF-32 — способы представления этих кодовых позиций в памяти и файлах.**

Польская терминология:
- UTF-8 — *kodowanie UTF-8*;
- UTF-16 — *kodowanie UTF-16*;
- UTF-32 — *kodowanie UTF-32*;
- представление в памяти — *reprezentacja w pamięci*;
- количество байтов — *liczba bajtów*.

### UTF-8

Самая распространённая кодировка Unicode в интернете.

Особенности:
- использует от 1 до 4 байт (*od 1 do 4 bajtów*);
- совместима с ASCII;
- символы ASCII (английские буквы, цифры, базовые знаки, `U+0000`–`U+007F`) занимают 1 байт;
- многие европейские символы (в том числе польские буквы с диакритикой и кириллица, `U+0080`–`U+07FF`) занимают 2 байта;
- остальные символы основной многоязычной плоскости (`U+0800`–`U+FFFF`, например `€`) занимают 3 байта;
- символы за её пределами (`U+10000`–`U+10FFFF`, например многие эмодзи) занимают 4 байта.

| Символ (Znak) | Unicode | UTF-8 |
|---|---|---|
| A | U+0041 | 1 байт |
| ł | U+0142 | 2 байта |
| € | U+20AC | 3 байта |
| 😀 | U+1F600 | 4 байта |

### UTF-16

Использует:
- 2 байта для большинства символов (основная многоязычная плоскость);
- 4 байта для символов за пределами основной многоязычной плоскости Unicode.

### UTF-32

Использует фиксированные 4 байта для каждой кодовой позиции.

### Сравнение (Porównanie)

| Кодировка (Kodowanie) | Размер (Rozmiar) |
|---|---|
| UTF-8 | 1–4 байта |
| UTF-16 | 2 или 4 байта |
| UTF-32 | 4 байта |

**Сравним представление буквы A (Porównajmy reprezentację litery A).**

Все три формата представляют одну и ту же кодовую позицию U+0041.

- **UTF-8 (1 байт):** 41
- **UTF-16 (2 байта):** 00 41
- **UTF-32 (4 байта):** 00 00 00 41

Показана запись в шестнадцатеричном виде с порядком байтов Big Endian. В файлах UTF-16 и UTF-32 порядок байтов может быть другим (Little Endian).

---

## 7. Шестнадцатеричная система счисления (System szesnastkowy)

Для работы с кодировками очень полезно понимать шестнадцатеричную систему (*system szesnastkowy*).

Она использует 16 символов:

| Десятичная (Dziesiętna) | Шестнадцатеричная (Szesnastkowa) |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |
| 6 | 6 |
| 7 | 7 |
| 8 | 8 |
| 9 | 9 |
| 10 | A |
| 11 | B |
| 12 | C |
| 13 | D |
| 14 | E |
| 15 | F |

Например:

$$41_{16} = 4 \cdot 16 + 1 = 65_{10}$$

А:

$$20_{16} = 2 \cdot 16 = 32_{10}$$

Поэтому код пробела в ASCII — $32_{10}$, или $20_{16}$ в шестнадцатеричной системе.

---

## 8. Кодирование символов в Python (Kodowanie znaków w Pythonie)

В Python есть встроенные функции и методы (*wbudowane funkcje i metody*):

- `ord()` — возвращает числовую кодовую позицию символа;
- `chr()` — возвращает символ по числовой кодовой позиции;
- `encode()` — преобразует строку в байты;
- `decode()` — преобразует байты обратно в строку.

### Функция ord()

```python
znak = 'A'
kod = ord(znak)
print(kod)
```

Результат (*Wynik*): `65`.

### Функция chr()

```python
kod = 65
znak = chr(kod)
print(znak)
```

Результат: `A`.

### Перевод числа в двоичную систему (Konwersja liczby na system binarny)

```python
kod = ord('A')
print(bin(kod))
```

Результат: `0b1000001`.

Если необходимо получить ровно 8 бит:

```python
print(format(kod, '08b'))
```

Результат: `01000001`.

### Перевод строки в байты UTF-8 (Konwersja tekstu na bajty UTF-8)

```python
tekst = "Ala ma kota"
dane = tekst.encode("utf-8")
print(dane)
```

Результат: `b'Ala ma kota'`.

Попробуем польскую букву:

```python
tekst = "ł"
print(tekst.encode("utf-8"))
```

Результат: `b'\xc5\x82'`.

Почему два байта? Потому что буква `ł` в UTF-8 занимает 2 байта.

### Сколько байтов занимает строка? (Ile bajtów zajmuje tekst?)

```python
tekst = "Ala ma kota"
print(len(tekst))
print(len(tekst.encode("utf-8")))
```

Результат: `11` и `11`.

А теперь:

```python
tekst = "Zażółć"
print(len(tekst))
print(len(tekst.encode("utf-8")))
```

Результат: `6` и `10`. Здесь количество символов и байтов будет разным.

Это очень важное различие:
- `len(tekst)` — количество символов (кодовых позиций Unicode) в строке Python;
- `len(tekst.encode("utf-8"))` — количество байтов в UTF-8.

---

## 9. Важная особенность: символ, байт и кодовая позиция — не одно и то же

*Znak, bajt i punkt kodowy — to nie to samo.*

Представим слово:

```python
tekst = "Ał😀"
```

В нём три символа Python, но в UTF-8:
- A — 1 байт;
- ł — 2 байта;
- 😀 — 4 байта.

Всего:

$$1 + 2 + 4 = 7\text{ байт}$$

Проверим:

```python
print(len(tekst))
print(len(tekst.encode("utf-8")))
```

Результат:

```text
3
7
```

Важное уточнение: Unicode-кодовая позиция не всегда соответствует одному визуально воспринимаемому символу. Например, некоторые буквы с диакритическими знаками могут состоять из нескольких кодовых позиций (базовой буквы и комбинируемого диакритического знака).

---

## 10. Что такое mojibake? (Co to jest mojibake?)

Это ситуация, когда текст отображается неправильно из-за использования неправильной кодировки при чтении.

Например, вместо польского слова `Zażółć` можно увидеть набор непонятных символов.

Причина: данные были записаны в одной кодировке, а прочитаны в другой.

Чтобы избежать этого, при работе с файлами в Python желательно явно указывать UTF-8.

```python
plik = open("tekst.txt", "r", encoding="utf-8")
tekst = plik.read()
plik.close()
```

Или более правильно:

```python
with open("tekst.txt", "r", encoding="utf-8") as plik:
    tekst = plik.read()
```

---

## 11. Практические задания (Zadania praktyczne)

Теперь проверим знания. Сначала попробуй выполнить задания самостоятельно, а затем проверь ответы.

### Задание 1. Теория (Zadanie 1. Teoria)

#### Тест по теории (7 вопросов с проверкой ответов)

**1. Сколько различных значений можно представить с помощью 7 бит?**
- 64
- 128
- 256
- 512

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `128` — $2^7 = 128$.

</details>

**2. Какой стандарт изначально использует 7 бит?**
- UTF-8
- ASCII
- UTF-32
- Unicode

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `ASCII` — базовый стандарт ASCII использует 7 бит.

</details>

**3. Какой код у латинской буквы `A` в ASCII?**
- 48
- 65
- 97
- 90

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `65` — буква `A` имеет десятичный код 65.

</details>

**4. Какой стандарт предназначен для универсального набора символов?**
- ASCII
- Windows-1251
- Unicode
- KOI8-R

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `Unicode` — Unicode присваивает кодовые позиции символам разных письменностей.

</details>

**5. Сколько байтов может занимать символ в UTF-8?**
- Всегда 1
- Всегда 2
- От 1 до 4
- Всегда 4

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `От 1 до 4` — кодировка UTF-8 использует от 1 до 4 байт.

</details>

**6. Что делает функция `ord()` в Python?**
- Преобразует число в символ
- Возвращает кодовую позицию символа
- Считает байты
- Переводит в двоичную систему

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `Возвращает кодовую позицию символа` — например, `ord('A')` возвращает `65`.

</details>

**7. Что делает функция `chr(65)`?**
- Возвращает `A`
- Возвращает `65`
- Возвращает байт `65`
- Вызывает ошибку

<details>
<summary>Проверить ответ</summary>

**Правильный ответ:** `Возвращает A` — `chr()` преобразует кодовую позицию в символ (`chr(65)` → `'A'`).

</details>

#### Вопросы для повторения (Pytania otwarte)

*Odpowiedz na poniższe pytania.*

1. Dlaczego komputer musi kodować znaki?
2. Co to jest bit?
3. Ile bitów zawiera jeden bajt?
4. Ile różnych kombinacji można utworzyć za pomocą 8 bitów?
5. Co to jest standard ASCII?
6. Co to jest Unicode?
7. Czym różnią się Unicode i UTF-8?

### Задание 2. Расчёты (Zadanie 2. Obliczenia)

*Spróbuj rozwiązać zadania samodzielnie.*

1. Ile znaków można zakodować za pomocą 6 bitów?
2. Ile bitów potrzeba do zakodowania 1024 różnych znaków?
3. Zamień kod dziesiętny 65 na system binarny (8 bitów).
4. Zamień kod szesnastkowy 41 na system dziesiętny.
5. Ile bajtów zajmuje tekst `ABC` w kodowaniu UTF-8?
6. Ile bajtów zajmuje tekst `ął` w kodowaniu UTF-8?

**Ответы для самопроверки (Odpowiedzi do samodzielnego sprawdzenia):**

1. `64`
2. 10 битов (*10 bitów*).
3. `01000001`
4. `65`
5. 3 байта (*3 bajty*).
6. 4 байта (*4 bajty*).

### Задание 3. Программирование на Python (Zadanie 3. Programowanie w Pythonie)

#### Задача 1 (Zadanie 1)

*Napisz program, który wyświetla kod każdego znaku podanego słowa.*

Пример решения:

```python
tekst = input("Wpisz słowo: ")
for znak in tekst:
    print(znak, ord(znak))
```

Пример результата (для `"ABC"`):

```text
A 65
B 66
C 67
```

#### Задача 2 (Zadanie 2)

*Napisz program, który wyświetla wszystkie wielkie litery alfabetu angielskiego od A do Z wraz z ich kodami ASCII.*

Подсказка:

```python
for kod in range(65, 91):
    print(chr(kod), kod)
```

#### Задача 3 (Zadanie 3)

*Użytkownik podaje słowo (ASCII). Program powinien wyświetlić kod każdego znaku w systemie binarnym (8 bitów).*

Пример:

```text
Wpisz słowo: ABC

A 01000001
B 01000010
C 01000011
```

*(Примечание: функция `format(ord(znak), '08b')` дополняет код нулями до 8 бит, но для символов вне ASCII, например польских букв с кодом больше 255, двоичная запись будет длиннее 8 бит.)*

#### Задача 4 (Zadanie 4)

*Użytkownik podaje tekst. Program powinien obliczyć i wyświetlić:*
- *liczbę znaków w tekście;*
- *liczbę bajtów zajmowanych przez tekst w kodowaniu UTF-8.*

---

## 12. Шпаргалка: все основные стандарты (Ściąga: najważniejsze standardy)

| Стандарт / кодировка (Standard / kodowanie) | Особенности (Charakterystyka) |
|---|---|
| ASCII | 7 бит, 128 кодовых позиций (7 bitów, 128 punktów kodowych) |
| Extended ASCII | Обобщённое название 8-битных расширений, 256 позиций |
| Windows-1251 | Кириллица (cyrylica) |
| Windows-1250 | Центральноевропейские языки (języki środkowoeuropejskie) |
| Unicode | Универсальный стандарт кодовых позиций (uniwersalny standard punktów kodowych) |
| UTF-8 | 1–4 байта (1–4 bajty) |
| UTF-16 | 2 или 4 байта (2 lub 4 bajty) |
| UTF-32 | 4 байта (4 bajty) |

---

## 13. Самое главное, что нужно запомнить (Najważniejsze informacje do zapamiętania)

1. Компьютер хранит информацию в двоичном виде. (*Komputer przechowuje informacje w postaci binarnej.*)
2. Для представления символов используются числовые коды. (*Do reprezentowania znaków używa się kodów liczbowych.*)
3. ASCII — старый стандарт, который использует 7 бит. (*ASCII to starszy standard wykorzystujący 7 bitów.*)
4. 8 бит позволяют представить 256 различных комбинаций. (*8 bitów pozwala przedstawić 256 różnych kombinacji.*)
5. Unicode определяет кодовые позиции символов. (*Unicode określa punkty kodowe znaków.*)
6. UTF-8, UTF-16 и UTF-32 определяют способы представления кодовых позиций в байтах. (*UTF-8, UTF-16 i UTF-32 określają sposoby reprezentowania punktów kodowych za pomocą bajtów.*)
7. Один символ может занимать несколько байтов. (*Jeden znak może zajmować kilka bajtów.*)
8. В Python `ord()` возвращает кодовую позицию, `chr()` — символ, `encode()` — байты. (*W Pythonie `ord()` zwraca punkt kodowy, `chr()` — znak, a `encode()` — bajty.*)

---

## 14. Терминология на польском языке (Terminologia polska)

| Polski | Русский |
|---|---|
| Kodowanie znaków | Кодирование символов |
| Znak | Символ |
| Litera | Буква |
| Cyfra | Цифра |
| Znak specjalny | Специальный символ |
| Zestaw znaków | Набор символов |
| Kod znaku | Код символа |
| Punkt kodowy | Кодовая позиция |
| Tablica kodowa | Кодовая таблица |
| Kod binarny | Двоичный код |
| Kod dziesiętny | Десятичный код |
| Kod szesnastkowy | Шестнадцатеричный код |
| System binarny | Двоичная система |
| System dziesiętny | Десятичная система |
| System szesnastkowy | Шестнадцатеричная система |
| Bit | Бит |
| Bajt | Байт |
| Sekwencja bitów | Последовательность битов |
| Liczba bitów | Количество битов |
| Liczba bajtów | Количество байтов |
| Liczba znaków | Количество символов |
| Kodowanie tekstu | Кодирование текста |
| Kodowanie ASCII | Кодировка ASCII |
| Standard Unicode | Стандарт Unicode |
| Kodowanie UTF-8 | Кодировка UTF-8 |
| Kodowanie UTF-16 | Кодировка UTF-16 |
| Kodowanie UTF-32 | Кодировка UTF-32 |
| Wielka litera | Заглавная буква |
| Mała litera | Строчная буква |
| Spacja | Пробел |
| Znak interpunkcyjny | Знак препинания |
| Znak sterujący | Управляющий символ |
| Alfabet | Алфавит |
| Cyrylica | Кириллица |
| Niezgodność kodowania | Несовместимость кодировок |
| Reprezentacja w pamięci | Представление в памяти |
| Konwersja | Преобразование |
| Wartość liczbowa | Числовое значение |
| Funkcja wbudowana | Встроенная функция |
| Łańcuch znaków | Строка символов |
| Odczyt pliku | Чтение файла |
| Zapis pliku | Запись файла |

---

## 15. Контрольный вопрос (Pytanie kontrolne)

**Czym różni się Unicode od UTF-8?**

Чем отличается Unicode от UTF-8?

Ответ по-польски:

*Unicode to standard, który przypisuje numery znakom. UTF-8 to sposób zapisywania tych znaków za pomocą bajtów.*

Перевод:

Unicode — стандарт, который присваивает символам номера. UTF-8 — способ записи этих символов с помощью байтов.

---

**Рекомендация по подготовке (Wskazówka dotycząca nauki)**

Удели особое внимание трём вещам:
1. Вычислению $2^n$ (*obliczanie potęg liczby 2*).
2. Переводу кодов между десятичной, двоичной и шестнадцатеричной системами (*konwersja między systemem dziesiętnym, binarnym i szesnastkowym*).
3. Различию между Unicode и UTF-8 (*różnica między Unicode a UTF-8*).

Именно на этих понятиях строится большинство практических задач по кодированию символов.
