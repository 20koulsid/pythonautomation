# Registered vs New User Flow

## Overview

After a user submits their email, the framework detects whether the user is already registered and returns the matching page object.

> [!NOTE]
> 🟢 **Existing user** → `PasswordPage`<br>
> 🔵 **New user** → `NewUserRegisterPage`

## Table of Contents

- [Execution Flow](#execution-flow)
- [Files Changed](#files-changed)
- [Implementation](#implementation)
- [Pending](#pending)

## Execution Flow

```mermaid
flowchart TD
    A[WelcomePage] --> B[EmailPage]
    B --> C[Submit Email]
    C --> D{Registered?}
    D -- Yes --> E[PasswordPage]
    D -- No --> F[NewUserRegisterPage]
    classDef existing fill:#d1fadf,stroke:#12803c,color:#000
    classDef newuser fill:#dbeafe,stroke:#1d4ed8,color:#000
    classDef decision fill:#fef3c7,stroke:#b45309,color:#000
    class E existing
    class F newuser
    class D decision
```

## Files Changed

| File | Change |
|---|---|
| `configfiles.py` | Added locators for the password and first name fields |
| `base.py` | Added `wait_until_any_element_is_visible` |
| `emailpage.py` | `submit_button` now returns the next page object |
| `testmainfile.py` | Branches on the returned page type |
| `welcomedpage.py` | **No change** |

## Implementation

### Step 1: Add Locators

**File:** `configfiles.py`

> [!TIP]
> Both values are **element IDs**.

```python
PASSWORD_FIELD_PATH = "password"
NEW_USER_FIRST_NAME_PATH = "firstName--1"
```

### Step 2: Add the Wait Helper

**File:** `base.py`

> [!IMPORTANT]
> Waits until **at least one** locator is visible. It relies on `self.wait` (a `WebDriverWait`) and raises `TimeoutException` if neither field appears.

Required import:

```python
from selenium.webdriver.support import expected_conditions as EC
```

Method:

```python
def wait_until_any_element_is_visible(self, *locators):
    element = self.wait.until(
        EC.any_of(
            *[
                EC.visibility_of_element_located(locator)
                for locator in locators
            ]
        )
    )
    return element
```

### Step 3: Detect the User Type

**File:** `emailpage.py`

Imports:

```python
from pages.newuserregisterpage import NewUserRegisterPage
from pages.passwordpage import PasswordPage
```

Updated method:

```python
def submit_button(self):
    submit_button = self.wait_until_element_is_clickable(
        "xpath", configfiles.SUBMIT_EMAIL_BUTTON_PATH
    )
    submit_button.click()

    self.log.info("Submit button clicked successfully")

    self.wait_until_any_element_is_visible(
        ("id", configfiles.PASSWORD_FIELD_PATH),
        ("id", configfiles.NEW_USER_FIRST_NAME_PATH)
    )

    password_field = self.driver.find_elements(
        "id", configfiles.PASSWORD_FIELD_PATH
    )

    if password_field and password_field[0].is_displayed():
        self.log.info("Existing user detected")
        return PasswordPage(self.driver)

    self.log.info("New user detected")
    return NewUserRegisterPage(self.driver)
```

### Step 4: Check the Welcome Page

**File:** `welcomedpage.py`

> [!IMPORTANT]
> No changes required, but **both CTA methods must return `EmailPage`**:

```python
return EmailPage(self.driver)
```

### Step 5: Update the Test

**File:** `testmainfile.py`

Imports:

```python
from pages.passwordpage import PasswordPage
from pages.newuserregisterpage import NewUserRegisterPage
```

Updated flow:

```python
email_page = self.welcome_page.get_started_annual_cta()

email_page.email(user_email)

next_page = email_page.submit_button()

if isinstance(next_page, PasswordPage):
    next_page.password(user_password)

elif isinstance(next_page, NewUserRegisterPage):
    # Continue registration flow
    pass
```

## Pending

> [!WARNING]
> The new user branch is **not implemented yet**.

- [ ] Implement the new user registration steps. The branch is currently `pass`, so a test that reaches it does not verify registration.
