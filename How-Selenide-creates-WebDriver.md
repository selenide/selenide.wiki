Selenide is basically a wrapper for Selenium WebDriver. This means that you can use all WebDriver methods in case if you feel some functionality missing in Selenide.

## How to get WebDriver
Step 1:
`import static com.codeborne.selenide.WebDriverRunner.getWebDriver`

Step 2:
Use method `getWebDriver` everywhere you need, e.g.:
```java
getWebDriver().findElement(By.id("username"))
```

## Which browser Selenide uses
By default Selenide uses Chrome web browser. Also Selenide takes care of downloading browser drivers binaries(chrome\geckodriver and etc).

You can easy run Selenide with another browser by passing "browser" parameter when running tests:
```java
java -Dselenide.browser=chrome -classpath junit-rt.jar... org.junit.Runner...
```

The following values are supported (see actual values in [Selenide sources](https://github.com/selenide/selenide/blob/master/src/main/java/com/codeborne/selenide/Browsers.java)):

* `chrome` (default)
* `firefox`
* `edge`
* `ie`
* `opera`
* `safari`
* `legacy_firefox` (old Firefox versions lower than 47)

The following headless browsers are also supported with a little additional setup:
* HtmlUnit
  1. add a dependency `implementation 'org.seleniumhq.selenium:htmlunit-driver:2.50.0'`
  2. Use full class name as a "browser": `System.setProperty("selenide.browser", "org.openqa.selenium.htmlunit.HtmlUnitDriver");`

* PhantomJS
  1. add a dependency `implementation 'com.codeborne:phantomjsdriver:1.4.4'`
  2. Use full class name as a "browser": `System.setProperty("selenide.browser", "org.openqa.selenium.phantomjs.PhantomJSDriver");`


## How to run Selenide with another browser
To run Selenide with any other web browser driver, just pass name of it's class to "browser" parameter:
```
java -Dselenide.browser=org.openqa.selenium.firefox.FirefoxDriver
```

Another option is to directly say Selenide use your desired WebDriver instance:
```
WebDriverRunner.setWebDriver(myWebDriver).
```
In this case Selenide is not responsible for handling webdriver lifecycle and you should close and quit it manually.


## How to customize webdriver 
You can pass Selenide a name of factory class that creates WebDriver instance by your needs:
```
java -Dselenide.browser=com.mycompany.CustomWebDriverFactory
```

This factory should implement interface `com.codeborne.selenide.webdriver.DriverFactory` and override one of its protected methods (`create`, `createDriverService`, `createCapabilities`, `setupPreferences`, `setupDownloadsFolder` etc.). 
It's probably a good idea to override one of Selenide built-in classes like `ChromeDriverFactory`, `FirefoxDriverFactory` etc.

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

See [Selenide tests](https://github.com/selenide/selenide/blob/master/statics/src/test/java/integration/ChromeProfileByFactoryTest.java) for example. 


## [OLD] How to run Selenide with custom profile
This is an older way for customizing the webdriver. 

You can pass Selenide a name of "webdriver provider" class that creates WebDriver instance by your needs:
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
*Note:* Line `.merge(capabilities);` is extremely important. It transfers base capabilities and pass it to custom driver instance.