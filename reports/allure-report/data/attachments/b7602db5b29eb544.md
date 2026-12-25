# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LoginFunc.spec.js >> Login Functionality with POM
- Location: tests\LoginFunc.spec.js:23:1

# Error details

```
ReferenceError: page is not defined
```

# Test source

```ts
  1  | import LoginPage from '../pages/LoginPage';
  2  | import { ROUTES, TITLES } from '../utils/constants.js';
  3  | import { test, expect } from "../fixtures/baseFixture.js"; // 👈 our file
  4  | import { logger } from "../utils/logger.js";
  5  | 
  6  | 
  7  | test('Login Functionality Test', async ({ page }) => {
  8  |     // Navigate to the login page
  9  |     await page.goto('https://www.saucedemo.com/');
  10 | 
  11 |     // Fill in the username and password fields
  12 |     await page.locator("#user-name").fill("standard_user");
  13 |     await page.locator("#password").fill("secret_sauce");
  14 | 
  15 |     // Click the login button
  16 |     await page.click('#login-button');
  17 | 
  18 |     // Assert that the user is redirected to the dashboard
  19 |     await expect(page).toHaveURL(ROUTES.INVENTORY);
  20 | 
  21 | });
  22 | 
  23 | test('Login Functionality with POM', async ({ }) => {
  24 | 
> 25 |     const loginPage = new LoginPage(page);
     |                                     ^ ReferenceError: page is not defined
  26 |     await loginPage.open();
  27 |     await loginPage.login('standard_user', 'secret_sauce');
  28 | 
  29 | });
  30 | 
  31 | test('Login Functionality with POM 1', async ({ page }) => {
  32 | 
  33 |     const loginPage = new LoginPage(page);
  34 |     await loginPage.open();
  35 |     await loginPage.login('standard_user', 'secret_sauce');
  36 |     await expect(page.locator('.title')).toHaveText(TITLES.PRODUCTS);
  37 |     logger.info(`Opened login page: ${loginPage.page.url()}`);
  38 | 
  39 | });
  40 | 
  41 | test("Fixtures", async ({ loginPage, inventoryPage }) => {
  42 | 
  43 |     loginPage.open();
  44 |     await loginPage.login("standard_user", "secret_sauce");
  45 | })
  46 | 
  47 | 
```