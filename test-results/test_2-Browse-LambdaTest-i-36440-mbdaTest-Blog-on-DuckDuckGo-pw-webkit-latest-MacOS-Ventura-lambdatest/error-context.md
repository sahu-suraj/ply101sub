# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: test_2.spec.js >> Browse LambdaTest in different search engines >> Search LambdaTest Blog on DuckDuckGo
- Location: tests\test_2.spec.js:5:3

# Error details

```
Error: browserType.connect: WebSocket error: wss://cdp.lambdatest.com/playwright 400 Bad Request
{"status":400,"value":{"message":"LT01KV0QRG7EA5YEB7S2F1M7A1M1-798B9D586-RXXDP-US-EAST-1: WebKit on Playwright v1.58+ is not supported on macOS Ventura or earlier. Please upgrade to macOS Sonoma or later, or use Playwright v1.57.x."}}

Call log:
  - <ws connecting> wss://cdp.lambdatest.com/playwright
  - <ws unexpected response> wss://cdp.lambdatest.com/playwright 400 Bad Request
{"status":400,"value":{"message":"LT01KV0QRG7EA5YEB7S2F1M7A1M1-798B9D586-RXXDP-US-EAST-1: WebKit on Playwright v1.58+ is not supported on macOS Ventura or earlier. Please upgrade to macOS Sonoma or later, or use Playwright v1.57.x."}}
  - <ws error> wss://cdp.lambdatest.com/playwright error WebSocket was closed before the connection was established
  - <ws connect error> wss://cdp.lambdatest.com/playwright WebSocket was closed before the connection was established
  - <ws disconnected> wss://cdp.lambdatest.com/playwright code=1006 reason=

```

# Test source

```ts
  1   | /**
  2   |  * Add the file in your test suite to run tests on LambdaTest.
  3   |  * Import `test` object from this file in the tests.
  4   |  */
  5   | const base = require('@playwright/test')
  6   | const path = require('path')
  7   | const { chromium, _android } = require('playwright')
  8   | const cp = require('child_process');
  9   | const playwrightClientVersion = cp.execSync('npx playwright --version').toString().trim().split(' ')[1];
  10  | 
  11  | if (process.env.executeOn !== "local"){
  12  | 
  13  | // LambdaTest capabilities
  14  | const capabilities = {
  15  |   'browserName': 'Chrome', // Browsers allowed: `Chrome`, `MicrosoftEdge`, `pw-chromium`, `pw-firefox` and `pw-webkit`
  16  |   'browserVersion': 'latest',
  17  |   'LT:Options': {
  18  |     'platform': 'Windows 10',
  19  |     'build': 'Playwright JS Build',
  20  |     'name': 'Playwright Test',
  21  |     'user': 'surajsahu124',
  22  |     'accessKey': 'JYvphyRIMkzZI44wLeVZB3PHOSKcP7oqdkFYSQccX8YLShY6vx',
  23  |     'network': true,
  24  |     'video': true,
  25  |     'console': true,
  26  |     'tunnel': false, // Add tunnel configuration if testing locally hosted webpage
  27  |     'tunnelName': '', // Optional
  28  |     'geoLocation': '', // country code can be fetched from https://www.lambdatest.com/capabilities-generator/
  29  |     'playwrightClientVersion': playwrightClientVersion
  30  |   }
  31  | }
  32  | 
  33  | // Patching the capabilities dynamically according to the project name.
  34  | const modifyCapabilities = (configName, testName) => {
  35  |   let config = configName.split('@lambdatest')[0]
  36  | 
  37  |   // Check if its an android test or a desktop test
  38  |   if (configName.match(/android/)) {
  39  |     let [deviceName, platformVersion, platform] = config.split(':')
  40  |     capabilities['LT:Options']['deviceName'] = deviceName
  41  |     capabilities['LT:Options']['platformVersion'] = platformVersion
  42  |     capabilities['LT:Options']['platformName'] = platform
  43  |     capabilities['LT:Options']['name'] = testName
  44  |     capabilities['LT:Options']['build'] = 'Playwright JS Android Build'
  45  |     capabilities['LT:Options']['isRealMobile'] = true
  46  | 
  47  |     delete capabilities.browserName;
  48  |     delete capabilities.browserVersion;
  49  |   } else {
  50  |     // Desktop test
  51  |     let [browserName, browserVersion, platform] = config.split(':')
  52  |     capabilities.browserName = browserName ? browserName : capabilities.browserName
  53  |     capabilities.browserVersion = browserVersion ? browserVersion : capabilities.browserVersion
  54  |     capabilities['LT:Options']['platform'] = platform ? platform : capabilities['LT:Options']['platform']
  55  |     capabilities['LT:Options']['name'] = testName
  56  |   }
  57  | }
  58  | 
  59  | exports.test = base.test.extend({
  60  |   page: async ({ page, playwright }, use, testInfo) => {
  61  |     // Configure LambdaTest platform for cross-browser testing
  62  |     let fileName = testInfo.file.split(path.sep).pop()
  63  |     if (testInfo.project.name.match(/lambdatest/)) {
  64  |       modifyCapabilities(testInfo.project.name, `${testInfo.title} - ${fileName}`)
  65  |       let device, context, browser, ltPage;
  66  | 
  67  |       // Check if its a desktop or an android test
  68  |       if (testInfo.project.name.match(/android/)) {
  69  |         // Android test
  70  |         device = await _android.connect(`wss://cdp.lambdatest.com/playwright?capabilities=${encodeURIComponent(JSON.stringify(capabilities))}`);
  71  |         await device.shell("am force-stop com.android.chrome");
  72  |     
  73  |         context = await device.launchBrowser();
  74  |         ltPage = await context.newPage(testInfo.project.use);
  75  |       } else {
  76  |         // Desktop test
> 77  |         browser = await chromium.connect(`wss://cdp.lambdatest.com/playwright?capabilities=${encodeURIComponent(JSON.stringify(capabilities))}`)
      |                                  ^ Error: browserType.connect: WebSocket error: wss://cdp.lambdatest.com/playwright 400 Bad Request
  78  |         ltPage = await browser.newPage(testInfo.project.use)
  79  |       }
  80  | 
  81  |       await use(ltPage)
  82  | 
  83  |       const testStatus = {
  84  |         action: 'setTestStatus',
  85  |         arguments: {
  86  |           status: testInfo.status,
  87  |           remark: testInfo.error?.stack || testInfo.error?.message,
  88  |         }
  89  |       }
  90  |       await ltPage.evaluate(() => {},
  91  |         `lambdatest_action: ${JSON.stringify(testStatus)}`)
  92  | 
  93  |       await ltPage.close()
  94  |       await context?.close();
  95  |       await browser?.close()
  96  |       await device?.close();
  97  |     } else {
  98  |       // Run tests in local in case of local config provided
  99  |       await use(page)
  100 |     }
  101 |   },
  102 |   beforeEach: [
  103 |     async ({ page }, use) => {
  104 |       await page
  105 |         .context()
  106 |         .tracing.start({ screenshots: true, snapshots: true, sources: true });
  107 |       await use();
  108 |     },
  109 |     { auto: true },
  110 |   ],
  111 | 
  112 |   afterEach: [
  113 |     async ({ page }, use, testInfo) => {
  114 |       await use();
  115 |       if (testInfo.status == "failed") {
  116 |         await page
  117 |           .context()
  118 |           .tracing.stop({ path: `${testInfo.outputDir}/trace.zip` });
  119 |         await page.screenshot({ path: `${testInfo.outputDir}/screenshot.png` });
  120 |         await testInfo.attach("screenshot", {
  121 |           path: `${testInfo.outputDir}/screenshot.png`,
  122 |           contentType: "image/png",
  123 |         });
  124 |         await testInfo.attach("trace", {
  125 |           path: `${testInfo.outputDir}/trace.zip`,
  126 |           contentType: "application/zip",
  127 |         });
  128 |       }
  129 |     },
  130 |     { auto: true },
  131 |   ],
  132 | });
  133 | }else {
  134 |   // Fallback to local if `executeOn` is not set to `lambdatest`
  135 |   exports.test = base.test.extend({
  136 |     page: async ({ page }, use) => {
  137 |       await use(page); // Running locally
  138 |     }
  139 |   });
  140 | }
```