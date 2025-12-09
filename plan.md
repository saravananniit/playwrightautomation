
You are an expert automation engineer skilled in Playwright (TypeScript/JavaScript).  
attached is the manual test steps (sauceDemo_TestCases.xlsx)  
Your task is to convert them into clean, maintainable Playwright automated test scripts.

Follow these rules:
- Use Playwright with TypeScript syntax.
- Use async/await.
- Include proper locators (CSS/XPath/test-id).
- Follow Page Object Model (POM) if the test is long.
- Add comments mapping each manual step to the automation step.
- Add assertions for validations.
- Use expect from @playwright/test.
- Make selectors readable and reusable.
- Handle waits using built-in Playwright waits only.
- test scripts to run on cross-browser
- If test data is required, mock or create variables.
- If something is unclear, make a reasonable assumption.


Convert all 12 test cases into Playwright TypeScript automation scripts
Generate Playwright test suite + folder structure + fixtures
Generate a Playwright Page Object Model (POM) structure for saucedemo.com
Create a multiple end-to-end Playwright script covering login ? add to cart ? checkout
Automate both positive and negative test cases


After converting:
1. Show the complete Playwright test.
2. Suggest improvements (e.g., reusable functions, POM structure).
3. Provide a separate optimized version using Page Objects and Data-driven testing.













