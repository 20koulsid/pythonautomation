# Selenium with Python – Topic Notes

Simple notes for every folder in the Selenium project. Topics are ordered by **how often you will use them**.

## Common imports (used in almost every script)
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait, Select
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.common.keys import Keys
```

## Priority Index

### 🔥 Tier 1 – Use in every test
| # | Folder | One-line summary |
|---|--------|------------------|
| 1 | FirstAutomationTest | Basic test: open, act, verify, close |
| 2 | WebElements | Find elements using locators |
| 3 | WebElementsDOM | Understand DOM, write XPath/CSS |
| 4 | BrowserCommands | Open, back, refresh, close, quit |
| 5 | waits | Wait for elements (implicit/explicit) |
| 6 | GetTextOfElement | Read text from the page |
| 7 | attributes | Read element properties (value, href) |
| 8 | ListOfWebElements | Work with many elements at once |
| 9 | Dropdown | Select from dropdown lists |
| 10 | pytest | Test framework to run and report |

### ⭐ Tier 2 – Used in most projects
| # | Folder | One-line summary |
|---|--------|------------------|
| 11 | ddt (Data Driven Testing) | Run one test with many data sets (JSON, YAML, Excel) |
| 12 | Handle_checkbox | Tick / untick checkboxes |
| 13 | RadioButtons | Select radio options |
| 14 | Element_enabled | Check displayed / enabled / selected |
| 15 | handle Alerts(JS popups) | Accept, dismiss, type in popups |
| 16 | Handle Frames | Switch into iframes |
| 17 | multiple_window_handeling | Switch between tabs/windows |
| 18 | mouse actions | Hover, drag-drop, right click |
| 19 | Screenshot | Capture screen on pass/fail |
| 20 | HandleAutoSuggestion | Pick from search suggestions |
| 21 | Javascript | Run JS when normal click fails |
| 22 | Calenders | Pick dates from date pickers |

### 📘 Tier 3 – Good to know / special cases
| # | Folder | One-line summary |
|---|--------|------------------|
| 23 | Hidden_elements | Handle invisible elements |
| 24 | MultipleSelectList | Select several options |
| 25 | sliders | Move slider handles |
| 26 | __init__.py | Marks folder as a Python package |

---
---

# 🔥 TIER 1 – Most Used

## 1. FirstAutomationTest
The basic pattern behind every test: **open → find → act → verify → close**.
```python
driver = webdriver.Chrome()
driver.maximize_window()
driver.get("https://example.com/login")
driver.find_element(By.ID, "user").send_keys("admin")
driver.find_element(By.ID, "pass").send_keys("1234")
driver.find_element(By.ID, "login").click()
assert "Dashboard" in driver.title
driver.quit()
```
**Setup:** `pip install selenium` (Selenium 4 downloads the driver automatically).

---

## 2. WebElements
**What:** Anything on a page (button, textbox, link). Find it with a **locator**.
| Locator | Example |
|---------|---------|
| ID (best) | `By.ID, "user"` |
| NAME | `By.NAME, "q"` |
| CLASS_NAME | `By.CLASS_NAME, "btn"` |
| TAG_NAME | `By.TAG_NAME, "a"` |
| LINK_TEXT | `By.LINK_TEXT, "Sign in"` |
| PARTIAL_LINK_TEXT | `By.PARTIAL_LINK_TEXT, "Sign"` |
| CSS_SELECTOR | `By.CSS_SELECTOR, "#user"` |
| XPATH | `By.XPATH, "//input[@id='user']"` |

Common actions:
```python
el = driver.find_element(By.ID, "user")
el.send_keys("text")   # type
el.click()             # click
el.clear()             # clear box
el.submit()            # submit form
```
**Tip:** Prefer ID > CSS > XPath.

---

## 3. WebElementsDOM
**DOM** = the page structure (HTML tree). Learn to read it using browser **Inspect (F12)**.

**XPath cheat sheet**
```python
"//input[@id='user']"                  # by attribute
"//a[text()='Login']"                  # exact text
"//a[contains(text(),'Log')]"          # partial text
"//input[contains(@class,'form')]"     # partial attribute
"//div[@id='a']/span"                  # child
"//label[text()='Name']/following-sibling::input"   # sibling
"(//button)[2]"                        # 2nd match
```
**CSS cheat sheet**
```python
"#user"                 # id
".btn"                  # class
"input[name='q']"       # attribute
"div.card > a"          # child
```
**Tip:** Relative XPath (`//`) is better than absolute (`/html/body/...`).

---

## 4. BrowserCommands
```python
driver.get(url)            # open URL
driver.title               # page title
driver.current_url         # current URL
driver.page_source         # HTML source
driver.back()              # back
driver.forward()           # forward
driver.refresh()           # reload
driver.maximize_window()
driver.set_window_size(1280, 720)
driver.close()             # close current tab
driver.quit()              # close all + end session (use at the end)
```
**Chrome options (headless etc.):**
```python
opts = webdriver.ChromeOptions()
opts.add_argument("--headless=new")
driver = webdriver.Chrome(options=opts)
```

---

## 5. waits
Pages load at different speeds. Waits stop `NoSuchElementException` and `TimeoutException`.

**Implicit wait** – applies to every find (set once):
```python
driver.implicitly_wait(10)
```
**Explicit wait** – waits for a specific condition (**best practice**):
```python
wait = WebDriverWait(driver, 10)
wait.until(EC.visibility_of_element_located((By.ID, "msg")))
wait.until(EC.element_to_be_clickable((By.ID, "btn"))).click()
```
Common conditions: `presence_of_element_located`, `visibility_of_element_located`, `element_to_be_clickable`, `title_contains`, `alert_is_present`, `frame_to_be_available_and_switch_to_it`.

**Avoid:** `time.sleep()` – always waits the full time.
**Tip:** Don't mix implicit and explicit waits.

---

## 6. GetTextOfElement
```python
driver.find_element(By.ID, "msg").text                    # visible text
driver.find_element(By.ID, "msg").get_attribute("innerText")
driver.find_element(By.ID, "box").get_attribute("value")  # text typed in an input box
```
**Use for validation:**
```python
assert driver.find_element(By.ID, "msg").text == "Login successful"
```
**Note:** `.text` returns only visible text. Hidden element text is empty; use `get_attribute("textContent")`.

---

## 7. attributes
```python
el = driver.find_element(By.ID, "link")
el.get_attribute("href")
el.get_attribute("class")
el.get_attribute("value")
el.get_dom_attribute("id")      # HTML attribute only
el.value_of_css_property("color")
el.tag_name
el.size
el.location
```
**Use:** Get links, check CSS colour, check whether a class like `active` is present.

---

## 8. ListOfWebElements
`find_elements` (plural) returns a **list** (empty list if nothing is found, no error).
```python
links = driver.find_elements(By.TAG_NAME, "a")
print(len(links))
for link in links:
    print(link.text, link.get_attribute("href"))
```
**Checking if an element exists:**
```python
if len(driver.find_elements(By.ID, "popup")) > 0:
    print("Popup present")
```
**Use:** Table rows, search results, menu items, broken-link checks.

---

## 9. Dropdown
For HTML `<select>` dropdowns:
```python
dd = Select(driver.find_element(By.ID, "country"))
dd.select_by_visible_text("India")
dd.select_by_value("IN")
dd.select_by_index(2)
dd.first_selected_option.text
[o.text for o in dd.options]       # all options
```
**Note:** If the dropdown is NOT a `<select>` tag (custom dropdown), click it, then click the option like a normal element.

---

## 10. pytest
Framework to organise, run and report tests.
```bash
pip install pytest pytest-html
```
```python
import pytest

@pytest.fixture
def driver():
    d = webdriver.Chrome()
    d.maximize_window()
    yield d              # test runs here
    d.quit()             # cleanup

def test_login(driver):
    driver.get("https://example.com")
    assert "Example" in driver.title
```
**Rules:** file names `test_*.py`, function names `test_*`.

**Run:**
```bash
pytest                          # all tests
pytest test_login.py -v         # one file, verbose
pytest -k "login"               # by name
pytest --html=report.html       # HTML report
pytest -m smoke                 # by marker
```
**Useful:** `@pytest.mark.parametrize` (data-driven), `conftest.py` (shared fixtures), `@pytest.mark.skip`.

---
---

# ⭐ TIER 2 – Used in Most Projects

## 11. ddt (Data Driven Testing)
**What:** Run the **same test many times with different data**. Each data set becomes its own test case in the report.

**Install:**
```bash
pip install ddt pyyaml openpyxl
```
(`pyyaml` is needed for YAML files, `openpyxl` for Excel.)

**Important:** `ddt` works with `unittest.TestCase` classes. For plain pytest functions use `@pytest.mark.parametrize` instead (see end of this section).

### The 4 decorators
| Decorator | Where | Purpose |
|-----------|-------|---------|
| `@ddt` | on the **class** | Turns on ddt (always required) |
| `@data(...)` | on the **test method** | Pass values directly in code |
| `@unpack` | on the **test method** | Split a tuple/list/dict into separate arguments |
| `@file_data("path")` | on the **test method** | Read data from a JSON or YAML file |

### A. Values inside the test case – `@data`
**Tuples + `@unpack`** (each tuple is split into separate arguments):
```python
import unittest
from ddt import ddt, data, unpack

@ddt
class LoginTest(unittest.TestCase):

    @data(("skvip@t.com", "Dazn@123"), ("test@t.com", "Test@456"))
    @unpack
    def test_login(self, user_email, user_password):
        print(user_email, user_password)
```
Runs **2 times**, one for each tuple.

**Dictionaries – two ways:**
```python
# 1) WITHOUT @unpack -> the whole dict arrives as ONE argument
@data({"user_email": "skvip@t.com", "user_password": "Dazn@123"})
def test_login(self, user_data):
    email = user_data["user_email"]
    pwd = user_data["user_password"]

# 2) WITH @unpack -> keys become argument names (names must match keys)
@data({"user_email": "skvip@t.com", "user_password": "Dazn@123"})
@unpack
def test_login(self, user_email, user_password):
    ...
```

### B. Data from a JSON file – `@file_data`
**`testdata/testdata_list.json`** (a list of users):
```json
[
  {"user_email": "skvip@t.com", "user_password": "Dazn@123"},
  {"user_email": "test@t.com",  "user_password": "Test@456"}
]
```
**`testdata/testdata_dict.json`** (named test cases – the key becomes part of the test name):
```json
{
  "valid_user":   {"user_email": "skvip@t.com", "user_password": "Dazn@123"},
  "invalid_user": {"user_email": "bad@t.com",   "user_password": "wrong"}
}
```
**Test:**
```python
from ddt import ddt, file_data

@ddt
class LoginTest(unittest.TestCase):

    @file_data("../testdata/testdata_list.json")
    def test_login(self, user_email, user_password):
        print(user_email, user_password)
```
- **No `@unpack` needed** – `@file_data` automatically passes each dict as keyword arguments, so the argument names **must match the JSON keys**.
- The path is relative to the **test file's folder**.

### C. Data from a YAML file – `@file_data`
**`testdata/testdata.yaml`** (list style):
```yaml
- user_email: skvip@t.com
  user_password: Dazn@123
- user_email: test@t.com
  user_password: Test@456
```
**`testdata/testyml.yaml`** (named style):
```yaml
valid_user:
  user_email: skvip@t.com
  user_password: Dazn@123
invalid_user:
  user_email: bad@t.com
  user_password: wrong
```
**Test** (same as JSON, only the file name changes):
```python
@file_data("../testdata/testyml.yaml")
def test_login(self, user_email, user_password):
    ...
```
**Tip:** YAML indentation = **spaces only** (no tabs), and a space is needed after each `:`.

### D. Data from an Excel file – `@data(*...)` + `@unpack`
ddt has **no built-in Excel support**, so write a small helper that reads the sheet and returns a **list of tuples**.

**Excel layout (sheet `user-details`, row 1 = header):**
| user_email | user_password |
|------------|---------------|
| skvip@t.com | Dazn@123 |
| test@t.com | Test@456 |

**`utils/utils.py`**
```python
import openpyxl

class Utils:
    def read_data_from_excel(self, file_path, sheet_name):
        wb = openpyxl.load_workbook(file_path)
        sheet = wb[sheet_name]
        data = []
        for row in sheet.iter_rows(min_row=2, values_only=True):   # skip header
            if any(row):                                            # skip empty rows
                data.append(row)                                    # tuple e.g. ('skvip@t.com', 'Dazn@123')
        return data
```
**Test:**
```python
from ddt import ddt, data, unpack
from utils.utils import Utils

@ddt
class LoginTest(unittest.TestCase):

    @data(*Utils().read_data_from_excel("D:\\dazn_automation\\testdata\\testdata.xlsx", "user-details"))
    @unpack
    def test_login(self, user_email, user_password):
        print(user_email, user_password)
```
- The `*` is **required** – it spreads the list so each row becomes one test. Without it the whole list is treated as a single test.
- `@unpack` is required because each row is a **tuple**.
- Use `\\` or a raw string `r"D:\dazn_automation\..."` in Windows paths.

### Quick rules (remember this)
| Data source | Item type | `@unpack`? | How you receive it in the test |
|-------------|-----------|-----------|--------------------------------|
| `@data(("a","b"), ...)` | tuple | ✅ Yes | `def test(self, email, pwd)` |
| `@data({...}, ...)` | dict | ❌ No | `def test(self, user_data)` → `user_data["user_email"]` |
| `@data({...}, ...)` | dict | ✅ Yes | `def test(self, user_email, user_password)` |
| `@file_data(json/yaml)` | dict | ❌ Not needed (auto) | `def test(self, user_email, user_password)` |
| `@data(*excel_rows)` | tuple | ✅ Yes | `def test(self, user_email, user_password)` |

**Rule of thumb:** tuple → `@unpack` | dict → `@unpack` only if you want separate named arguments | file data → names must match keys.

### Which format should I use?
| Format | Best for | Note |
|--------|----------|------|
| In code (`@data`) | 2–3 quick values | Hard-coded, not for large data |
| JSON | Small/medium data, developers | Strict syntax (quotes, commas) |
| YAML | Readable, easy to edit | Indentation-sensitive |
| Excel | Large data, non-technical teammates | Needs helper + openpyxl |

### Full working example with Selenium
```python
import unittest
from selenium import webdriver
from selenium.webdriver.common.by import By
from ddt import ddt, file_data

@ddt
class LoginTest(unittest.TestCase):

    def setUp(self):                       # runs before EVERY data set
        self.driver = webdriver.Chrome()
        self.driver.maximize_window()
        self.driver.get("https://example.com/login")

    @file_data("../testdata/testdata_list.json")
    def test_login(self, user_email, user_password):
        self.driver.find_element(By.ID, "email").send_keys(user_email)
        self.driver.find_element(By.ID, "password").send_keys(user_password)
        self.driver.find_element(By.ID, "login").click()
        self.assertIn("Dashboard", self.driver.title)

    def tearDown(self):                    # runs after EVERY data set
        self.driver.quit()

if __name__ == "__main__":
    unittest.main()
```
**Run:**
```bash
python -m unittest test_login.py -v
pytest test_login.py -v          # pytest can also run unittest classes
```

### Common errors
| Error | Cause | Fix |
|-------|-------|-----|
| `TypeError: ... missing required positional argument` | Forgot `@unpack` | Add `@unpack` |
| `TypeError: ... unexpected keyword argument` | Argument names don't match JSON/YAML keys | Rename arguments to match keys |
| Only 1 test runs for Excel data | Forgot `*` before the function call | Use `@data(*...)` |
| `FileNotFoundError` | Wrong relative path | Path is relative to the test file's folder |
| YAML load error | Tabs or wrong indentation | Use spaces only |
| Fixtures not working | pytest fixtures don't work in `TestCase` | Use `setUp`/`tearDown` |

### pytest alternative (without ddt)
```python
import pytest

@pytest.mark.parametrize("user_email, user_password", [
    ("skvip@t.com", "Dazn@123"),
    ("test@t.com", "Test@456"),
])
def test_login(driver, user_email, user_password):
    ...
```

---

## 12. Handle_checkbox
```python
cb = driver.find_element(By.ID, "terms")
if not cb.is_selected():
    cb.click()

# all checkboxes
for c in driver.find_elements(By.XPATH, "//input[@type='checkbox']"):
    if not c.is_selected():
        c.click()
```

---

## 13. RadioButtons
```python
radio = driver.find_element(By.XPATH, "//input[@value='male']")
radio.click()
print(radio.is_selected())      # True
```
Radio buttons in a group allow only **one** selection.

---

## 14. Element_enabled
Three state checks, each returns `True` / `False`:
```python
el.is_displayed()    # visible on page?
el.is_enabled()      # clickable (not disabled)?
el.is_selected()     # checked / selected?
```
```python
assert driver.find_element(By.ID, "search").is_enabled()
```

---

## 15. handle Alerts(JS popups)
Browser popups cannot be inspected; use `switch_to.alert`.
```python
WebDriverWait(driver, 10).until(EC.alert_is_present())
alert = driver.switch_to.alert
print(alert.text)
alert.accept()                  # OK
alert.dismiss()                 # Cancel
alert.send_keys("hello")        # prompt box
```
Types: **Simple** (OK), **Confirm** (OK/Cancel), **Prompt** (text box).
**Tip:** Auth popups: `https://user:pass@site.com`.

---

## 16. Handle Frames
Elements inside an `<iframe>` can't be found until you switch to it.
```python
driver.switch_to.frame("frameName")                       # by name/id
driver.switch_to.frame(0)                                  # by index
driver.switch_to.frame(driver.find_element(By.TAG_NAME, "iframe"))   # by element
# ... work inside frame ...
driver.switch_to.default_content()                         # back to main page
driver.switch_to.parent_frame()                            # one level up
```
**Common error:** `NoSuchElementException` for an element that is visible = probably inside a frame.

---

## 17. multiple_window_handeling
```python
main = driver.current_window_handle
driver.find_element(By.LINK_TEXT, "Open").click()

for handle in driver.window_handles:
    if handle != main:
        driver.switch_to.window(handle)
        print(driver.title)
        driver.close()                 # close child
driver.switch_to.window(main)          # back to main
```
Selenium 4 shortcut:
```python
driver.switch_to.new_window("tab")     # or "window"
```

---

## 18. mouse actions
Use **ActionChains**; always end with `.perform()`.
```python
actions = ActionChains(driver)
actions.move_to_element(menu).perform()                   # hover
actions.context_click(el).perform()                       # right click
actions.double_click(el).perform()                        # double click
actions.drag_and_drop(src, target).perform()              # drag & drop
actions.click_and_hold(el).move_by_offset(50, 0).release().perform()
actions.send_keys(Keys.ENTER).perform()                   # keyboard
actions.key_down(Keys.CONTROL).send_keys("a").key_up(Keys.CONTROL).perform()
```
**Use:** Hover menus, drag-drop, right-click menus.

---

## 19. Screenshot
```python
driver.save_screenshot("screenshots/home.png")
driver.find_element(By.ID, "logo").screenshot("logo.png")   # element only
```
**With timestamp:**
```python
from datetime import datetime
name = datetime.now().strftime("%d%m%Y_%H%M%S")
driver.save_screenshot(f"screenshots/{name}.png")
```
**Tip:** Take a screenshot in `except` or a pytest fixture on test failure.

---

## 20. HandleAutoSuggestion
Type a few letters and pick from the suggestions list.
```python
box = driver.find_element(By.NAME, "q")
box.send_keys("selen")
wait.until(EC.visibility_of_all_elements_located((By.XPATH, "//ul/li")))
for s in driver.find_elements(By.XPATH, "//ul/li"):
    if "selenium python" in s.text.lower():
        s.click()
        break
```
**Tip:** The suggestion list loads dynamically, so use an explicit wait.

---

## 21. Javascript
Use `execute_script` when a normal action fails (e.g. element hidden behind another).
```python
driver.execute_script("arguments[0].click();", element)                 # JS click
driver.execute_script("arguments[0].scrollIntoView(true);", element)    # scroll to element
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")  # scroll to bottom
driver.execute_script("arguments[0].value='abc';", element)              # set value
driver.execute_script("return document.title")                           # get value back
driver.execute_script("arguments[0].style.border='3px solid red'", el)   # highlight
```

---

## 22. Calenders
**Type 1 – input box accepts text:**
```python
driver.find_element(By.ID, "date").send_keys("25/12/2026")
```
**Type 2 – click-based date picker:**
```python
driver.find_element(By.ID, "datepicker").click()
# choose month/year (next arrow or dropdown), then
driver.find_element(By.XPATH, "//a[text()='25']").click()
```
**Type 3 – readonly field:** set the value using JavaScript.
```python
driver.execute_script("arguments[0].value='25/12/2026'", date_box)
```
**Tip:** Use `datetime` to calculate future dates, then format them to match the page.

---
---

# 📘 TIER 3 – Good to Know / Special Cases

## 23. Hidden_elements
Hidden elements exist in the DOM but are not visible (`display:none`), so normal clicks fail.
```python
el.is_displayed()                                     # False for hidden
el.get_attribute("textContent")                       # read hidden text
driver.execute_script("arguments[0].click();", el)    # click hidden via JS
```
Other cases: hover menus (use ActionChains), elements shown after a click (use waits).

---

## 24. MultipleSelectList
A `<select multiple>` box lets you choose several options.
```python
ms = Select(driver.find_element(By.ID, "cars"))
print(ms.is_multiple)              # True
ms.select_by_visible_text("Audi")
ms.select_by_index(2)
ms.deselect_by_visible_text("Audi")
ms.deselect_all()
[o.text for o in ms.all_selected_options]
```

---

## 25. sliders
Move a slider with a drag offset (or keyboard keys).
```python
slider = driver.find_element(By.ID, "slider")
ActionChains(driver).click_and_hold(slider).move_by_offset(50, 0).release().perform()
# or with keys
slider.send_keys(Keys.ARROW_RIGHT * 5)
```
**Tip:** Try several offsets; check the value with `get_attribute("value")`.

---

## 26. __init__.py
An empty file that tells Python the folder is a **package**, so you can import from it.
```python
from pages.login_page import LoginPage
```
Keep it, even if empty.

---

## Suggested Learning Path
`FirstAutomationTest → WebElements → WebElementsDOM → BrowserCommands → waits → GetText/attributes → ListOfWebElements → Dropdown/Checkbox/Radio → Alerts/Frames/Windows → Mouse actions → Javascript → pytest → ddt (JSON/YAML/Excel data) → Screenshot`

## Common Errors Quick Guide
| Error | Usual cause | Fix |
|-------|-------------|-----|
| `NoSuchElementException` | Wrong locator, page not loaded, or inside frame | Check locator, use wait, switch frame |
| `TimeoutException` | Condition not met in time | Increase wait / fix locator |
| `StaleElementReferenceException` | Page refreshed after finding element | Find the element again |
| `ElementClickInterceptedException` | Another element covers it | Scroll, wait, or JS click |
| `ElementNotInteractableException` | Hidden or disabled | Wait for visible, or JS |
| `NoAlertPresentException` | Alert not yet shown | Use `alert_is_present` wait |