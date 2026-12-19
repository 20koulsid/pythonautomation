# Python for Selenium Automation – Topic Notes

Simple notes for every folder in this repo. Topics are ordered by **how often you will use them** in Selenium automation.

## Priority Index

### 🔥 Tier 1 – Use in every script
| # | Folder | One-line summary |
|---|--------|------------------|
| 1 | variable_python | Store data in named boxes |
| 2 | Strings | Work with text (locators, messages) |
| 3 | Formating | f-strings for dynamic locators and logs |
| 4 | Lists | Hold many elements/values |
| 5 | Arguments | Pass data into reusable functions |
| 6 | exception handeling | Handle errors without crashing |
| 7 | modules | Import Selenium and your own files |
| 8 | classes_objects | Blueprint for Page Object Model |
| 9 | Objects | Create and use page objects, inheritance |

### ⭐ Tier 2 – Use in most frameworks
| # | Folder | One-line summary |
|---|--------|------------------|
| 10 | Openpyxl | Read/write Excel from code |
| 11 | read_xlsx | Loop through Excel rows for data-driven tests |
| 12 | TestDataGenerationByFaker | Realistic fake data automatically |
| 13 | TestDataGeneration | Random/unique data by hand |
| 14 | Date_Time | Dates, timestamps, waits |
| 15 | fileIO(INPUT_OUTPUT) | Read/write files, logs, CSV, JSON |

### 📘 Tier 3 – Good to know / reference
| # | Folder | One-line summary |
|---|--------|------------------|
| 16 | Built_in_functions | Ready-made Python tools |
| 17 | string_slicing | Cut parts of text |
| 18 | variable_scope | Where a variable can be used |
| 19 | Operators | Calculations and comparisons |
| 20 | precedence | Which operator runs first |
| 21 | xls_demo | Excel demo examples |
| 22 | exercise | Practice problems |

---
---

# 🔥 TIER 1 – Most Used

## 1. variable_python
**What:** A variable is a name that holds a value.
```python
url = "https://example.com"
timeout = 10
is_logged_in = False
```
Common types: `str`, `int`, `float`, `bool`, `list`, `dict`.

**Selenium use:** Store URL, username, password, locators and wait times instead of hard-coding them.
```python
username_locator = "//input[@id='user']"
```

---

## 2. Strings
**What:** Text inside quotes. Strings cannot be changed in place (immutable).
```python
s = "  Selenium Python  "
s.strip()      # remove spaces
s.lower()      # lowercase
s.upper()      # uppercase
s.replace("Python", "Java")
s.split(" ")   # split to list
s.startswith("Sel")
len(s)
```
**Selenium use:** Clean `element.text`, build dynamic XPath, validate messages.

---

## 3. Formating
Three ways to format strings:
```python
name, age = "Ravi", 25
"Name: %s Age: %d" % (name, age)         # old style
"Name: {} Age: {}".format(name, age)     # format()
f"Name: {name} Age: {age}"               # f-string (best, use this)
```
**Selenium use:** Dynamic locators, log messages, screenshot names.
```python
xpath = f"//a[text()='{link_name}']"
driver.save_screenshot(f"screenshots/{test_name}.png")
```

---

## 4. Lists
**What:** An ordered, changeable collection.
```python
browsers = ["chrome", "firefox", "edge"]
browsers.append("safari")
browsers.remove("edge")
browsers[0]           # 'chrome'
for b in browsers:
    print(b)
```
Other collections: **tuple** `()` (fixed), **set** `{}` (unique), **dict** `{k: v}` (key-value).

**Selenium use:** `find_elements()` returns a list.
```python
links = driver.find_elements(By.TAG_NAME, "a")
for link in links:
    print(link.text)
```

---

## 5. Arguments
**What:** Values passed to a function.
```python
def login(user, pwd="admin123"):   # default argument
    print(user, pwd)

login("ravi")                      # positional
login(pwd="x", user="ravi")        # keyword
def add(*args): ...                # many positional values
def info(**kwargs): ...            # many key=value values
```
**Selenium use:** Reusable helper methods.
```python
def click_element(driver, locator, timeout=10):
    ...
```

---

## 6. exception handeling
**What:** Catch errors so the script doesn't stop suddenly.
```python
try:
    driver.find_element(By.ID, "login").click()
except NoSuchElementException:
    print("Element not found")
except Exception as e:
    print("Other error:", e)
else:
    print("Clicked successfully")
finally:
    driver.quit()          # always runs
```
Use `raise` to throw your own error.

**Common Selenium exceptions:** `NoSuchElementException`, `TimeoutException`, `StaleElementReferenceException`, `ElementNotInteractableException`.

---

## 7. modules
**What:** A `.py` file or library whose code you reuse.
```python
import time
from selenium import webdriver
from selenium.webdriver.common.by import By
import my_utils            # your own file
```
Install external modules: `pip install selenium openpyxl faker`

**Selenium use:** Split the framework into files (pages, utils, config) and import them.

---

## 8. classes_objects
**Class** = blueprint. **Object** = real thing created from it.
```python
class LoginPage:
    def __init__(self, driver):      # constructor
        self.driver = driver

    def login(self, user, pwd):
        self.driver.find_element(By.ID, "user").send_keys(user)
        self.driver.find_element(By.ID, "pass").send_keys(pwd)
```
- `self` = the current object
- `__init__` runs automatically when the object is created

**Selenium use:** **Page Object Model (POM)** – one class per web page.

---

## 9. Objects
```python
page = LoginPage(driver)     # create object
page.login("admin", "1234")  # call its method
```
- **Attributes** – data stored in the object (`self.driver`)
- **Methods** – actions it can do (`login()`)
- **Inheritance** – child reuses parent (`class HomePage(BasePage)`)

**Selenium use:** A `BasePage` with common methods (click, type, wait) inherited by every page class.

---
---

# ⭐ TIER 2 – Used in Most Frameworks

## 10. Openpyxl
**What:** Library to read/write Excel (`.xlsx`) files.
```python
import openpyxl
wb = openpyxl.load_workbook("data.xlsx")
sheet = wb["Sheet1"]
value = sheet.cell(row=2, column=1).value
sheet.cell(row=2, column=3).value = "PASS"
wb.save("data.xlsx")
```
**Selenium use:** Data-driven testing – keep usernames/passwords in Excel and write PASS/FAIL back.

---

## 11. read_xlsx
```python
wb = openpyxl.load_workbook("data.xlsx")
sheet = wb.active
for row in range(2, sheet.max_row + 1):          # row 1 = header
    user = sheet.cell(row, 1).value
    pwd  = sheet.cell(row, 2).value
    print(user, pwd)
```
Useful: `sheet.max_row`, `sheet.max_column`, `sheet.iter_rows(values_only=True)`.
Alternative: `pandas.read_excel()`.

**Selenium use:** Run the same test with different data from each row.

---

## 12. TestDataGenerationByFaker
**Faker** creates realistic fake data. Install: `pip install faker`
```python
from faker import Faker
fake = Faker()
fake.name()          # 'John Smith'
fake.email()
fake.phone_number()
fake.address()
fake.date_of_birth()
fake.password()
```
Use `Faker("en_IN")` for Indian-style names/addresses.

**Selenium use:** Fill sign-up and checkout forms with fresh data every run.
```python
driver.find_element(By.ID, "email").send_keys(fake.email())
```

---

## 13. TestDataGeneration
```python
import random, string
num = random.randint(1000, 9999)
email = f"user{num}@test.com"
name = "".join(random.choices(string.ascii_letters, k=6))
```
**Selenium use:** Unique emails/usernames so registration tests don't fail on duplicates.

---

## 14. Date_Time
```python
from datetime import datetime, timedelta
now = datetime.now()
now.strftime("%d-%m-%Y %H:%M:%S")     # format date
tomorrow = now + timedelta(days=1)
import time
time.sleep(2)                          # pause 2 seconds
```
Formats: `%d` day, `%m` month, `%Y` year, `%H` hour, `%M` minute, `%S` second.

**Selenium use:** Unique screenshot/report names, future dates in forms, `time.sleep()` (prefer explicit waits).

---

## 15. fileIO(INPUT_OUTPUT)
```python
with open("data.txt", "r") as f:       # read
    content = f.read()
with open("log.txt", "w") as f:        # write (overwrites)
    f.write("Test started")
with open("log.txt", "a") as f:        # append
    f.write("\nTest passed")
```
Modes: `r` read, `w` write, `a` append. `with` closes the file automatically.
Also: CSV (`import csv`) and JSON (`import json`).

**Selenium use:** Read test data, write logs, store results.

---
---

# 📘 TIER 3 – Good to Know / Reference

## 16. Built_in_functions
| Function | Purpose |
|----------|---------|
| `print()` | show output |
| `len()` | length |
| `type()` | data type |
| `range()` | number sequence |
| `int() str() float()` | type conversion |
| `sum() min() max()` | maths on lists |
| `sorted()` | sort |
| `enumerate()` | index + value |
| `zip()` | combine lists |
| `input()` | read user input |

**Selenium use:** `len(driver.find_elements(...))` to count elements, `int()` to convert price text.

---

## 17. string_slicing
**Syntax:** `text[start:end:step]` (end NOT included, index starts at 0)
```python
t = "AUTOMATION"
t[0:4]    # 'AUTO'
t[-3:]    # 'ION'
t[::-1]   # 'NOITAMOTUA' (reverse)
```
**Selenium use:** Extract order ID, price, or date from page text.
```python
price = "Rs. 1500"[4:]   # '1500'
```

---

## 18. variable_scope
- **Local** – created inside a function, usable only there.
- **Global** – created outside, usable everywhere (use `global` to change it inside a function).
```python
count = 0              # global
def add():
    total = 5          # local
```
**Selenium use:** Keep `driver` accessible across test methods; keep temporary values local.

---

## 19. Operators
| Type | Symbols | Example |
|------|---------|---------|
| Arithmetic | `+ - * / // % **` | `10 % 3` → 1 |
| Comparison | `== != > < >= <=` | `a == b` |
| Logical | `and or not` | `x > 1 and y < 5` |
| Assignment | `= += -=` | `i += 1` |
| Membership | `in`, `not in` | `"Login" in title` |
| Identity | `is`, `is not` | `a is None` |

**Selenium use:** Compare actual vs expected, e.g. `assert driver.title == "Home"`.

---

## 20. precedence
Order of evaluation (high → low): `()` → `**` → `* / // %` → `+ -` → comparison → `not` → `and` → `or`.
```python
print(2 + 3 * 4)    # 14, not 20
print((2 + 3) * 4)  # 20
```
**Tip:** Use brackets `()` when unsure.

---

## 21. xls_demo
Demo/practice files for Excel handling – open, read, write and save workbooks.
Note: `openpyxl` supports `.xlsx`; for old `.xls` use `xlrd` or convert to `.xlsx`.

---

## 22. exercise
Practice programs. Try these:
1. Reverse a string.
2. Count links on a page and print their text.
3. Read usernames from Excel and print them.
4. Generate 5 fake users with Faker.
5. Wrap a `find_element` call in try/except.

---

## Learning Path
`variables → strings → lists → functions/arguments → modules → exception handling → classes/objects (POM) → file I/O → Excel → Faker`

## Quick Selenium Starter
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from faker import Faker

fake = Faker()
driver = webdriver.Chrome()
try:
    driver.get("https://example.com/register")
    driver.find_element(By.ID, "name").send_keys(fake.name())
    driver.find_element(By.ID, "email").send_keys(fake.email())
    driver.find_element(By.ID, "submit").click()
    print("Test Passed")
except Exception as e:
    print("Test Failed:", e)
finally:
    driver.quit()
```

## Setup
```bash
pip install selenium openpyxl faker pandas
```