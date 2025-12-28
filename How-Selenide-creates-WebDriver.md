Selenide is basically a wrapper for Selenium WebDriver. This means that you can use all WebDriver methods in case you feel like some functionality is missing in Selenide.

## Getting WebDriver
Step 1:
`import static com.codeborne.selenide.WebDriverRunner.getWebDriver`

Step 2:
Use method `getWebDriver` anywhere you need, e.g.:
```java
getWebDriver().findElement(By.id("username"))
```

## Browsers
By default Selenide uses Chrome web browser. Also Selenide takes care of downloading browser drivers binaries(chrome\geckodriver and etc).

You can easily run Selenide with another browser by passing "browser" parameter when running tests:
```java
java -Dselenide.browser=chrome -classpath junit-rt.jar... org.junit.Runner...
```

The following values are supported (see actual values in [Selenide sources](https://github.com/selenide/selenide/blob/master/src/main/java/com/codeborne/selenide/Browsers.java)):

* `chrome` (default)
* `firefox`
* `edge`
* `ie`
* `safari`

The following headless browsers are also supported with a little additional setup:
* HtmlUnit
  1. add a dependency `implementation 'org.seleniumhq.selenium:htmlunit-driver:4.5.0'`
  2. Use full class name as a "browser": `System.setProperty("selenide.browser", "org.openqa.selenium.htmlunit.HtmlUnitDriver");`

* PhantomJS
  1. add a dependency `implementation 'com.codeborne:phantomjsdriver:1.5.0'`
  2. Use full class name as a "browser": `System.setProperty("selenide.browser", "org.openqa.selenium.phantomjs.PhantomJSDriver");`


## How to run Selenide with another browser
To run Selenide with any other web browser driver, just pass the name of its class to the "browser" parameter:
```
java -Dselenide.browser=org.openqa.selenium.firefox.FirefoxDriver
```

Another option is to directly tell Selenide to use your desired WebDriver instance:
```
WebDriverRunner.setWebDriver(myWebDriver).
```
In case Selenide is not responsible for handling WebDriver lifecycle, you should close and quit it manually.


## How to customize WebDriver 
You can pass Selenide the name of the factory class that creates a WebDriver instance according to your needs:
```
java -Dselenide.browser=com.mycompany.CustomWebDriverFactory
```

This factory should implement interface `com.codeborne.selenide.webdriver.DriverFactory` and override one of its protected methods (`create`, `createDriverService`, `createCapabilities`, `setupPreferences`, `setupDownloadsFolder` etc.). 
It's probably a good idea to override one of Selenide's built-in classes like `ChromeDriverFactory`, `FirefoxDriverFactory` etc.

For example:
```java
  public static class CustomWebDriverFactory extends ChromeDriverFactory {
    @Override
    @CheckReturnValue
    @Nonnull
    protected List<String> createChromeArguments(Config config, Browser browser) {
      return asList("--proxy-bypass-list=<-loopback>", "--no-sandbox", "--disable-3d-apis");
    }
  }
```

See [Selenide tests](https://github.com/selenide/selenide/blob/master/statics/src/test/java/integration/ChromeProfileByFactoryTest.java) for an example. 


## [OLD] How to run Selenide with a custom profile
This is an older way for customizing the WebDriver. 

You can pass Selenide a name of "WebDriver provider" class that creates WebDriver instance by your needs:
```
java -Dselenide.browser=com.mycompany.CustomWebDriverProvider
```

This factory should implement interface WebDriverProvider with method createDriver:
```java
  public static class CustomWebDriverProvider implements WebDriverProvider {
    @Override
    public WebDriver createDriver(DesiredCapabilities capabilities) {
       FirefoxProfile profile = new FirefoxProfile(new File("/home/test/MozzillaProf/"));
       FirefoxOptions firefoxOptions = new FirefoxOptions()
         .setProfile(profile)
         .setAcceptInsecureCerts(true)
         .addPreference("general.useragent.override", "some UA string")
         .merge(capabilities);

       return new FirefoxDriver(firefoxOptions);
    }
  }
```
*Note:* Line `.merge(capabilities);` is extremely important. It transfers base capabilities and passes them to the custom driver instance.