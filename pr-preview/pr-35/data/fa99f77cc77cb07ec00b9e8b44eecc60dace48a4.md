# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: e2e/phone-toc-sheet.spec.ts >> the contents sheet on a phone >> opens by keyboard, holds focus, and Escape closes it and returns focus
- Location: tests/e2e/phone-toc-sheet.spec.ts:7:9

# Error details

```
Error: The page reported errors:
console.error: Access to font at 'https://db.onlinewebfonts.com/t/413438edc16177b70627d108238ec05f.woff2' from origin 'http://localhost:3100' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.
console.error: Access to font at 'https://db.onlinewebfonts.com/t/413438edc16177b70627d108238ec05f.woff' from origin 'http://localhost:3100' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 4

- Array []
+ Array [
+   "console.error: Access to font at 'https://db.onlinewebfonts.com/t/413438edc16177b70627d108238ec05f.woff2' from origin 'http://localhost:3100' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.",
+   "console.error: Access to font at 'https://db.onlinewebfonts.com/t/413438edc16177b70627d108238ec05f.woff' from origin 'http://localhost:3100' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.",
+ ]
```

# Test source

```ts
  1  | import { type Page, test as base, expect } from "@playwright/test";
  2  | import { BASE } from "./env";
  3  | import { type TestUser, createUser, deleteUser } from "./db";
  4  | import { totp } from "./totp";
  5  | 
  6  | export { expect };
  7  | 
  8  | /** Signs in through the real pages: password, then (first time) the QR set-up and the 6-digit code. Returns the TOTP secret. */
  9  | export async function signInWithMfa(page: Page, user: TestUser, secret?: string) {
  10 |   await page.goto("/admin/login");
  11 |   await page.getByLabel("Email").fill(user.email);
  12 |   await page.getByLabel("Password").fill(user.password);
  13 |   await page.getByRole("button", { name: "Continue" }).click();
  14 |   await page.waitForURL("**/admin/mfa");
  15 |   if (!secret) {
  16 |     await page.getByRole("button", { name: "Set up authenticator" }).click();
  17 |     secret = (await page.locator("code.select-all").textContent())!.trim();
  18 |     await page.getByLabel(/6-digit code/).fill(totp(secret));
  19 |   } else {
  20 |     await page.getByLabel(/Code from/).fill(totp(secret));
  21 |   }
  22 |   await page.getByRole("button", { name: /Verify/ }).click();
  23 |   await page.waitForURL((u) => u.pathname === "/admin");
  24 |   return secret;
  25 | }
  26 | 
  27 | /** Opens a shadcn Select by its label and chooses an option by name. */
  28 | export async function choose(page: Page, label: string | RegExp, option: string) {
  29 |   await page.getByRole("combobox", { name: label }).click();
  30 |   await page.getByRole("option", { name: option, exact: true }).click();
  31 | }
  32 | 
  33 | /** Tests that use `page` start already signed in as an admin (one throwaway admin per run, MFA done). Specs that test sign-in
  34 |  *  itself import `test` from @playwright/test instead and make their own users. */
  35 | /** Browser console messages that are not bugs in the page: a failed request (a 404 image, a refused sign-in, a rate limit) is logged
  36 |  *  as an error by the browser, and several tests cause those on purpose. Anything else the page logs as an error is a real problem. */
  37 | const EXPECTED_CONSOLE = [/Failed to load resource/, /Refused to execute script from .*\/_vercel\/(speed-insights|insights)\/script\.js/]; // the second only happens locally, where Vercel serves no analytics script
  38 | 
  39 | /** Collects what a page reports as errors; the list is checked when the test ends. */
  40 | function watchConsole(page: Page) {
  41 |   const problems: string[] = [];
  42 |   page.on("console", (m) => { if (m.type() === "error" && !EXPECTED_CONSOLE.some((rx) => rx.test(m.text()))) problems.push(`console.error: ${m.text()}`); });
  43 |   page.on("pageerror", (e) => problems.push(`uncaught: ${e.message}`));
> 44 |   return () => expect(problems, ["The page reported errors:", ...problems].join("\n")).toEqual([]);
     |                                                                                        ^ Error: The page reported errors:
  45 | }
  46 | 
  47 | export const test = base.extend<{ admin: TestUser; visitor: Page; allowConsoleErrors: boolean; consoleGuard: void }, { session: { user: TestUser; state: Awaited<ReturnType<import("@playwright/test").BrowserContext["storageState"]>> } }>({
  48 |   session: [
  49 |     async ({ browser }, give) => {
  50 |       const user = await createUser();
  51 |       const context = await browser.newContext({ baseURL: BASE });
  52 |       const page = await context.newPage();
  53 |       await signInWithMfa(page, user);
  54 |       const state = await context.storageState();
  55 |       await context.close();
  56 |       await give({ user, state });
  57 |       await deleteUser(user.id);
  58 |     },
  59 |     { scope: "worker" },
  60 |   ],
  61 |   admin: async ({ session }, give) => give(session.user),
  62 |   // `test.use({ allowConsoleErrors: true })` turns the guard off for a file or group that breaks the page on purpose.
  63 |   allowConsoleErrors: [false, { option: true }],
  64 |   // Fails a test whose page logs an unexpected console error or throws an uncaught exception, so a hydration mismatch or a broken
  65 |   // handler cannot pass unnoticed behind assertions that only look at what is on screen.
  66 |   consoleGuard: [
  67 |     async ({ page, allowConsoleErrors }, give) => {
  68 |       const problems: string[] = [];
  69 |       page.on("console", (m) => { if (m.type() === "error" && !EXPECTED_CONSOLE.some((rx) => rx.test(m.text()))) problems.push(`console.error: ${m.text()}`); });
  70 |       page.on("pageerror", (e) => problems.push(`uncaught: ${e.message}`));
  71 |       await give();
  72 |       if (!allowConsoleErrors) expect(problems, ["The page reported errors:", ...problems].join("\n")).toEqual([]);
  73 |     },
  74 |     { auto: true },
  75 |   ],
  76 |   // A signed-out visitor on the same device settings as the project (desktop or phone), watched by the same guard.
  77 |   visitor: async ({ browser, contextOptions, viewport, isMobile, hasTouch, deviceScaleFactor, allowConsoleErrors }, give) => {
  78 |     const context = await browser.newContext({ ...contextOptions, baseURL: BASE, viewport, isMobile, hasTouch, deviceScaleFactor, storageState: { cookies: [], origins: [] } });
  79 |     const page = await context.newPage();
  80 |     const check = watchConsole(page);
  81 |     await give(page);
  82 |     await context.close();
  83 |     if (!allowConsoleErrors) check();
  84 |   },
  85 |   storageState: async ({ session }, give) => give(session.state),
  86 | });
  87 | 
```