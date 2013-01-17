This page brings an overview of how Selenide API is simpler and concise than Selenium WebDriver API.

# Keynote
Remember, this doesn't mean that Selenium WebDriver is "bad" - it just has lower-level API which is suitable for wider range of tasks. Selenide API is higher-level, but it was designed specifically for UI- and Acceptance testing. 

So, let's compare how to do primitive actions with both libraries.

# 1. Create a browser
### Selenium WebDriver:
    DesiredCapabilities desiredCapabilities = DesiredCapabilities.htmlUnit();
    desiredCapabilities.setCapability(HtmlUnitDriver.INVALIDSELECTIONERROR, true);
    desiredCapabilities.setCapability(HtmlUnitDriver.INVALIDXPATHERROR, false);
    desiredCapabilities.setJavascriptEnabled(true);
    WebDriver driver = new HtmlUnitDriver(desiredCapabilities);

### Selenide:
    open("/my-application/login"); // Assuming that 
    // And run java with -Dbrowser=htmlunit (or "chome" or "ie", default value is "firefox")

# 2. Shutdown a browser
### Selenium WebDriver:
    driver.close();
### Selenide:
    // Do not care! Selenide closes the browser automatically.

# 3. Take a screenshot
### Selenium WebDriver:
    driver.close();
### Selenide:
    // Do not care! Selenide closes the browser automatically.
