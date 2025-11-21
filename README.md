# Функциональное программирование - Лабораторная работа №1

## Тема: Динамическое программирование

### Выполнила: Горовенко Анастасия Валерьевна
### Группа: ИС-1, 1 подгруппа, 4 курс

---

## Оглавление
1. [Теоретическая часть](#теоретическая-часть)
2. [Решения задач](#решения-задач)
3. [Скриншоты результатов](#скриншоты-результатов)
4. [Анализ сложности](#анализ-сложности)
5. [Методология решения](#методология-решения)

---

## Теоретическая часть

### 1. Что такое динамическое программирование

**Динамическое программирование (ДП)** — это метод решения сложных задач путем разбиения их на более простые подзадачи. Основные принципы ДП:

- **Оптимальная подструктура** — оптимальное решение задачи может быть построено из оптимальных решений ее подзадач
- **Перекрывающиеся подзадачи** — задача может быть разбита на подзадачи, которые решаются многократно
- **Мемоизация** — сохранение результатов решения подзадач для повторного использования

**Подходы в динамическом программировании:**
- **Нисходящее (Top-Down)** — рекурсия с запоминанием результатов
- **Восходящее (Bottom-Up)** — итеративное решение от простых подзадач к сложным

### 2. Что такое Big O()

**Big O()** — это математическая нотация для описания асимптотического поведения функций. В программировании используется для анализа временной и пространственной сложности алгоритмов:

- **O(1)** — постоянная сложность
- **O(log n)** — логарифмическая сложность  
- **O(n)** — линейная сложность
- **O(n²)** — квадратичная сложность
- **O(2ⁿ)** — экспоненциальная сложность

### 3. Что такое мемоизация в рекурсии

**Мемоизация** — это техника оптимизации, при которой результаты выполнения функций сохраняются и при повторных вызовах с теми же аргументами возвращаются из кэша.

**Преимущества мемоизации:**
- Устраняет избыточные вычисления
- Преобразует экспоненциальную сложность в полиномиальную
- Особенно эффективна для задач с перекрывающимися подзадачами

---

## Решения задач

### 1. 70. Climbing Stairs
**Подход:** Восходящее динамическое программирование  
**Идея:** Задача сводится к последовательности Фибоначчи

```python
class Solution:
    def climbStairs(self, n):
        if n <= 2:
            return n
        prev1, prev2 = 1, 2
        for i in range(3, n + 1):
            current = prev1 + prev2
            prev1, prev2 = prev2, current
        return prev2
```

### 2. 45. Jump Game II
**Подход:** Жадный алгоритм
**Идея:** Отслеживание максимальной достижимой позиции на каждом шаге

```python
class Solution:
    def jump(self, nums):
        jumps = 0
        current_end = 0
        farthest = 0
        for i in range(len(nums) - 1):
            farthest = max(farthest, i + nums[i])
            if i == current_end:
                jumps += 1
                current_end = farthest
        return jumps
```

### 3. 119. Pascal's Triangle II
**Подход:** Восходящее динамическое программирование
**Идея:** Построение строки треугольника Паскаля с оптимизацией памяти

```python
class Solution:
    def getRow(self, rowIndex):
        row = [1] * (rowIndex + 1)
        for i in range(1, rowIndex):
            for j in range(i, 0, -1):
                row[j] += row[j - 1]
        return row
```

### 4. 121. Best Time to Buy and Sell Stock
**Подход:** Однопроходный алгоритм
**Идея:** Отслеживание минимальной цены и максимальной прибыли

```python
class Solution:
    def maxProfit(self, prices):
        min_price = float('inf')
        max_profit = 0
        for price in prices:
            if price < min_price:
                min_price = price
            elif price - min_price > max_profit:
                max_profit = price - min_price
        return max_profit
```

### 5. 122. Best Time to Buy and Sell Stock II
**Подход:** Жадный алгоритм
**Идея:** Накопление всех положительных разниц между последовательными днями

```python
class Solution:
    def maxProfit(self, prices):
        profit = 0
        for i in range(1, len(prices)):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit
```
### 4. Скриншоты результатов
Задача 70: Climbing Stairs
(https://github.com/NostyaStar/functional-programming-lab1/blob/master/SCREEN/Climbing%20Stairs.png)

Задача 45: Jump Game II
(https://github.com/NostyaStar/functional-programming-lab1/blob/master/SCREEN/Jump%20Game%20II.png)

Задача 119: Pascal's Triangle II
(https://github.com/NostyaStar/functional-programming-lab1/blob/master/SCREEN/Pascal's%20Triangle%20II.png)

Задача 121: Best Time to Buy and Sell Stock
(https://github.com/NostyaStar/functional-programming-lab1/blob/master/SCREEN/Best%20Time%20to%20Buy%20and%20Sell%20Stock.png)

Задача 122: Best Time to Buy and Sell Stock II
(https://github.com/NostyaStar/functional-programming-lab1/blob/master/SCREEN/Best%20Time%20to%20Buy%20and%20Sell%20Stock%20II.png)

### 5. Методология решения
**Процесс решения задач:**
1) Анализ задачи
Определение оптимальной подструктуры
Выявление перекрывающихся подзадач
Формулировка рекуррентного соотношения
2) Выбор стратегии
**Восходящий подход:** Climbing Stairs, Pascal's Triangle
**Жадный алгоритм:** Jump Game II, Best Time to Buy and Sell Stock II
**Однопроходная оптимизация:** Best Time to Buy and Sell Stock
3) Определение базовых случаев
Простейшие случаи, которые решаются напрямую
Граничные условия
4) Оптимизация
Минимизация использования памяти
Устранение избыточных вычислений

**Ключевые выводы:**
Динамическое программирование эффективно для задач с оптимальной подструктурой
Жадные алгоритмы часто дают оптимальные решения для задач оптимизации
Правильный выбор структуры данных критически важен для производительности
