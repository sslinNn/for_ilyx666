# Руководство по сборке проекта
## 📦 Установка зависимостей
Для установки всех зависимостей из локального архива используйте команду:

VSCODE: https://code.visualstudio.com/

PYCHARM: https://www.softportal.com/software-50298-pycharm.html

### Создайте виртуальное окружение с помощью модуля venv. Замените <имя_окружения> на желаемое имя папки для вашего окружения (часто используется venv, .venv, env):
Для Windows: 
```bash
python -m venv <имя_окружения>
```
Для macOS и Linux: 
```bash
python3 -m venv <имя_окружения>
```
### Активируйте виртуальное окружение. Это нужно для того, чтобы начать работать в созданной изолированной среде:
Для Windows (cmd.exe): 
```bash
<имя_окружения>\Scripts\activate.bat
```
Для Windows (PowerShell): 
```bash
<имя_окружения>\Scripts\Activate.ps1
```
Для macOS и Linux: 
```bash
source <имя_окружения>/bin/activate
```

### Установи все говно из python_packages
```bash
pip install --no-index --find-links=python_packages/ -r requirements.txt
```
**--no-index** → отключает обращение к PyPI

**--find-links** → путь к локальной папке с пакетами

**-r requirements.txt** → установка зависимостей из файла

## Как собирать .exe (PyInstaller)
Пример команды: 
```bash
pyinstaller --onefile --noconsole main.py
```
**--onefile** → один exe-файл

**--noconsole** → без консольного окна (если GUI)

**main.py** → твой входной скрипт




# 🐼🔢 Pandas, NumPy и RegEx — Шпаргалка

---

## 📊 Pandas

### Создание DataFrame
```python
import pandas as pd

# Из словаря
df = pd.DataFrame({
    "name": ["Иван", "Ольга", "Петр"],
    "age": [25, 30, 35]
})

# Из CSV
df = pd.read_csv("data.csv")

# Из Excel
df = pd.read_excel("data.xlsx", sheet_name="Лист1")
```

### Базовые операции
```python
df.head()       # первые 5 строк
df.tail(10)     # последние 10 строк
df.shape        # (строки, столбцы)
df.info()       # инфо о таблице
df.describe()   # статистика
```

### Фильтрация и выбор
```python
df["name"]                # столбец
df[["name", "age"]]       # несколько столбцов
df.loc[0]                 # строка по индексу
df.loc[df["age"] > 30]    # фильтр
df.query("age > 30")      # SQL-подобный синтаксис
```


### Группировка и агрегация
```python
df.groupby("name")["age"].mean()
df.groupby("name").agg({"age": ["mean", "max"]})
```


### Изменение данных
```python
df["salary"] = df["age"] * 1000   # новый столбец
df.rename(columns={"name": "fio"}, inplace=True)
df.drop(columns=["salary"], inplace=True)
df.fillna(0, inplace=True)        # замена NaN
```

### Сохранение
```python
df.to_csv("out.csv", index=False)
df.to_excel("out.xlsx", index=False)
```


## ✨ RegEx (модуль re)
### Поиск и замена
```python
import re

text = "Телефон: 123-456-7890"

# Поиск
re.findall(r"\d+", text)         # ['123', '456', '7890']
re.search(r"\d{3}", text).group() # '123'

# Замена
re.sub(r"\d", "*", text)         # "Телефон: ***-***-****"
```

## 📌 Основные и расширенные шаблоны RegEx

| Шаблон    | Значение                                    |
|-----------|---------------------------------------------|
| `\d`      | цифра (0–9)                                 |
| `\D`      | не цифра                                    |
| `\w`      | буква / цифра / `_`                         |
| `\W`      | всё, кроме буквы/цифры/`_`                  |
| `\s`      | пробельный символ (пробел, таб, \n)         |
| `\S`      | не пробельный символ                        |
| `.`       | любой символ (кроме `\n`)                   |
| `+`       | 1 или более повторений                      |
| `*`       | 0 или более повторений                      |
| `?`       | 0 или 1 повторение                          |
| `{n}`     | ровно `n` повторов                          |
| `{m,n}`   | от `m` до `n` повторов                      |
| `^`       | начало строки                               |
| `$`       | конец строки                                |
| `|`       | логическое «ИЛИ»                            |
| `()`      | группировка и сохранение совпадений         |
| `(?:...)` | группировка без сохранения                  |
| `[]`      | набор символов, например `[a-z0-9]`         |
| `[^...]`  | отрицание, например `[^0-9]` — не цифра     |
| `(?=...)` | позитивная опережающая проверка (lookahead) |
| `(?!...)` | негативная опережающая проверка             |



### Примеры
```python
re.findall(r"\w+@\w+\.\w+", "mail: test@gmail.com")  
# ['test@gmail.com']

re.findall(r"\d{4}-\d{2}-\d{2}", "Сегодня: 2025-09-22")  
# ['2025-09-22']
```