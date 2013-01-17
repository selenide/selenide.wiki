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
    open("/my-application/login");
    // And run tests with option -Dbrowser=htmlunit (or "chome" or "ie", default value is "firefox")

# 2. Shutdown a browser
### Selenium WebDriver:
    driver.close();
### Selenide:
    // Do not care! Selenide closes the browser automatically.

# 3. Take a screenshot
### Selenium WebDriver:
    if (driver instanceof TakesScreenshot) {
      File scrFile = ((TakesScreenshot) webdriver).getScreenshotAs(OutputType.FILE);
      File targetFile = new File("c:\temp\" + fileName + ".png");
      FileUtils.copyFile(scrFile, targetFile);
    }

### Selenide:
    takeScreenShot("my-test-case");

For JUnit users it's even more simpler:

    public class MyTest {
      @Rule // automatically takes screenshot of every failed test
      public ScreenShooter makeScreenshotOnFailure = ScreenShooter.failedTests();
    }


# 4. Find element by id
### Selenium WebDriver:
    WebElement customer = driver.findElement(By.id("customerContainer"));

### Selenide:
    WebElement customer = $("#customerContainer"); 
or a longer conservative option:

    WebElement customer = $(By.id("customerContainer"));

# 5. Find element by text
### Selenium WebDriver:
   No way (except XPath)

### Selenide:
    WebElement customer = $(byText("Customer profile")); 

# 6. Assert that element has a correct text
### Selenium WebDriver:
    assertEquals("Customer profile", driver.findElement(By.id("customerContainer")).getText());

### Selenide:
    $("#customerContainer").shouldHave(text("Customer profile"));

# 7. Assert that element has a correct CSS class
### Selenium WebDriver:
    assertTrue(driver.findElement(By.id("customerContainer")).getAttribute("class").indexOf("errorField") > -1);

### Selenide:
    $("#customerContainer").shouldHave(cssClass("errorField"));

# 8. Assert that element text matches a regular expression
### Selenium WebDriver:
    WebElement element = driver.findElement(By.id("customerContainer"));
    assertTrue(Pattern.compile(".*profile.*", DOTALL).matcher(element.getText()).matches());

### Selenide:
    $("#customerContainer").should(matchText("profile"));

# 9. Assert that element does not exist
### Selenium WebDriver:
    try {
      WebElement element = driver.findElement(By.id("customerContainer"));
      fail("Element should not exist: " + element);
    }
    catch (WebDriverException itsOk) {}

### Selenide:
    $("#customerContainer").shouldNot(exist);

# 10. Click "Ok" in alert dialog
### Selenium WebDriver:
    try {
      Alert alert = checkAlertMessage(expectedConfirmationText);
      alert.accept();
    } catch (UnsupportedOperationException alertIsNotSupportedInHtmlUnit) {
      return;
    }
    Thread.sleep(200); // sometimes it will fail

### Selenide:
    confirm("Are you sure to delete your profile?");

or
    dismiss("Are you sure to delete your profile?");

# 11. Ajax support (waiting for some event)
### Selenium WebDriver:
    try {
      Alert alert = checkAlertMessage(expectedConfirmationText);
      alert.accept();
    } catch (UnsupportedOperationException alertIsNotSupportedInHtmlUnit) {
      return;
    }
    Thread.sleep(200); // sometimes it will fail

### Selenide:
    confirm("Are you sure to delete your profile?");

or
    dismiss("Are you sure to delete your profile?");
