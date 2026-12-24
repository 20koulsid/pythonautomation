> [!IMPORTANT]
> **Important notes: Pytest fixture scopes.** Part 1 explains how each scope shares the driver. Part 2 applies class and function scope to the DAZN journeys.

<div align="center">

# 🔭 Pytest Fixture Scopes

### How the Selenium `driver` reaches your tests

![Pytest](https://img.shields.io/badge/Pytest-Fixtures-0A9EDC?logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)

</div>

---

## 🗺️ At a glance

| Scope | Fixture runs once per | Share the driver with | Read it in the test as |
|-------|----------------------|-----------------------|------------------------|
| 🟢 `function` | test method | `request.instance.driver` | `self.driver` |
| 🔵 `class` | test class | `request.cls.driver` | `self.driver` |
| 🟣 `module` | test file | `request.module.driver` | `driver` |
| 🟠 `session` | whole test run | `yield driver` | `setup` |

---

## 🟢 1. Function scope
*A new browser for every test.*

**`conftest.py`**
```python
request.instance.driver = driver
```

**`test_welcome.py`**
```python
@pytest.fixture(autouse=True)
def page_setup(self, setup):          # asking for setup makes it run first
    self.welcome_page = WelcomePage(self.driver)
```

---

## 🔵 2. Class scope
*One browser shared by all tests in a class.*

**`conftest.py`**
```python
request.cls.driver = driver
```

**`test_welcome.py`**
```python
def setup_method(self):
    self.welcome_page = WelcomePage(self.driver)
```

---

## 🟣 3. Module scope
*One browser shared by all tests in a file.*

**`conftest.py`**
```python
request.module.driver = driver
```

**`test_welcome.py`**
```python
def test_login(self):
    self.welcome_page = WelcomePage(driver)   # module-level name set by the fixture
```

> [!TIP]
> 💡 Access the shared driver through the module (`request.module.driver`) or a module-level reference.

---

## 🟠 4. Session scope
*One browser for the whole test run.*

**`conftest.py`**
```python
yield driver
```

**`test_welcome.py`** (plain pytest class, not `softest.TestCase`)
```python
def test_login(self, setup):
    self.welcome_page = WelcomePage(setup)
```

---

## 🔑 The key distinction

| Expression | Gives you |
|------------|-----------|
| `request.instance` | The current test method’s class instance |
| `request.cls` | The current test class |
| `request.module` | The current test file |
| `setup` as a test argument | The driver yielded by the fixture |

> [!IMPORTANT]
> ⚠️ **Important:** module and session scopes are not automatically available as `self.driver`. Pass the driver to your Page Objects through fixture injection or another shared reference.

> [!NOTE]
> 📌 Set the matching `scope="..."` on the fixture, and apply it with `@pytest.mark.usefixtures("setup")` where the test doesn’t request it by name.


---

<div align="center">

# 🧪 Pytest Fixture Scope

### DAZN End-to-End Test Journeys

![Pytest](https://img.shields.io/badge/Pytest-Fixtures-0A9EDC?logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)
![Scope](https://img.shields.io/badge/Recommended-Function%20Scope-success)

</div>

---

## 📑 Contents

1. [Current test scenario](#1-current-dazn-test-scenario)
2. [Using class scope](#2-what-happens-when-using-class-scope)
3. [Continuing with class scope](#3-continuing-with-class-scope)
4. [Using function scope](#4-what-happens-when-using-function-scope)
5. [Comparison](#5-comparison-class-scope-vs-function-scope)
6. [Conclusion](#6-final-conclusion)

---

## 1. Current DAZN Test Scenario

The DAZN Welcome Page contains two subscription touchpoints, **Annual Tier** and **Monthly Tier**. Each has a separate end-to-end test journey.

### 📅 Annual Tier Journey

```mermaid
flowchart LR
    A[Welcome Page] --> B[Annual Tier] --> C[Email Page] --> D[Sign Up] --> E[Homepage] --> F([My Account])
```

### 🗓️ Monthly Tier Journey

```mermaid
flowchart LR
    A[Welcome Page] --> B[Monthly Tier] --> C[Email Page] --> D[Sign Up] --> E[Homepage] --> F([My Account])
```

---

## 2. What Happens When Using Class Scope?

```python
@pytest.fixture(scope="class")
def setup(request):
    ...
    request.cls.driver = driver
    yield driver
```

- Browser initializes once for the entire test class.
- Annual and Monthly test cases share the same browser session.
- Annual journey executes first and completes at My Account.
- Monthly journey executes after the Annual journey.
- The browser may still be on the My Account page when the Monthly journey starts.
- The Monthly test may fail because it expects to start from the Welcome Page.

> [!CAUTION]
> ⚠️ **Reason:** Class scope does not automatically reset browser navigation or application state between test methods.

---

## 3. Continuing With Class Scope

If class scope is required, explicitly navigate back to the Welcome Page before starting the next journey.

```python
def test_monthly_tier_flow(self):
    self.driver.get(configfiles.BASE_URL)

    self.welcome_page.cookie_accept()
    self.welcome_page.scroll_to_tiers_container()
    self.welcome_page.validate_monthly_tier_details()
```

> [!IMPORTANT]
> ❗ **Important:** Navigating to the Welcome Page does not automatically clear cookies, authentication or server-side user state. Reset these separately if the next journey requires a fresh user.

---

## 4. What Happens When Using Function Scope?

```python
@pytest.fixture(scope="function")
def setup(request):
    ...
    request.instance.driver = driver
    yield driver
```

- A new browser is initialized for every test method.
- Annual journey gets its own browser session.
- Annual journey completes and the browser closes.
- Monthly journey gets another fresh browser session.
- Both journeys start independently from the Welcome Page.
- There is no dependency on the previous journey's browser navigation state.

> [!TIP]
> 💡 The browser closes after each test only if the fixture calls `driver.quit()` after `yield`.

---

## 5. Comparison: Class Scope vs Function Scope

| Behaviour | 🔵 Class Scope | 🟢 Function Scope |
|---|---|---|
| Browser initialization | Once per test class | Once per test method |
| Browser reuse | Shared between test methods | New browser per test |
| Annual and Monthly journeys | Same browser | Separate browsers |
| Navigation state | Can carry over | Fresh browser |
| Browser closure | After class execution | After each test |
| Independent execution | Requires state reset | Supported at browser-session level |

---

## 6. Final Conclusion

> [!TIP]
> ✅ For the DAZN Annual and Monthly end-to-end journeys, **Function Scope is preferable**.

Both journeys have different execution paths and endpoints. Function scope provides a fresh browser session for each test, allowing the Annual and Monthly journeys to execute independently.

### 🔑 Key takeaway

- **Class Scope:** One browser per test class.
- **Function Scope:** One browser per test method.

> [!WARNING]
> Fixture scope controls browser lifetime. It does not automatically reset application or server-side user state.

<div align="center">

# 🧪 Pytest Fixture Scope

### DAZN End-to-End Test Journeys

![Pytest](https://img.shields.io/badge/Pytest-Fixtures-0A9EDC?logo=pytest&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)
![Scope](https://img.shields.io/badge/Recommended-Function%20Scope-success)

</div>

---

## 📑 Contents

1. [Current test scenario](#1-current-dazn-test-scenario)
2. [Using class scope](#2-what-happens-when-using-class-scope)
3. [Continuing with class scope](#3-continuing-with-class-scope)
4. [Using function scope](#4-what-happens-when-using-function-scope)
5. [Comparison](#5-comparison-class-scope-vs-function-scope)
6. [Conclusion](#6-final-conclusion)

---

## 1. Current DAZN Test Scenario

The DAZN Welcome Page contains two subscription touchpoints, **Annual Tier** and **Monthly Tier**. Each has a separate end-to-end test journey.

### 📅 Annual Tier Journey

```mermaid
flowchart LR
    A[Welcome Page] --> B[Annual Tier] --> C[Email Page] --> D[Sign Up] --> E[Homepage] --> F([My Account])
```

### 🗓️ Monthly Tier Journey

```mermaid
flowchart LR
    A[Welcome Page] --> B[Monthly Tier] --> C[Email Page] --> D[Sign Up] --> E[Homepage] --> F([My Account])
```

---

## 2. What Happens When Using Class Scope?

```python
@pytest.fixture(scope="class")
def setup(request):
    ...
    request.cls.driver = driver
    yield driver
```

- Browser initializes once for the entire test class.
- Annual and Monthly test cases share the same browser session.
- Annual journey executes first and completes at My Account.
- Monthly journey executes after the Annual journey.
- The browser may still be on the My Account page when the Monthly journey starts.
- The Monthly test may fail because it expects to start from the Welcome Page.

> [!CAUTION]
> ⚠️ **Reason:** Class scope does not automatically reset browser navigation or application state between test methods.

---

## 3. Continuing With Class Scope

If class scope is required, explicitly navigate back to the Welcome Page before starting the next journey.

```python
def test_monthly_tier_flow(self):
    self.driver.get(configfiles.BASE_URL)

    self.welcome_page.cookie_accept()
    self.welcome_page.scroll_to_tiers_container()
    self.welcome_page.validate_monthly_tier_details()
```

> [!IMPORTANT]
> ❗ **Important:** Navigating to the Welcome Page does not automatically clear cookies, authentication or server-side user state. Reset these separately if the next journey requires a fresh user.

---

## 4. What Happens When Using Function Scope?

```python
@pytest.fixture(scope="function")
def setup(request):
    ...
    request.instance.driver = driver
    yield driver
```

- A new browser is initialized for every test method.
- Annual journey gets its own browser session.
- Annual journey completes and the browser closes.
- Monthly journey gets another fresh browser session.
- Both journeys start independently from the Welcome Page.
- There is no dependency on the previous journey's browser navigation state.

> [!TIP]
> 💡 The browser closes after each test only if the fixture calls `driver.quit()` after `yield`.

---

## 5. Comparison: Class Scope vs Function Scope

| Behaviour | 🔵 Class Scope | 🟢 Function Scope |
|---|---|---|
| Browser initialization | Once per test class | Once per test method |
| Browser reuse | Shared between test methods | New browser per test |
| Annual and Monthly journeys | Same browser | Separate browsers |
| Navigation state | Can carry over | Fresh browser |
| Browser closure | After class execution | After each test |
| Independent execution | Requires state reset | Supported at browser-session level |

---

## 6. Final Conclusion

> [!TIP]
> ✅ For the DAZN Annual and Monthly end-to-end journeys, **Function Scope is preferable**.

Both journeys have different execution paths and endpoints. Function scope provides a fresh browser session for each test, allowing the Annual and Monthly journeys to execute independently.

### 🔑 Key takeaway

- **Class Scope:** One browser per test class.
- **Function Scope:** One browser per test method.

> [!WARNING]
> Fixture scope controls browser lifetime. It does not automatically reset application or server-side user state.
<div align="center">
<h1 id="pytest-fixture-scope">🧪 Pytest Fixture Scope</h1>
<h3 id="dazn-end-to-end-test-journeys">DAZN End-to-End Test Journeys</h3>
<p><img alt="Pytest" src="https://img.shields.io/badge/Pytest-Fixtures-0A9EDC?logo=pytest&amp;logoColor=white" />
<img alt="Selenium" src="https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&amp;logoColor=white" />
<img alt="Scope" src="https://img.shields.io/badge/Recommended-Function%20Scope-success" /></p>
</div>
<hr />
<h2 id="contents">📑 Contents</h2>
<ol>
<li><a href="#1-current-dazn-test-scenario">Current test scenario</a></li>
<li><a href="#2-what-happens-when-using-class-scope">Using class scope</a></li>
<li><a href="#3-continuing-with-class-scope">Continuing with class scope</a></li>
<li><a href="#4-what-happens-when-using-function-scope">Using function scope</a></li>
<li><a href="#5-comparison-class-scope-vs-function-scope">Comparison</a></li>
<li><a href="#6-final-conclusion">Conclusion</a></li>
</ol>
<hr />
<h2 id="1-current-dazn-test-scenario">1. Current DAZN Test Scenario</h2>
<p>The DAZN Welcome Page contains two subscription touchpoints, <strong>Annual Tier</strong> and <strong>Monthly Tier</strong>. Each has a separate end-to-end test journey.</p>
<h3 id="annual-tier-journey">📅 Annual Tier Journey</h3>
<pre class="mermaid">
flowchart LR
    A[Welcome Page] --> B[Annual Tier] --> C[Email Page] --> D[Sign Up] --> E[Homepage] --> F([My Account])
</pre>

<h3 id="monthly-tier-journey">🗓️ Monthly Tier Journey</h3>
<pre class="mermaid">
flowchart LR
    A[Welcome Page] --> B[Monthly Tier] --> C[Email Page] --> D[Sign Up] --> E[Homepage] --> F([My Account])
</pre>

<hr />
<h2 id="2-what-happens-when-using-class-scope">2. What Happens When Using Class Scope?</h2>
<pre><code class="language-python">@pytest.fixture(scope=&quot;class&quot;)
def setup(request):
    ...
    request.cls.driver = driver
    yield driver
</code></pre>
<ul>
<li>Browser initializes once for the entire test class.</li>
<li>Annual and Monthly test cases share the same browser session.</li>
<li>Annual journey executes first and completes at My Account.</li>
<li>Monthly journey executes after the Annual journey.</li>
<li>The browser may still be on the My Account page when the Monthly journey starts.</li>
<li>The Monthly test may fail because it expects to start from the Welcome Page.</li>
</ul>
<div class="box caution">
<p>⚠️ <strong>Reason:</strong> Class scope does not automatically reset browser navigation or application state between test methods.</p>
</div>
<hr />
<h2 id="3-continuing-with-class-scope">3. Continuing With Class Scope</h2>
<p>If class scope is required, explicitly navigate back to the Welcome Page before starting the next journey.</p>
<pre><code class="language-python">def test_monthly_tier_flow(self):
    self.driver.get(configfiles.BASE_URL)

    self.welcome_page.cookie_accept()
    self.welcome_page.scroll_to_tiers_container()
    self.welcome_page.validate_monthly_tier_details()
</code></pre>
<div class="box important">
<p>❗ <strong>Important:</strong> Navigating to the Welcome Page does not automatically clear cookies, authentication or server-side user state. Reset these separately if the next journey requires a fresh user.</p>
</div>
<hr />
<h2 id="4-what-happens-when-using-function-scope">4. What Happens When Using Function Scope?</h2>
<pre><code class="language-python">@pytest.fixture(scope=&quot;function&quot;)
def setup(request):
    ...
    request.instance.driver = driver
    yield driver
</code></pre>
<ul>
<li>A new browser is initialized for every test method.</li>
<li>Annual journey gets its own browser session.</li>
<li>Annual journey completes and the browser closes.</li>
<li>Monthly journey gets another fresh browser session.</li>
<li>Both journeys start independently from the Welcome Page.</li>
<li>There is no dependency on the previous journey's browser navigation state.</li>
</ul>
<div class="box tip">
<p>💡 The browser closes after each test only if the fixture calls <code>driver.quit()</code> after <code>yield</code>.</p>
</div>
<hr />
<h2 id="5-comparison-class-scope-vs-function-scope">5. Comparison: Class Scope vs Function Scope</h2>
<table>
<thead>
<tr>
<th>Behaviour</th>
<th>🔵 Class Scope</th>
<th>🟢 Function Scope</th>
</tr>
</thead>
<tbody>
<tr>
<td>Browser initialization</td>
<td>Once per test class</td>
<td>Once per test method</td>
</tr>
<tr>
<td>Browser reuse</td>
<td>Shared between test methods</td>
<td>New browser per test</td>
</tr>
<tr>
<td>Annual and Monthly journeys</td>
<td>Same browser</td>
<td>Separate browsers</td>
</tr>
<tr>
<td>Navigation state</td>
<td>Can carry over</td>
<td>Fresh browser</td>
</tr>
<tr>
<td>Browser closure</td>
<td>After class execution</td>
<td>After each test</td>
</tr>
<tr>
<td>Independent execution</td>
<td>Requires state reset</td>
<td>Supported at browser-session level</td>
</tr>
</tbody>
</table>
<hr />
<h2 id="6-final-conclusion">6. Final Conclusion</h2>
<div class="box tip">
<p>✅ For the DAZN Annual and Monthly end-to-end journeys, <strong>Function Scope is preferable</strong>.</p>
</div>
<p>Both journeys have different execution paths and endpoints. Function scope provides a fresh browser session for each test, allowing the Annual and Monthly journeys to execute independently.</p>
<h3 id="key-takeaway">🔑 Key takeaway</h3>
<ul>
<li><strong>Class Scope:</strong> One browser per test class.</li>
<li><strong>Function Scope:</strong> One browser per test method.</li>
</ul>
<div class="box warning">
<p>Fixture scope controls browser lifetime. It does not automatically reset application or server-side user state.</p>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mermaid/10.9.1/mermaid.min.js"></script><script>mermaid.initialize({startOnLoad:true,theme:"dark"})</script></body></html>
<div align="center">

# 🧪 Selenium POM Framework

### Learning Notes · Python + Pytest

*Page Object Model &nbsp;•&nbsp; Page-to-Page Navigation &nbsp;•&nbsp; Data-Driven Testing &nbsp;•&nbsp; Soft Assertions &nbsp;•&nbsp; Custom HTML Reports*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Framework-0A9EDC?logo=pytest&logoColor=white)
![Design](https://img.shields.io/badge/Design-Page%20Object%20Model-orange)
![Data](https://img.shields.io/badge/Test%20Data-JSON%20%7C%20YAML%20%7C%20Excel-blueviolet)
![Type](https://img.shields.io/badge/Type-Learning%20Notes-success)

</div>

---

> 📘 **About these notes**
> A beginner-friendly walkthrough of a complete Selenium automation framework written in Python. Every file is explained in simple words with code, diagrams and the reason behind each design choice, so you can **understand it, revise it and reuse it**.

### 🎯 What you will learn

| | Topic | Jump to |
|---|-------|---------|
| ♻️ | Reusable code you can copy to any project | [Reusable code map](#reusable-code-map-copy-to-any-project) |
| 🧱 | Page Object Model (one class per page) | [POM concept](#4-page-object-model-pom-concept) |
| 🔀 | Page-to-page navigation with returned page objects | [Navigation](#8-page-to-page-navigation-main-concept) |
| ⏱️ | Waits, scrolling and frames in a base class | [BaseDriver](#5-basepy--basedriver) |
| 🧾 | Logging, soft assertions and data readers | [Utilities](#9-utilitiespy--utils) |
| 🗂️ | Data-driven tests with JSON, YAML and Excel | [Test data](#10-testdata-folder) · [The test](#12-testcasestest-file-the-test) |
| 📈 | Fixtures, hooks, screenshots and custom HTML report | [conftest.py](#11-testcasesconftestpy) |
| 🐞 | Mistakes to avoid and improvements | [Things to check](#16-things-to-check--improvements) |

### 🛠️ Tech stack at a glance

| Area | Tool |
|------|------|
| Language | Python 3 |
| Browser automation | Selenium 4 |
| Test runner | Pytest (fixtures, hooks, CLI options) |
| Design pattern | Page Object Model |
| Data-driven testing | `ddt` with JSON / YAML / Excel |
| Assertions | `softest` (soft assertions) |
| Reports | Custom HTML dashboard + `pytest-html` |
| Logging | Python `logging` |

### 🧭 Journey covered in the practice project

```
Welcome  ──►  Email  ──►  Password  ──►  Home  ──►  My Account
```

### 🔖 How to read these notes
♻️ = reusable code &nbsp;|&nbsp; 🔧 = project-specific &nbsp;|&nbsp; ⚠️ = mistake to watch for &nbsp;|&nbsp; 💡 = tip

---

## 📑 Table of Contents
♻️ **Start here:** [Reusable code map](#reusable-code-map-copy-to-any-project)

1. [Project overview & folder structure](#1-project-overview--folder-structure)
2. [Libraries and setup](#2-libraries-and-setup)
3. [Big picture: how everything connects](#3-big-picture-how-everything-connects)
4. [Page Object Model (POM) concept](#4-page-object-model-pom-concept)
5. [base.py – BaseDriver](#5-basepy--basedriver)
6. [configfiles.py – locators and constants](#6-configfilespy--locators-and-constants)
7. [pages/ – one class per page](#7-pages--one-class-per-page)
8. [Page-to-page navigation (main concept)](#8-page-to-page-navigation-main-concept)
9. [utilities.py – Utils](#9-utilitiespy--utils)
10. [testdata/ folder](#10-testdata-folder)
11. [testcases/conftest.py](#11-testcasesconftestpy)
12. [testcases/test file (the test)](#12-testcasestest-file-the-test)
13. [reports/ folder](#13-reports-folder)
14. [Full execution flow (step by step)](#14-full-execution-flow-step-by-step)
15. [Python concepts used (quick reference)](#15-python-concepts-used-quick-reference)
16. [Things to check / improvements](#16-things-to-check--improvements)
17. [Commands cheat sheet](#17-commands-cheat-sheet)
18. [Checklist: adding a new page](#18-checklist-adding-a-new-page)

---

## Reusable Code Map (copy to any project)

> **Legend used everywhere in these notes**
> - ♻️ **Reusable – copy as-is** to any Selenium project
> - ♻️🔧 **Reusable pattern** – copy, then change a few values (URL, folder, title, locators)
> - 🔧 **Project-specific** – rewrite for every application

### A. Reusability map

| Code | File | Level | What to change in a new project |
|------|------|-------|---------------------------------|
| Wait methods (clickable / visible / present / all-visible / all-present) | `base.py` | ♻️ as-is | Nothing |
| `scroll_to_the_element`, frame switching | `base.py` | ♻️ as-is | Fix the `wait_until_element_is_present` call (section 16) |
| Page class structure (inherit `BaseDriver`, `log`, `__init__`, `super()`) | `pages/*.py` | ♻️ as-is | Only the class name |
| Navigation pattern (method **returns next page object**) | `pages/*.py` | ♻️ as-is | Which page is returned |
| Optional element pattern (`cookie_accept`: try/except `TimeoutException`) | `welcomepage.py` | ♻️🔧 | Locator |
| Select-from-list-by-text loop (`for…else`) | `homepage.py`, `myaccountpage.py` | ♻️ | Move into `BaseDriver` (see B1) |
| Locators and expected texts | `configfiles.py` | 🔧 | All values (copy from SelectorsHub) |
| Locator **naming pattern** (`*_PATH`, grouped by page) | `configfiles.py` | ♻️ | Names |
| `custom_logger()` | `utilities.py` | ♻️ as-is | Log file path (+ handler guard, see B2) |
| `read_data_from_excel / json / yaml` | `utilities.py` | ♻️ as-is | Nothing |
| Soft-assert verification (`soft_assert` → log → `assert_all`) | `utilities.py` | ♻️🔧 | Use the generic `verify_equal` (see B3) |
| `verify_email_page`, `verify_password_page` | `utilities.py` | 🔧 | Page specific |
| `logging.basicConfig(...)` | `conftest.py` | ♻️🔧 | Log file name |
| `pytest_addoption` (`--browser`, `--url`) | `conftest.py` | ♻️🔧 | Default URL |
| `pytest_sessionstart` / `pytest_sessionfinish` | `conftest.py` | ♻️ | Use one report folder constant |
| `setup` fixture (browser factory, `yield`, `quit`) | `conftest.py` | ♻️ as-is | Remove `time.sleep(4)` |
| `pytest_runtest_makereport` (status, error, screenshot on failure) | `conftest.py` | ♻️ as-is | Folder names |
| `generate_custom_report` (HTML dashboard) | `conftest.py` | ♻️🔧 | Title, footer, environment text |
| `pytest_html_report_title` | `conftest.py` | 🔧 | Title text |
| Test class skeleton (`usefixtures` + `@ddt` + autouse page setup) | test file | ♻️ as-is | Class and page names |
| Test steps | test file | 🔧 | Everything |
| Test data files | `testdata/` | ♻️🔧 | Format reusable, content new |

**Summary:** about **80 % of the framework is reusable**. For a new application you mostly write new `configfiles.py` values, new page classes and new test steps.

### B. Copy-paste ready reusable code

#### B1. ♻️ Extra helpers for `BaseDriver` (removes repeated code from pages)
Add these to `base.py`. Pages then become one-liners.
```python
from selenium.common.exceptions import TimeoutException
from selenium.webdriver.support.wait import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC


class BaseDriver:
    # ... your existing wait / scroll / frame methods ...

    def click(self, locator_type, locator):
        self.wait_until_element_is_clickable(locator_type, locator).click()

    def type_text(self, locator_type, locator, text, clear_first=True):
        element = self.wait_until_element_is_clickable(locator_type, locator)
        if clear_first:
            element.clear()
        element.send_keys(text)

    def get_text(self, locator_type, locator):
        return self.wait_until_element_is_visible(locator_type, locator).text

    def is_displayed(self, locator_type, locator, timeout=5):
        try:
            WebDriverWait(self.driver, timeout).until(
                EC.visibility_of_element_located((locator_type, locator)))
            return True
        except TimeoutException:
            return False

    def click_if_present(self, locator_type, locator, timeout=5):
        """Optional element (cookie banner, popup). Short wait instead of 30 s."""
        try:
            WebDriverWait(self.driver, timeout).until(
                EC.element_to_be_clickable((locator_type, locator))).click()
            return True
        except TimeoutException:
            return False

    def select_from_list_by_text(self, locator_type, locator, text):
        """Replaces the for/else menu loop used in HomePage and MyAccountPage."""
        items = self.wait_until_all_elements_are_present(locator_type, locator)
        for item in items:
            if item.text.strip().lower() == text.strip().lower():
                item.click()
                return True
        return False
```
**Usage in pages:**
```python
def email(self, user_email):
    self.type_text("xpath", configfiles.EMAIL_PLACEHOLDER_PATH, user_email)
    return self

def cookie_accept(self):
    self.click_if_present("xpath", configfiles.COOKIE_ACCEPT)

def choose_menu(self, option):
    if not self.select_from_list_by_text("xpath", configfiles.PROFILE_LISTS_SELECTION_PATH, option):
        raise ValueError(f"Menu option not found: {option}")
```

#### B2. ♻️ Reusable logger (no duplicate lines)
```python
import inspect, logging, os

def custom_logger(log_level=logging.DEBUG, log_file="./testdata/automation.log"):
    logger = logging.getLogger(inspect.stack()[1][3])        # caller name
    logger.setLevel(log_level)
    if not logger.handlers:                                   # add handler only once
        os.makedirs(os.path.dirname(log_file), exist_ok=True)
        fh = logging.FileHandler(log_file)
        fh.setLevel(log_level)
        fh.setFormatter(logging.Formatter(
            "%(asctime)s - %(levelname)s - %(name)s - %(message)s",
            datefmt="%d-%m-%y %H:%M:%S"))
        logger.addHandler(fh)
    return logger
```

#### B3. ♻️ One generic soft-assert method (replaces page-specific `verify_*` methods)
Add to `Utils`:
```python
def verify_equal(self, actual, expected, label):
    log = self.custom_logger(logging.DEBUG)
    self.soft_assert(self.assertEqual, actual, expected, f"{label} verification failed")
    if actual == expected:
        log.info(f"{label} verified successfully")
    else:
        log.error(f"{label} verification failed. Expected: {expected}, Actual: {actual}")
```
**Usage in the test:**
```python
self.soft.verify_equal(self.actual_title_email, configfiles.EMAIL_PAGE_TITLE, "Email page title")
self.soft.verify_equal(self.actual_description, configfiles.EMAIL_PAGE_DESCRIPTION, "Email page description")
self.soft.assert_all()          # report every failed check together
```
This also removes the `self.log` problem in `verify_password_page` (section 16, item 8).

#### B4. ♻️ Page class template
```python
import logging
import configfiles
from base import BaseDriver
from utilities import Utils


class XyzPage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.INFO)

    def __init__(self, driver):
        super().__init__(driver)

    # GETTER: returns data
    def get_title(self):
        return self.get_text("xpath", configfiles.XYZ_TITLE_PATH)

    # ACTION on the same page: return self so calls can be chained
    def enter_value(self, value):
        self.type_text("xpath", configfiles.XYZ_INPUT_PATH, value)
        return self

    # ACTION that moves to a NEW page: return the next page object
    def submit(self):
        self.click("xpath", configfiles.XYZ_SUBMIT_PATH)
        from pages.nextpage import NextPage       # top-level import is fine unless circular
        return NextPage(self.driver)
```

#### B5. ♻️ Minimal reusable `conftest.py`
```python
import os
import re
import pytest
from selenium import webdriver


def pytest_addoption(parser):
    parser.addoption("--browser", action="store", default="chrome")
    parser.addoption("--url", action="store", default="https://example.com")


@pytest.fixture(scope="class")
def setup(request):
    browser = request.config.getoption("--browser").lower()
    url = request.config.getoption("--url")
    if not url.startswith(("http://", "https://")):
        url = "https://" + url

    browsers = {"chrome": webdriver.Chrome, "firefox": webdriver.Firefox, "edge": webdriver.Edge}
    if browser not in browsers:
        raise ValueError(f"Browser '{browser}' not supported")

    driver = browsers[browser]()
    try:
        driver.maximize_window()
        driver.get(url)
        request.cls.driver = driver          # tests use self.driver
        yield driver
    finally:
        driver.quit()                        # always closes the browser


@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    report = outcome.get_result()
    if report.when == "call" and report.failed:
        driver = getattr(getattr(item, "instance", None), "driver", None)
        if driver:
            os.makedirs("./reports/screenshots", exist_ok=True)
            name = re.sub(r"[^\w\-.]", "_", item.nodeid)      # safe file name
            driver.save_screenshot(f"./reports/screenshots/{name}.png")
```
`re.sub(r"[^\w\-.]", "_", ...)` replaces every unsafe character (`/ \ :: [ ] { } " '` and spaces) in one step.

#### B6. ♻️ Test class skeleton
```python
import os
import pytest
import softest
from ddt import ddt, data, unpack
from utilities import Utils
from pages.firstpage import FirstPage

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))     # project root
DATA_FILE = os.path.join(BASE_DIR, "testdata", "testdata_list.json")


@pytest.mark.usefixtures("setup")
@ddt
class TestSomething(softest.TestCase):

    @pytest.fixture(autouse=True)
    def class_setup(self):
        self.first_page = FirstPage(self.driver)
        self.soft = Utils()

    @data(*Utils().read_data_from_json(DATA_FILE))
    @unpack
    def test_01_flow(self, user_email, user_password):
        second_page = self.first_page.go_next()
        # ... steps ...
        self.soft.assert_all()
```

### C. Starting a new project with this framework
1. Copy: `base.py`, `utilities.py`, `testcases/conftest.py`, and the folder structure (`pages/`, `testdata/`, `reports/`).
2. Create a new `configfiles.py` and paste locators from **SelectorsHub**.
3. Create page classes from the **B4 template** (one per page) and connect them with **returned page objects**.
4. Create the test class from the **B6 skeleton** and write the steps.
5. Change only: default `--url`, report folder, report title, log file names, test data files.
6. Run from the project root: `python -m pytest testcases/ -v`.

---

## 1. Project overview & folder structure

**Practice project goal:** Automate a login journey and verify each page along the way:

`Welcome → Email → Password → Home → My Account`

```
dazn_automation/
│
├── base.py                 # BaseDriver: common waits, scroll, frame methods
├── configfiles.py          # locators + expected texts (constants)
├── utilities.py            # Utils: logger, soft assertions, excel/json/yaml readers
│
├── pages/                  # Page Object Model (one class per page)
│   ├── __init__.py
│   ├── welcomepage.py
│   ├── emailpage.py
│   ├── passwordpage.py
│   ├── homepage.py
│   └── myaccountpage.py
│
├── testcases/
│   ├── conftest.py         # fixtures, hooks, CLI options, custom report
│   └── test_main.py        # the actual test (file name must start with test_)
│
├── testdata/
│   ├── testdata_list.json  # test users (JSON)
│   ├── testdata.yaml       # test users (YAML)
│   ├── testdata.xlsx       # test users (Excel, sheet "user-details")
│   ├── automation.log      # written by Utils.custom_logger()
│   └── logfile.txt         # written by logging.basicConfig() in conftest
│
└── reports/
    └── DAZN/
        ├── report.html     # custom HTML report
        └── testcases/      # failure screenshots (.png)
```

| Folder / file | Responsibility |
|---------------|----------------|
| `base.py` | Reusable Selenium helper methods (waits, scrolling, frames) |
| `configfiles.py` | All locators and expected texts in one place |
| `pages/` | Page classes: **what you can do on each page** |
| `utilities.py` | Logging, soft assertion checks, reading test data |
| `testcases/` | **Test logic** + pytest setup (browser, hooks, reports) |
| `testdata/` | Input data and log files |
| `reports/` | Output: HTML report + screenshots |

> **Rule:** Pages hold *actions*. Tests hold *steps and verification*. Config holds *locators*. Utilities hold *helpers*.

---

## 2. Libraries and setup
```bash
pip install selenium pytest pytest-html softest ddt pyyaml openpyxl
```
| Library | Used for |
|---------|----------|
| `selenium` | Browser automation |
| `pytest` | Test runner, fixtures, hooks |
| `pytest-html` | Built-in HTML report (`--html`) and extras (images/links) |
| `softest` | **Soft assertions** (continue after a failed check) |
| `ddt` | **Data-driven** tests (one test, many data sets) |
| `pyyaml` | Read YAML test data |
| `openpyxl` | Read Excel test data |
| `logging`, `inspect`, `json`, `os`, `time`, `html` | Python standard library |

---

## 3. Big picture: how everything connects

```
                        pytest command
                              │
                              ▼
                  conftest.py  (CLI options, hooks, browser fixture)
                              │  creates driver, shares it as self.driver
                              ▼
                       test_main.py  (test steps + checks)
                              │
        ┌─────────────────────┼──────────────────────────┐
        ▼                     ▼                          ▼
  pages/ (POM)         utilities.py (Utils)        testdata/ (json/yaml/xlsx)
        │                 logger, soft assert,           │
        │                 data readers  ◄────────────────┘
        ▼
   base.py (BaseDriver) → waits/scroll/frames
        │
        ▼
   configfiles.py → locators and expected texts
```

**Inheritance chain:** `WelcomePage / EmailPage / ...  →  BaseDriver`

**Page navigation chain:**
```
WelcomePage ──sign_in()──► EmailPage ──submit_button()──► PasswordPage
                                                              │
                                                  submit_password()
                                                              ▼
                      MyAccountPage ◄──my_account_button()── HomePage
```

---

## 4. Page Object Model (POM) concept

**What is POM?** A design pattern where **each web page = one Python class**. The class contains:
- **Elements** (locators) – stored in config
- **Actions** (methods) – click, type, read text

**Why use it?**
| Without POM | With POM |
|-------------|----------|
| Locators scattered inside tests | Locators in one place (`configfiles.py`) |
| Same code copied in many tests | Reuse page methods everywhere |
| UI change = edit many tests | UI change = edit **one** page class |
| Test is hard to read | Test reads like a story |

**Test without POM (bad):**
```python
driver.find_element(By.XPATH, "<locator from SelectorsHub>").click()
driver.find_element(By.XPATH, "<locator from SelectorsHub>").send_keys("user@example.com")
driver.find_element(By.XPATH, "<locator from SelectorsHub>").click()
```
**Test with POM (good):**
```python
email_page = welcome_page.sign_in()
email_page.email("user@example.com")
password_page = email_page.submit_button()
```

**POM rules followed in this project**
1. One class per page, file name = page name (`emailpage.py` → `EmailPage`).
2. Every page class **inherits `BaseDriver`** to reuse waits.
3. Locators are **not** written in the page class; they come from `configfiles`.
4. Page methods **do actions or return data**; they do **not** decide pass/fail (assertions live in tests/utilities).
5. A method that moves to another page **returns the next page object**.

---

## 5. base.py – BaseDriver

> ♻️ **REUSABLE – copy as-is to any Selenium project.** Every page class inherits these methods. (Fix the `scroll_to_the_element` call first – see section 16. Extra helpers: Reusable Code Map, B1.)


The parent class for all pages. Holds the `driver` and a reusable wait.

```python
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.wait import WebDriverWait


class BaseDriver:
    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 30)

    def wait_until_element_is_clickable(self, locator_type, locator):
        element = self.wait.until(EC.element_to_be_clickable((locator_type, locator)))
        return element

    def wait_until_element_is_visible(self, locator_type, locator):
        element = self.wait.until(EC.visibility_of_element_located((locator_type, locator)))
        return element

    def wait_until_element_is_present(self, locator_type, locator):
        element = self.wait.until(EC.presence_of_element_located((locator_type, locator)))
        return element

    def wait_until_all_elements_are_visible(self, locator_type, locator):
        element = self.wait.until(EC.visibility_of_all_elements_located((locator_type, locator)))
        return element

    def wait_until_all_elements_are_present(self, locator_type, locator):
        element = self.wait.until(EC.presence_of_all_elements_located((locator_type, locator)))
        return element

    def scroll_to_the_element(self, locator_type, locator):
        element = self.wait.until_element_is_present(locator_type, locator)   # see note in section 16
        self.driver.execute_script(
            "arguments[0].scrollIntoView({behavior:'smooth',block: 'center'});", element)

    def switch_to_frame(self, locator_type, locator):
        iframe = self.wait.until(EC.frame_to_be_available_and_switch_to_it((locator_type, locator)))
        return iframe

    def switch_to_default_content(self):
        self.driver.switch_to.default_content()

    def switch_to_parent_frame(self):
        self.driver.switch_to.parent_frame()
```

### Concepts in this file
| Concept | Explanation |
|---------|-------------|
| **Class & constructor `__init__`** | Runs when the object is created; stores `driver` and `wait` on `self` so every method can use them |
| **Explicit wait (`WebDriverWait`)** | Waits **up to 30 seconds** for a condition, then continues immediately once true |
| **Expected Conditions (`EC`)** | Ready-made conditions to wait for |
| **Reusable helper methods** | One method per wait type, returns the element, so pages stay short |
| **Tuple locator `(locator_type, locator)`** | EC methods need the locator as a tuple, e.g. `("xpath", "<locator from SelectorsHub>")` |
| **String locator type** | `"xpath"` works because `By.XPATH == "xpath"` in Selenium 4. `By.XPATH` is the cleaner form |
| **JavaScript scroll** | `execute_script("arguments[0].scrollIntoView(...)", element)` scrolls the element to centre of the screen |
| **Frames** | `frame_to_be_available_and_switch_to_it` waits for the iframe and switches in; `default_content()` goes back to main page; `parent_frame()` goes one level up |

### Which wait method to use?
| Method | Condition | Use when |
|--------|-----------|----------|
| `wait_until_element_is_clickable` | visible **and** enabled | Click buttons, type in inputs |
| `wait_until_element_is_visible` | visible on screen | Read text, verify |
| `wait_until_element_is_present` | exists in DOM (may be hidden) | Hidden elements, scrolling, JS actions |
| `wait_until_all_elements_are_visible` | list, all visible | Lists/menus you need to see |
| `wait_until_all_elements_are_present` | list, all in DOM | Collect many elements (menus, tables) |

**Return types:** single-element methods return **one** WebElement; "all elements" methods return a **list**.

---

## 6. configfiles.py – locators and constants

> ♻️🔧 **Reusable pattern, project-specific values.** Keep the structure and naming (`*_PATH`, grouped by page); replace the locator and text values for every new application.


All locators and expected texts live here (**one place to maintain**). Locator values are shown as placeholders in these notes: copy the exact locator (relative XPath, CSS, ID, etc.) from **SelectorsHub** in the browser and paste it in place of the placeholder.

```python
# WELCOME PAGE
COOKIE_ACCEPT = "<locator from SelectorsHub: cookie accept button>"
SIGN_IN_BUTTON_PATH = "<locator from SelectorsHub: Log in button>"

# EMAIL PAGE
EMAIL_PLACEHOLDER_PATH = "<locator from SelectorsHub: email input>"
SUBMIT_EMAIL_BUTTON_PATH = "<locator from SelectorsHub: submit button>"
EMAIL_PAGE_TITLE_PATH = "<locator from SelectorsHub: email page heading>"
EMAIL_PAGE_TITLE = "<expected email page title text>"      # expected text
EMAIL_PAGE_DESCRIPTION_PATH = "<locator from SelectorsHub: description text>"
EMAIL_PAGE_DESCRIPTION = "<expected email page description text>"  # expected text

# NEW USER REGISTER PAGE (defined, not used yet)
FIRST_NAME_INPUT_PATH = "<locator from SelectorsHub: first name input>"
LAST_NAME_INPUT_PATH = "<locator from SelectorsHub: last name input>"
PASSWORD_INPUT_PATH = "<locator from SelectorsHub: password input>"
SUBMIT_DETAILS_BUTTON_PATH = "<locator from SelectorsHub: submit details button>"

# PASSWORD PAGE
PASSWORD_PAGE_TITLE_PATH = "<locator from SelectorsHub: password page heading>"
PASSWORD_PAGE_TITLE = "<expected heading text>\n{user_email}"   # expected text with a placeholder
PASSWORD_PLACEHOLDER_PATH = "<locator from SelectorsHub: password input>"
SUBMIT_PASSWORD_BUTTON_PATH = "<locator from SelectorsHub: submit button>"

# HOMEPAGE
MY_ACCOUNT_BUTTON_PATH = "<locator from SelectorsHub: profile icon>"
PROFILE_LISTS_SELECTION_PATH = "<locator from SelectorsHub: profile menu items (list)>"

# MY ACCOUNT
PROFILE_BUTTON_PATH = "<locator from SelectorsHub: profile button>"
MY_ACCOUNT_POP_MENU_PATH = "<locator from SelectorsHub: account popup menu items (list)>"
```

### Concepts
| Concept | Explanation |
|---------|-------------|
| **Constants** | ALL_CAPS variable names = values that never change |
| **Separation of concerns** | Locators/text are not mixed with logic; if the UI changes, edit only this file |
| **Naming convention** | `*_PATH` = locator, no suffix (e.g. `EMAIL_PAGE_TITLE`) = expected text. Grouped by page with `# comments` |
| **Placeholders in strings** | `"<expected heading text>\n{user_email}"` is filled later with `.format(user_email=...)` |
| **`\n`** | New line inside a string (page text has the heading and email on 2 lines) |
| **Import as module** | `import configfiles` → use as `configfiles.COOKIE_ACCEPT` |

**Locator types you can store here:** XPath, CSS selector, ID, name, class, link text. If you store an **ID** value (like the register-page inputs), use it with `"id"`, not `"xpath"`.

---

## 7. pages/ – one class per page

> ♻️ **Reusable page template:** the class structure (inherit `BaseDriver`, class-level `log`, `__init__` with `super()`) is identical for every page. 🔧 Only locators and method names change. Template: Reusable Code Map, B4.


Common structure in every page:
```python
class SomePage(BaseDriver):                                   # inherits waits
    log = Utils().custom_logger(logLevel=logging.DEBUG)       # class-level logger

    def __init__(self, driver):
        super().__init__(driver)                              # pass driver up to BaseDriver
```

### 7.1 welcomepage.py

> ♻️ `cookie_accept()` is a **reusable optional-element pattern** (try/except `TimeoutException`) for any cookie banner, ad or popup that may or may not appear. Shorter version: `click_if_present()` (B1).

```python
import logging
from selenium.common import TimeoutException
import configfiles
from base import BaseDriver
from pages.emailpage import EmailPage
from utilities import Utils


class WelcomePage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.DEBUG)

    def __init__(self, driver):
        super().__init__(driver)

    def cookie_accept(self):
        try:
            cookie_button = self.wait_until_element_is_clickable("xpath", configfiles.COOKIE_ACCEPT)
            cookie_button.click()
            self.log.info("cookie button was clicked")
        except TimeoutException:
            self.log.warning("Cookie popup not displayed. Continuing execution.")

    def sign_in(self):
        sign_in_button = self.wait_until_element_is_clickable("xpath", configfiles.SIGN_IN_BUTTON_PATH)
        sign_in_button.click()
        self.log.info("Sign In button was clicked")
        email_page = EmailPage(self.driver)
        return email_page
```
**Concepts:** optional element handling with `try/except TimeoutException` (cookie popup may not appear → test continues) • navigation: `sign_in()` returns `EmailPage`.

### 7.2 emailpage.py
```python
class EmailPage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.INFO)

    def __init__(self, driver):
        super().__init__(driver)

    def get_title_email(self):
        title = self.wait_until_element_is_visible("xpath", configfiles.EMAIL_PAGE_TITLE_PATH)
        return title.text

    def get_description_email(self):
        description = self.wait_until_element_is_visible("xpath", configfiles.EMAIL_PAGE_DESCRIPTION_PATH)
        return description.text

    def email(self, user_email):
        email_placeholder = self.wait_until_element_is_clickable("xpath", configfiles.EMAIL_PLACEHOLDER_PATH)
        email_placeholder.clear()
        email_placeholder.click()
        email_placeholder.send_keys(user_email)

    def submit_button(self):
        submit_button = self.wait_until_element_is_clickable("xpath", configfiles.SUBMIT_EMAIL_BUTTON_PATH)
        submit_button.click()
        password_page = PasswordPage(self.driver)
        return password_page
```
**Concepts:**
- **Getter methods** (`get_title_email`) return text; the test compares it with the expected text.
- **Action methods** (`email`) take data as a **parameter** (`user_email`), so no hard-coded data.
- `clear()` → `click()` → `send_keys()` is a safe typing sequence.
- Navigation: `submit_button()` returns `PasswordPage`.

### 7.3 passwordpage.py
```python
class PasswordPage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.DEBUG)

    def get_title_password(self):
        title = self.wait_until_element_is_visible("xpath", configfiles.PASSWORD_PAGE_TITLE_PATH)
        return title.text

    def password(self, user_password):
        input_password = self.wait_until_element_is_clickable("xpath", configfiles.PASSWORD_PLACEHOLDER_PATH)
        input_password.clear()
        input_password.click()
        input_password.send_keys(user_password)

    def submit_password(self):
        submit_button = self.wait_until_element_is_clickable("xpath", configfiles.SUBMIT_PASSWORD_BUTTON_PATH)
        submit_button.click()
        homepage = HomePage(self.driver)
        return homepage
```
**Concepts:** same pattern • navigation: `submit_password()` returns `HomePage`.

### 7.4 homepage.py

> ♻️ The list-and-click loop (collect items → compare text → click → `for…else`) is a **reusable 'select from list by text' pattern**. Move it into `BaseDriver` as `select_from_list_by_text()` (B1). 🔧 The `input()` prompt is project-specific.

```python
class HomePage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.DEBUG)

    def my_account_button(self):
        my_account_cta = self.wait_until_element_is_clickable("xpath", configfiles.MY_ACCOUNT_BUTTON_PATH)
        my_account_cta.click()
        while True:
            user_action = input("Please enter the action : My Account/ Display Language/Help /Log out")
            pop_list = self.wait_until_all_elements_are_present("xpath", configfiles.PROFILE_LISTS_SELECTION_PATH)
            self.log.info(len(pop_list))
            for result in pop_list:
                if user_action.strip().lower() == result.text.strip().lower():
                    result.click()
                    self.log.info(f"{user_action} was clicked successfully")
                    break
            else:
                self.log.warning("Invalid action entered")
                continue
            break
        my_account_page = MyAccountPage(self.driver)
        return my_account_page
```
**Concepts:**
- **Dynamic list handling:** collect all menu items (`find` list), loop, compare text, click the match.
- **`input()`**: takes the menu choice from the user at run time (interactive).
- **`strip().lower()`**: ignore spaces and capital letters when comparing.
- **`for … else`**: the `else` block runs **only when the loop finishes without `break`** (= no match found → warn and ask again).
- **`while True` + `continue` + `break`**: keep asking until a valid choice is clicked.
- Navigation: returns `MyAccountPage`.

**How the loop works**
```
while True ── ask user ── loop over menu items
                              ├─ match found → click → break (leave for) → break (leave while)
                              └─ no match   → for-else runs → warn → continue (ask again)
```

### 7.5 myaccountpage.py

> ♻️ Same reusable **select-from-list-by-text** pattern as `HomePage`.

```python
class MyAccountPage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.INFO)

    def profile_menu(self):
        pop_menu_profile = self.wait_until_element_is_clickable("xpath", configfiles.PROFILE_BUTTON_PATH)
        pop_menu_profile.click()
        while True:
            user_action = input("Please enter the action : Back to DAZN/ Get Help/ Log out: ")
            pop_menu_lists = self.wait_until_all_elements_are_present("xpath", configfiles.MY_ACCOUNT_POP_MENU_PATH)
            self.log.info(len(pop_menu_lists))
            for result in pop_menu_lists:
                if user_action.strip().lower() == result.text.strip().lower():
                    result.click()
                    self.log.info(f"{user_action} clicked successfully")
                    break
            else:
                self.log.warning("Invalid action entered")
                continue
            return user_action.strip().lower()
```
**Concepts:** same list-and-click loop • here `return` exits the loop and function directly • returns the **chosen action as a string** (not a page) – this is the last page in the flow, and the string can be used to decide where to go next.

### Logging in pages
| Level | Used for | Example in code |
|-------|----------|-----------------|
| `DEBUG` | Detailed info | `Email was passed successfully` |
| `INFO` | Normal steps | `Sign In button was clicked` |
| `WARNING` | Something unexpected but not fatal | `Cookie popup not displayed` |
| `ERROR` | Something failed | Failed verifications in Utils |

---

## 8. Page-to-page navigation (main concept)

> ♻️ **Reusable pattern for ANY web application:** a method that goes to another page returns the next page object.


### 8.1 The idea
> **When an action takes you to another page, the page method creates and returns the next page's object.**

That gives a clear, readable flow in the test and removes the need to manually create each page object.

```python
# Method inside WelcomePage
def sign_in(self):
    self.wait_until_element_is_clickable("xpath", configfiles.SIGN_IN_BUTTON_PATH).click()
    return EmailPage(self.driver)          # <-- navigation: return the NEXT page
```

### 8.2 Navigation map of this project
| From page | Method | Returns | Meaning |
|-----------|--------|---------|---------|
| `WelcomePage` | `sign_in()` | `EmailPage` | Click Log in → email screen |
| `EmailPage` | `submit_button()` | `PasswordPage` | Submit email → password screen |
| `PasswordPage` | `submit_password()` | `HomePage` | Submit password → home |
| `HomePage` | `my_account_button()` | `MyAccountPage` | Open profile menu → account page |
| `MyAccountPage` | `profile_menu()` | `str` (action) | Last page; returns chosen action |

### 8.3 How the test uses it (chain of objects)
```python
self.welcome_page.cookie_accept()                       # stays on WelcomePage (no navigation)
self.email_page = self.welcome_page.sign_in()           # now on EmailPage
self.password_page = self.email_page.submit_button()    # now on PasswordPage
self.homepage = self.password_page.submit_password()    # now on HomePage
self.my_account_page = self.homepage.my_account_button()# now on MyAccountPage
self.my_account_page.profile_menu()
```
Each variable name tells you **which page you are on**; only the first page object (`WelcomePage`) is created manually.

### 8.4 Method chaining (shorter style, optional)
Because every method returns the next page, you can chain:
```python
home = (WelcomePage(driver)
        .sign_in()
        .submit_button())          # needs email typed first in a real flow
```
Recommended when typing methods also `return self`:
```python
def email(self, user_email):
    ...
    return self                    # stay on the same page, allows chaining

home = (EmailPage(driver)
        .email("user@example.com")
        .submit_button()
        .password("<password>")
        .submit_password())
```

### 8.5 Three types of page methods
| Type | Returns | Example |
|------|---------|---------|
| **Action, same page** | nothing (or `self`) | `cookie_accept()`, `email()`, `password()` |
| **Action, new page** | next page object | `sign_in()`, `submit_button()` |
| **Getter** | text / value | `get_title_email()`, `get_title_password()` |

### 8.6 Navigation rules
1. Import the **next page** in the file of the **current page** (`emailpage.py` imports `PasswordPage`).
2. Create it with the **same driver**: `PasswordPage(self.driver)`. The browser is shared; only the "page class" changes.
3. Return it **after** the click, so the next page loads while you move on (waits inside the next page's methods handle loading).
4. Keep verification **outside** navigation methods (do it in the test through getters).
5. If the click may **fail to navigate** (e.g. wrong password), return the **current page** (`self`) or an error page instead.

### 8.7 Circular import warning ⚠️
Navigation in **one direction** is fine (`Welcome → Email → Password → Home → MyAccount`).
If a page needs to go **back** (e.g. `MyAccountPage` "Back to DAZN" → `HomePage`), then `homepage.py` and `myaccountpage.py` would import each other → `ImportError` (circular import).

**Fix: import inside the method**
```python
# myaccountpage.py
def back_to_home(self):
    from pages.homepage import HomePage      # local import avoids the circular import
    self.wait_until_element_is_clickable("xpath", configfiles.MY_ACCOUNT_POP_MENU_PATH).click()
    return HomePage(self.driver)
```

### 8.8 Conditional navigation (next page depends on the choice)
Currently `HomePage.my_account_button()` always returns `MyAccountPage`, even if the user picks "Log out". Better:
```python
def my_account_button(self, user_action):
    from pages.myaccountpage import MyAccountPage
    from pages.welcomepage import WelcomePage

    self.wait_until_element_is_clickable("xpath", configfiles.MY_ACCOUNT_BUTTON_PATH).click()
    items = self.wait_until_all_elements_are_present("xpath", configfiles.PROFILE_LISTS_SELECTION_PATH)
    for item in items:
        if item.text.strip().lower() == user_action.strip().lower():
            item.click()
            break
    else:
        raise ValueError(f"Menu option not found: {user_action}")

    destinations = {
        "my account": MyAccountPage,
        "log out": WelcomePage,
    }
    page_class = destinations.get(user_action.strip().lower())
    return page_class(self.driver) if page_class else self
```
- **Dictionary mapping** of text → page class replaces long `if/elif`.
- Returns `self` when the option stays on the same page (e.g. a language popup).

### 8.9 Negative flow example (stay on same page)
```python
def submit_password(self, expect_success=True):
    self.wait_until_element_is_clickable("xpath", configfiles.SUBMIT_PASSWORD_BUTTON_PATH).click()
    if expect_success:
        return HomePage(self.driver)
    return self                      # wrong password → still on PasswordPage (an error message is shown)
```

### 8.10 Ready-made example: adding one more page
Adding a `ProfilePage` reached from `MyAccountPage`:
```python
# pages/profilepage.py
import logging
import configfiles
from base import BaseDriver
from utilities import Utils


class ProfilePage(BaseDriver):
    log = Utils().custom_logger(logLevel=logging.INFO)

    def __init__(self, driver):
        super().__init__(driver)

    def get_profile_name(self):
        return self.wait_until_element_is_visible("xpath", configfiles.PROFILE_NAME_PATH).text
```
```python
# configfiles.py
PROFILE_NAME_PATH = "<locator from SelectorsHub: profile name text>"
```
```python
# pages/myaccountpage.py
from pages.profilepage import ProfilePage

def open_profile(self):
    self.wait_until_element_is_clickable("xpath", configfiles.PROFILE_BUTTON_PATH).click()
    return ProfilePage(self.driver)
```
```python
# test
profile_page = self.my_account_page.open_profile()
assert profile_page.get_profile_name() != ""
```

---

## 9. utilities.py – Utils

> ♻️ `Utils` is mostly reusable: `custom_logger`, the three data readers and the soft-assert approach can be copied to any project. 🔧 Only `verify_email_page` / `verify_password_page` are page-specific.


```python
import inspect, logging, json, yaml, softest
from openpyxl import load_workbook, Workbook


class Utils(softest.TestCase):
    ...
```
`Utils` extends `softest.TestCase`, which gives it **soft assertion** methods (`soft_assert`, `assert_all`) as well as normal `assertEqual`.

### 9.1 custom_logger()

> ♻️ **REUSABLE – copy as-is.** Improved version with a handler guard: B2.

```python
def custom_logger(self, logLevel=logging.DEBUG):
    logger_name = inspect.stack()[1][3]          # name of the caller
    logger = logging.getLogger(logger_name)
    logger.setLevel(logLevel)
    fh = logging.FileHandler("./testdata/automation.log")
    fh.setLevel(logLevel)
    formatter = logging.Formatter('%(asctime)s - %(message)s', datefmt='%d-%m-%y %H:%M:%S')
    fh.setFormatter(formatter)
    logger.addHandler(fh)
    return logger
```
| Step | Meaning |
|------|---------|
| `inspect.stack()[1][3]` | Gets the **name of the caller** (class name when called in a class body, method name when called inside a method) so each log line is tied to a logger |
| `logging.getLogger(name)` | Creates/returns a named logger |
| `setLevel` | Minimum level to record (DEBUG < INFO < WARNING < ERROR < CRITICAL) |
| `FileHandler` | Sends logs to a file (`./testdata/automation.log`) |
| `Formatter` | Log line layout: time - message |
| `addHandler` | Attaches the file handler to the logger |

**Usage:** `log = Utils().custom_logger(logLevel=logging.INFO)` then `self.log.info("message")`.

### 9.2 Soft assertion vs hard assertion

> ♻️ Soft assertion is a **reusable technique** for any test with several checks.

| Hard assert | Soft assert |
|-------------|-------------|
| Stops the test at first failure | Records failure and **continues** |
| `self.assertEqual(a, b)` | `self.soft_assert(self.assertEqual, a, b, "msg")` |
| Only first failure visible | **All failures** reported together at `assert_all()` |

**Commented block at the bottom of `utilities.py`:** it shows the same two checks written as normal (hard) `self.assertEqual(actual, expected, "msg")`. It is only a note: with hard asserts, if the title check fails the description check never runs; with soft asserts both run and both failures are reported.

### 9.3 verify_email_page()

> ♻️🔧 Reusable pattern (`soft_assert` → log → `assert_all()`); 🔧 the title/description checks are specific. Generic version: `verify_equal()` (B3).

```python
def verify_email_page(self, actual_title, expected_title, actual_description, expected_description):
    self.log = self.custom_logger(logLevel=logging.DEBUG)
    self.soft_assert(self.assertEqual, actual_title, expected_title, "Title verification failed")
    if actual_title == expected_title:
        self.log.info("Email page verified successfully")
    else:
        self.log.error("Email page verification failed. "
                       f"Expected: {expected_title}, Actual: {actual_title}")
    self.soft_assert(self.assertEqual, actual_description, expected_description,
                     "Description verification failed")
    ...
    self.assert_all()      # raises ONE error listing every failed check
```
**Concepts:** two checks (title + description) in one method • `soft_assert` stores the failure • `if/else` writes pass or error logs • **`assert_all()` must be called at the end**, otherwise failures are not reported • f-strings in log messages.

### 9.4 verify_password_page()

> ♻️🔧 Same pattern as `verify_email_page`; use `verify_equal()` (B3) instead.

Same idea for the password page title (`actual_title_password` vs `expected_title_password`). It uses `self.log`, which is created inside `verify_email_page`, so call `verify_email_page` first (or create `self.log` in this method too – see section 16).

### 9.5 Data readers

> ♻️ **REUSABLE – copy as-is.** Works with any `.xlsx`, `.json` or `.yaml` test data file.

| Method | Reads | Returns |
|--------|-------|---------|
| `read_data_from_excel(file_name, sheet)` | `.xlsx` | **list of lists** (rows), header row skipped |
| `read_data_from_json(file_name)` | `.json` | list / dict from the file |
| `read_data_from_yaml(file_name)` | `.yaml` | list / dict from the file |

```python
def read_data_from_excel(self, file_name, sheet):
    try:
        datalist = []
        wb = load_workbook(filename=file_name)
        sh = wb[sheet]
        row_ct = sh.max_row
        col_ct = sh.max_column
        for i in range(2, row_ct + 1):                 # start at 2 → skip header
            row = []
            for j in range(1, col_ct + 1):
                row.append(sh.cell(row=i, column=j).value)
            datalist.append(row)
        wb.close()
        return datalist
    except FileNotFoundError:
        raise FileNotFoundError("File not found")
```
```python
def read_data_from_json(self, file_name):
    try:
        with open(file_name, "r") as file:
            return json.load(file)
    except FileNotFoundError:
        raise FileNotFoundError("JSON file not found")
    except json.JSONDecodeError:
        raise ValueError("Invalid JSON format")
```
```python
def read_data_from_yaml(self, file_name):
    try:
        with open(file_name, "r") as file:
            return yaml.safe_load(file)
    except FileNotFoundError:
        raise FileNotFoundError("YAML file not found")
    except yaml.YAMLError:
        raise ValueError("Invalid YAML format")
```
**Concepts:** `try/except` with friendly custom errors • `with open()` auto-closes the file • `json.load` / `yaml.safe_load` (use `safe_load`, not `load`, for safety) • nested loops over rows/columns • Excel row/column numbers start at **1**.

---

## 10. testdata/ folder

> ♻️🔧 File formats and key names are a reusable pattern; 🔧 the content is project-specific.


| File | Purpose |
|------|---------|
| `testdata_list.json` | Users for the test (JSON) |
| `testdata.yaml` | Same data in YAML |
| `testdata.xlsx` (sheet `user-details`) | Same data in Excel |
| `automation.log` | Written by `Utils.custom_logger()` (page and util logs) |
| `logfile.txt` | Written by `logging.basicConfig()` in `conftest.py` |

**JSON (`testdata_list.json`)**
```json
[
  {"user_email": "user1@example.com", "user_password": "<password1>"},
  {"user_email": "user2@example.com", "user_password": "<password2>"}
]
```
**YAML (`testdata.yaml`)**
```yaml
- user_email: user1@example.com
  user_password: <password1>
- user_email: user2@example.com
  user_password: <password2>
```
**Excel (sheet `user-details`, row 1 = header)**
| user_email | user_password |
|------------|---------------|
| user1@example.com | `<password1>` |
| user2@example.com | `<password2>` |

> **Security tip:** don't commit real passwords to Git. Use test accounts, environment variables or a `.gitignore`d file.

**Key rule:** keys / header names (`user_email`, `user_password`) must **match the test method's argument names** when `@unpack` is used.

---

## 11. testcases/conftest.py

> ♻️ **Most of `conftest.py` is reusable.** Copy it to a new project and change only the report folder, default URL and report title. Minimal version: B5.


`conftest.py` is a special pytest file loaded **automatically**. It holds shared **fixtures, hooks and options**. No import needed in tests.

### 11.1 Imports and constants
```python
REPORT_DIRECTORY = "./reports/DAZN"
SCREENSHOT_DIRECTORY = os.path.join(REPORT_DIRECTORY, "testcases")
```
`os.path.join` builds paths correctly for Windows/Linux.

### 11.2 Logging configuration (`logging.basicConfig`)

> ♻️ Copy as-is; change the log file name.

```python
logging.basicConfig(
    level=logging.DEBUG,
    filemode="a",                                  # append, don't overwrite
    filename="./testdata/logfile.txt",
    format="%(asctime)s %(message)s",
    datefmt="%d/%m/%Y %I:%M:%S %p"
)
```
Configures the **root logger** (the default for the whole run). `%I:%M:%S %p` = 12-hour time with AM/PM.

### 11.3 Custom command-line options – `pytest_addoption`

> ♻️ Copy as-is; change the default URL.

```python
def pytest_addoption(parser):
    parser.addoption("--browser", action="store", default="chrome")
    parser.addoption("--url", action="store", default="https://dazn.com")
```
Run with `pytest --browser firefox --url https://dazn.com`. Read them with `request.config.getoption("--browser")`.

### 11.4 Hook: `pytest_sessionstart`

> ♻️ Copy as-is (use one report-folder constant everywhere).

```python
def pytest_sessionstart(session):
    session.start_time = time.time()            # remember start (for total duration)
    session.config.test_results = []            # list that collects every test result
    os.makedirs("./reports/testcases", exist_ok=True)
```
Runs **once before all tests**. `exist_ok=True` = no error if the folder already exists.

### 11.5 Browser fixture – `setup`

> ♻️ **REUSABLE browser factory** – works for any project. Add more browsers or headless options in the dictionary/options as needed.

```python
@pytest.fixture(scope="class")
def setup(request):
    browser = request.config.getoption("--browser")
    url = request.config.getoption("--url")

    if not url.startswith(("http://", "https://")):
        url = "https://" + url

    browsers = {"chrome": webdriver.Chrome, "firefox": webdriver.Firefox, "edge": webdriver.Edge}

    driver = None
    try:
        driver = browsers[browser.lower()]()
        logging.info(f"Browser initialized successfully {browser}")
    except KeyError:
        logging.warning(f"Browser {browser} not supported")
        raise
    except Exception as e:
        logging.warning(f"{browser} browser initialization failed: {e}")
        raise

    try:
        driver.maximize_window()
        driver.get(url)
        request.cls.driver = driver
        yield driver
        time.sleep(4)
    finally:
        if driver:
            driver.quit()
```
| Concept | Explanation |
|---------|-------------|
| **Fixture** | Setup/teardown code shared by tests |
| **`scope="class"`** | Runs **once per test class**: one browser for all tests in the class |
| **`request`** | Built-in object giving access to config, class, etc. |
| **Dictionary dispatch** | `browsers = {name: class}` replaces a long `if/elif`. `browsers["chrome"]()` creates the driver |
| **`.lower()`** | Allows `Chrome`, `CHROME`, `chrome` |
| **`startswith((a, b))`** | Checks several prefixes at once; adds `https://` if missing |
| **`KeyError` handling** | Unsupported browser name → log warning and re-raise |
| **`raise`** | Re-throws the error so the test run stops clearly |
| **`request.cls.driver = driver`** | Stores driver on the **test class**, so tests use `self.driver` |
| **`yield`** | Everything **before** = setup; everything **after** = teardown |
| **`try / finally`** | `driver.quit()` always runs, even when a test fails |
| **`time.sleep(4)`** | Hard wait to see the final screen before closing (optional) |

### 11.6 Hook: `pytest_runtest_makereport` (core of reporting)

> ♻️ **REUSABLE 'collect result + screenshot on failure' hook** – copy as-is; change folder names.

```python
@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    report = outcome.get_result()
    ...
```
| Concept | Explanation |
|---------|-------------|
| **Hook** | A pytest function that runs at a specific moment automatically |
| **`hookwrapper=True`** | Wraps the normal hook: code before `yield` runs first, then pytest creates the result, then your code gets it |
| **`outcome.get_result()`** | The test report object |
| **`report.when`** | `"setup"`, `"call"` or `"teardown"`. The code checks `"call"` (the actual test body) |
| **`item`** | The current test (`item.nodeid` = full test name, `item.instance` = class object) |
| **`xfail`** | `hasattr(report, "wasxfail")` detects expected failures |

**Status logic**
```python
if xfail or report.skipped:  status = "SKIPPED"
elif report.failed:          status = "FAILED"
else:                        status = "PASSED"
```

**Result dictionary stored for every test**
```python
result = {"name": item.nodeid, "status": status, "duration": round(report.duration, 2),
          "error": "", "screenshot": ""}
```

**Failure handling**
1. `result["error"] = str(report.longrepr)` → full error text.
2. Create the screenshot folder.
3. Build a safe file name: replace `/`, `\`, `::` with `-` / `_` and add `.png`.
4. Find the driver: `item.instance.driver` (set by the fixture) → fallback `item.funcargs.get("setup")`.
5. `driver.save_screenshot(path)` → store a **relative** path (`testcases/<name>.png`) so the HTML report can show it from any machine.
6. If pytest-html is used (`--html`), add an `<img>` via `pytest_html.extras.html(...)`:
   - `item.config.option.htmlpath` = the path given to `--html` (it is `None` when `--html` is not used, so this step is skipped).
   - `os.path.dirname(str(html_path)) or "."` = folder of the html report.
   - `os.path.relpath(screenshot, html_folder)` = image path **relative to the report**, so the picture still loads when the folder is moved.
   - The `<img>` has `onclick="window.open(this.src, '_blank')"`, so clicking it opens the full image in a new tab.
7. `item.config.test_results.append(result)` → saved for the custom report.
8. `report.extras = extras` → attaches extras to pytest-html. The URL link `pytest_html.extras.url("https://beta.dazn.com")` is also added to each result.

**Defensive code to note:** `getattr(obj, "name", default)` safely reads an attribute that might not exist.

### 11.7 Report title hook

> 🔧 Project-specific title text.

```python
def pytest_html_report_title(report):
    report.title = "DAZN AUTOMATION REPORT"
```
Changes the title of the pytest-html report.

### 11.8 `generate_custom_report(test_results, total_duration, browser)`

> ♻️🔧 **REUSABLE HTML dashboard generator** – change only the title, footer and environment text.

Builds a **standalone HTML dashboard** (no extra libraries).
| Part | Concept |
|------|---------|
| Counts | `sum(1 for t in results if t["status"] == "PASSED")` (generator expression) |
| Percentages | `round((passed / total) * 100, 1) if total else 0` (**avoids division by zero**) |
| Donut chart | CSS `conic-gradient` using `pass_end` and `fail_end` percentages |
| Table rows | Loop over results and build `<tr>` strings with f-strings |
| Escaping | `html.escape()` on names and errors, so special characters like `<` don't break the page |
| Screenshot link | `<a><img></a>`, opens the image in a new tab |
| Empty state | If no results → "No test results available" row |
| CSS in an f-string | Curly braces doubled `{{ }}` so Python doesn't treat them as variables |
| Responsive design | `@media` queries for small screens |
| Save | `os.makedirs(..., exist_ok=True)` then `open(path, "w", encoding="utf-8")` |
| Log | Logs the absolute report path |

### 11.9 Hook: `pytest_sessionfinish`

> ♻️ Copy as-is.

```python
def pytest_sessionfinish(session, exitstatus):
    total_duration = round(time.time() - session.start_time, 2)
    browser = session.config.getoption("--browser")
    generate_custom_report(session.config.test_results, total_duration, browser)
    print(...)
```
Runs **once after all tests**, calculates total time, creates the report and prints a banner with the report path in the console (`print` + `os.path.abspath`).

### Hooks order in a run
```
pytest_addoption → pytest_sessionstart → [fixture setup → test → pytest_runtest_makereport] × N
                                       → pytest_sessionfinish
```

---

## 12. testcases/test file (the test)

> ♻️ The test **class skeleton** (`usefixtures` + `@ddt` + autouse page setup + `@data/@unpack`) is reusable for every test class (B6). 🔧 The test steps are project-specific.


```python
import logging
import pytest
import softest
from ddt import ddt, data, unpack, file_data
import configfiles
from pages.welcomepage import WelcomePage
from utilities import Utils


@pytest.mark.usefixtures("setup")
@ddt()
class TestMainFile(softest.TestCase):
    log = Utils().custom_logger(logLevel=logging.INFO)

    @pytest.fixture(autouse=True)
    def class_setup(self):
        self.welcome_page = WelcomePage(self.driver)
        self.soft = Utils()

    @data(*Utils().read_data_from_json("<path to>/testdata_list.json"))
    def test_01_user_login(self, user_email, user_password):
        self.welcome_page.cookie_accept()
        self.email_page = self.welcome_page.sign_in()
        self.actual_title_email = self.email_page.get_title_email()
        self.actual_description = self.email_page.get_description_email()
        self.soft.verify_email_page(
            self.actual_title_email, configfiles.EMAIL_PAGE_TITLE,
            self.actual_description, configfiles.EMAIL_PAGE_DESCRIPTION
        )
        self.email_page.email(user_email)
        self.password_page = self.email_page.submit_button()
        self.actual_title_password = self.password_page.get_title_password()
        self.soft.verify_password_page(
            self.actual_title_password,
            configfiles.PASSWORD_PAGE_TITLE.format(user_email=user_email),
        )
        self.password_page.password(user_password)
        self.homepage = self.password_page.submit_password()
        self.my_account_page = self.homepage.my_account_button()
        self.my_account_page.profile_menu()
```

### Concepts line by line
| Code | Concept |
|------|---------|
| `@pytest.mark.usefixtures("setup")` | Runs the `setup` fixture (browser) for the class **without passing it as an argument** |
| `@ddt()` | Class decorator that enables data-driven tests (usual form is `@ddt`) |
| `softest.TestCase` | Test class base with soft-assert support |
| `log = Utils().custom_logger(...)` | Class-level logger shared by all tests |
| `@pytest.fixture(autouse=True)` | Runs automatically **before every test method** |
| `def class_setup(self)` | Creates `WelcomePage(self.driver)` for each test. `self.driver` exists because `setup` stored it with `request.cls.driver` |
| `self.soft = Utils()` | Helper object used for verification methods |
| `@data(*list)` | `*` spreads the list so **each user = one test run** |
| `test_01_...` | Test method name must start with `test_`; numbers control readable naming/order |
| Test steps | Written as a story using page objects (navigation chain, section 8) |
| `.format(user_email=...)` | Fills the `{user_email}` placeholder in the expected text |
| Verification | Done through `Utils` soft-assert methods |

### Fixture order at run time
```
setup (class scope)  →  class_setup (function scope, autouse)  →  test method
   browser opens            page object created                      steps run
```
Higher scope fixtures run first.

### Recommended version (ddt unpack + safe path)
```python
import os

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))     # project root
DATA_FILE = os.path.join(BASE_DIR, "testdata", "testdata_list.json")

@pytest.mark.usefixtures("setup")
@ddt
class TestMainFile(softest.TestCase):

    @data(*Utils().read_data_from_json(DATA_FILE))
    @unpack                                                  # dict keys → argument names
    def test_01_user_login(self, user_email, user_password):
        ...
```

### Other data sources
```python
# Excel (list of lists → @unpack required)
@data(*Utils().read_data_from_excel(EXCEL_FILE, "user-details"))
@unpack
def test_01_user_login(self, user_email, user_password): ...

# YAML via helper (list of dicts → @unpack required)
@data(*Utils().read_data_from_yaml(YAML_FILE))
@unpack
def test_01_user_login(self, user_email, user_password): ...

# Direct JSON/YAML with ddt (no @unpack needed)
@file_data("../testdata/testdata_list.json")
def test_01_user_login(self, user_email, user_password): ...
```

---

## 13. reports/ folder

| Output | Created by | Notes |
|--------|-----------|-------|
| `reports/DAZN/report.html` | `generate_custom_report()` | Custom dashboard (counts, donut chart, table) |
| `reports/DAZN/testcases/*.png` | `pytest_runtest_makereport` | Screenshot of every **failed** test |
| `--html=...` file (optional) | `pytest-html` | Standard pytest-html report with title and extras |

**Custom report shows:** total/passed/failed/skipped, pass-fail-skip %, donut chart, browser, generated time, total duration, per-test status, duration, failure text and screenshot.

---

## 14. Full execution flow (step by step)

1. **Command:** `python -m pytest testcases/test_main.py --browser chrome -s`
2. pytest loads `conftest.py` → logging configured, options registered.
3. `pytest_sessionstart` → start time saved, results list created.
4. ddt expands `test_01_user_login` into **one test per user** in the data file.
5. `setup` fixture (class scope) → browser started, URL opened, `request.cls.driver` set.
6. `class_setup` (autouse) → `WelcomePage` created.
7. **Test runs:**
   - `cookie_accept()` → `sign_in()` → **EmailPage**
   - read title + description → soft-verify
   - `email(user_email)` → `submit_button()` → **PasswordPage**
   - read title → soft-verify
   - `password(user_password)` → `submit_password()` → **HomePage**
   - `my_account_button()` (asks you for the menu option) → **MyAccountPage**
   - `profile_menu()` (asks you for the account option)
8. `pytest_runtest_makereport` → status, duration, error, screenshot (if failed) stored.
9. After the class: `time.sleep(4)` → `driver.quit()`.
10. `pytest_sessionfinish` → custom HTML report generated.

---

## 15. Python concepts used (quick reference)

| Concept | Where used | Short note |
|---------|-----------|------------|
| Classes & objects | All pages, Utils | Blueprint + instance |
| `__init__` & `super()` | Pages | Pass `driver` to parent |
| Inheritance | `Page(BaseDriver)`, `Utils(softest.TestCase)` | Reuse parent code |
| Class variable | `log = ...` | Shared by all instances |
| Return objects | Navigation methods | Return the next page |
| Constants | `configfiles` | ALL_CAPS values |
| `try / except / else / finally` | Cookie popup, readers, fixture | Error handling |
| `raise` | Fixture, readers | Re-throw / custom errors |
| `for … else` | HomePage, MyAccountPage | `else` runs when no `break` |
| `while True` + `break/continue` | Menu loops | Repeat until valid |
| `input()` | Menu loops | Read user choice (needs `-s`) |
| String methods | `strip()`, `lower()`, `startswith()`, `replace()` | Clean and compare |
| f-strings & `.format()` | Logs, HTML, expected text | Insert variables |
| Dictionary | Browser map, result dict | Lookup / store |
| List & loops | Menus, results, rows | Iterate |
| Generator expression | Counting PASSED/FAILED | `sum(1 for ...)` |
| Unpacking `*list` | `@data(*...)` | Spread items |
| `with open()` | JSON/YAML/HTML writing | Auto-close |
| `os.path`, `os.makedirs` | Reports, screenshots | Safe paths |
| `time` | Duration, strftime, sleep | Timing |
| `inspect.stack()` | Logger name | Get caller name |
| `html.escape` | Report | Prevent broken HTML |
| `getattr` / `hasattr` | Hook | Safe attribute access |
| Decorators | `@pytest.fixture`, `@data`, `@ddt`, `@pytest.hookimpl`, `@pytest.mark` | Add behaviour |
| `yield` | Fixture, hook wrapper | Split setup/teardown |

**Pytest/Selenium concepts:** fixtures (scope, autouse, usefixtures) • `conftest.py` • hooks • CLI options • explicit waits • Expected Conditions • JS execution • frames • screenshots • POM • data-driven testing • soft assertions • logging • custom HTML reporting.

---

## 16. Things to check / improvements

| # | Where | Issue | Fix |
|---|-------|-------|-----|
| 1 | `base.py` → `scroll_to_the_element` | `self.wait.until_element_is_present(...)` does not exist on `WebDriverWait` | Use `self.wait_until_element_is_present(...)` |
| 2 | Test file → `@data(*dicts)` | `@data` with dicts needs **`@unpack`** to split into `user_email`, `user_password` (only `@file_data` unpacks automatically) | Add `@unpack` |
| 3 | Test file → data path | In `"D:\dazn_automation\testdata\..."` the `\t` is read as a **TAB** character | Use `r"D:\..."`, `\\`, or `os.path.join` (see section 12) |
| 4 | `@ddt()` | Usual form is `@ddt` | Use `@ddt` if you get a TypeError |
| 5 | `conftest.py` paths | `sessionstart` creates `./reports/testcases`, but screenshots/report go to `./reports/DAZN/...`; final `print` shows `./reports/report.html` | Use `REPORT_DIRECTORY` everywhere |
| 6 | `custom_logger` | Every call adds **another** FileHandler → duplicate log lines | Add `if not logger.handlers:` before `addHandler` |
| 7 | Two log files | `basicConfig` → `logfile.txt` and `custom_logger` → `automation.log`; messages may appear in both | Keep one approach |
| 8 | `verify_password_page` | Uses `self.log` that exists only after `verify_email_page` ran | Set `self.log` in this method too |
| 9 | `input()` in pages | Blocks the run; fails in CI/headless; needs `-s` | Pass the menu option as a method argument or read from test data |
| 10 | Menu loops | `while True` may loop forever on bad input | Add a max attempts counter or raise an error |
| 11 | `my_account_button` | Always returns `MyAccountPage` even for "Log out" | Conditional navigation (section 8.8) |
| 12 | `cookie_accept` | When no popup appears it waits the full **30 s** | Use a shorter wait for optional elements |
| 13 | ddt + class-scope browser | All users run in the **same browser session**: a second user may start already logged in | Use function-scope fixture or log out at end |
| 14 | `time.sleep(4)` | Hard wait slows runs | Remove or keep for demos only |
| 15 | Report hook | Only the `call` phase is recorded; setup/teardown errors don't appear in the custom report | Also handle `report.when == "setup"` failures |
| 16 | Imports | `ModuleNotFoundError: base` when tests are in `testcases/` | Run `python -m pytest` from project root or add `pytest.ini` with `pythonpath = .` |
| 17 | Relative paths | `./testdata/...` and `./reports/...` depend on the **current folder** | Always run from project root, or build paths from `__file__` |
| 18 | Unused imports | `Workbook`, `unpack`, `file_data`, `import pytest_html` (used), etc. | Remove unused ones |
| 19 | Credentials | Real emails/passwords in test data | Use test accounts; keep out of Git |
| 20 | Log format | `%(asctime)s - %(message)s` lacks level and name | Add `%(levelname)s - %(name)s` |

---

## 17. Commands cheat sheet
```bash
# install
pip install selenium pytest pytest-html softest ddt pyyaml openpyxl

# run (from project root). -s is required because the pages use input()
python -m pytest testcases/test_main.py -s -v

# choose browser / url
python -m pytest testcases/test_main.py -s --browser firefox --url https://dazn.com

# also create the pytest-html report
python -m pytest testcases/test_main.py -s --html=reports/DAZN/pytest_report.html --self-contained-html

# run one test by name
python -m pytest -k "test_01_user_login" -s -v
```
Outputs: `reports/DAZN/report.html`, `reports/DAZN/testcases/*.png`, `testdata/automation.log`, `testdata/logfile.txt`.

---

## 18. Checklist: adding a new page
1. Add locators to `configfiles.py` (grouped under a `# PAGE NAME` comment).
2. Create `pages/<name>page.py` → `class <Name>Page(BaseDriver)` with `log`, `__init__`, `super().__init__(driver)`.
3. Add **action** methods (click/type), **getter** methods (return text).
4. In the **previous page**, make the navigating method `return <Name>Page(self.driver)`.
5. Watch for **circular imports** (use a local import inside the method if needed).
6. Add expected texts to `configfiles.py` and a `verify_...` method in `Utils` if needed.
7. Use the new page in the test: `new_page = previous_page.method()`.
8. Run the test and check log files and the report.
