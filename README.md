# temperature-converter

Проста консольна програма для перетворення температури між шкалами **Цельсія**, **Фаренгейта** та **Кельвіна**.

## Функціональність

- Перетворення з °C у °F та навпаки
- Перетворення з °C у K та навпаки
- Просте текстове меню для вибору операції
- Вихід з програми командою `exit`

## Інструкції з встановлення

1. Клонуйте репозиторій:

   ```bash
   git clone https://github.com/ваш-логін/temperature-converter.git
   ```
2. Перейдіть у папку проєкту:

   ```bash
   cd temperature-converter
   ```
3. Запустіть програму:

   ```bash
   python main.py
   ```
## Приклад використання

```python
# Перетворення 25 °C у °F
celsius = 25
fahrenheit = celsius * 9 / 5 + 32
print(fahrenheit)  # 77.0
```

> Формула: `F = C * 9 / 5 + 32`

## Таблиця функцій

| Функція | Опис | Приклад виклику |
|:--------|:-----|:---------------:|
| `celsius_to_fahrenheit` | Перетворює °C у °F | `celsius_to_fahrenheit(25)` |
| `fahrenheit_to_celsius` | Перетворює °F у °C | `fahrenheit_to_celsius(77)` |
| `celsius_to_kelvin` | Перетворює °C у K | `celsius_to_kelvin(0)` |
| `kelvin_to_celsius` | Перетворює K у °C | `kelvin_to_celsius(273.15)` |
| `main` | Запускає меню програми | `main()` |

## Документація

Детальний опис усіх функцій дивіться у файлі [DOCUMENTATION.md](DOCUMENTATION.md).

## Автор

**Ваше Ім'я**, [GitHub](https://github.com/ваш-логін)