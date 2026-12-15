<div align="center">

# ⚡ FuzzBlitz

**Fast multithreaded web fuzzer for discovering hidden paths, endpoints and vulnerabilities.**

![Python](https://img.shields.io/badge/Python-3.x-2979ff?style=for-the-badge&logo=python&logoColor=white)
![Category](https://img.shields.io/badge/Fuzzing-00c853?style=for-the-badge)
![Stars](https://img.shields.io/github/stars/XuanCarlas/FuzzBlitz?style=for-the-badge&color=2979ff)

[English](#en) · [Русский](#ru)

</div>

> ⚠️ **For authorized testing only.** Use it only on systems you own or have written permission to test. / **Только для легального использования** — на своих системах или с письменного разрешения владельца.

<a id="en"></a>

## 🇬🇧 English

FuzzBlitz brute-forces paths and endpoints on a web application from a wordlist, using many threads, any HTTP method, custom headers and request bodies — and saves the hits to JSON.

### ✅ Features

| Feature | Details |
|---|---|
| **Multithreaded** | `-t` threads (default 10) |
| **HTTP methods** | GET, POST, PUT, DELETE (`-X`) |
| **Custom requests** | headers (`-H`) and body data (`-d`) |
| **Extensions** | append `.php`, `.html`… to every word (`-e`) |
| **Output** | JSON report with URL, status and length (`-o`) |

### ⚡ Quick start

```bash
pip install requests
python FuzzBlitz.py -u http://example.com/ -w wordlist.txt -t 20 -e .php .html -o results.json
```

### 📋 Example output

```text
[*] Starting FuzzBlitz on http://example.com/ with 10 threads...
[+] Found: http://example.com/admin (Status: 200)
[+] Found: http://example.com/login (Status: 200)
[+] Results saved to results.json
```

⭐ **If FuzzBlitz is useful, please star the repo — it helps others find it.**

---

<a id="ru"></a>

## 🇷🇺 Русский

FuzzBlitz — быстрый многопоточный фаззер веб-приложений на Python. Ищет скрытые пути, endpoints и уязвимости на веб-серверах. Подходит для пентестеров, разработчиков и security-исследователей.

### Возможности

- **Многопоточность** — одновременное выполнение множества запросов.
- **HTTP-методы** — GET, POST, PUT, DELETE.
- **Гибкие запросы** — свои заголовки и данные.
- **Расширения** — добавление `.php`, `.html` и др. к словам из словаря.
- **Сохранение результатов** в JSON.

### Установка

```bash
# нужен Python 3.x
pip install requests
```

### Параметры

| Параметр | Описание |
|---|---|
| `-u`, `--url` | Базовый URL (обязательный) |
| `-w`, `--wordlist` | Путь к словарю (обязательный) |
| `-t`, `--threads` | Количество потоков (по умолчанию 10) |
| `-e`, `--extensions` | Расширения, например `.php .html` |
| `-X`, `--method` | HTTP-метод: GET, POST, PUT, DELETE (по умолчанию GET) |
| `-H`, `--headers` | Пользовательские заголовки |
| `-d`, `--data` | Данные для POST/PUT |
| `-o`, `--output` | Файл для сохранения результатов (JSON) |

### Примеры

```bash
# базовый фаззинг
python FuzzBlitz.py -u http://example.com/ -w wordlist.txt

# с расширениями и 20 потоками
python FuzzBlitz.py -u http://example.com/ -w wordlist.txt -e .php .html -t 20

# POST-запросы с данными
python FuzzBlitz.py -u http://example.com/ -w wordlist.txt -X POST -d "param1=value1&param2=value2"

# свои заголовки
python FuzzBlitz.py -u http://example.com/ -w wordlist.txt -H "Authorization: Bearer token" "Content-Type: application/json"

# сохранить результат
python FuzzBlitz.py -u http://example.com/ -w wordlist.txt -o results.json
```

### Пример словаря (`wordlist.txt`)

```text
admin
login
test
backup
api
user
```

### Пример вывода

```text
[*] Starting FuzzBlitz on http://example.com/ with 10 threads...
[+] Found: http://example.com/admin (Status: 200)
[+] Found: http://example.com/login (Status: 200)
[-] Not found: http://example.com/test (Status: 404)

[+] FuzzBlitz completed!
[*] Total time: 12.34 seconds
[+] Results saved to results.json
```

### Формат `results.json`

```json
[
  { "url": "http://example.com/admin", "status": 200, "length": 1234 },
  { "url": "http://example.com/login", "status": 200, "length": 5678 }
]
```

**Используйте только в законных целях.**
