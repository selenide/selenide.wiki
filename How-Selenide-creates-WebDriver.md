Selenide is basically a wrapper for Selenium WebDriver. This means that you can use all WebDriver methods in case if you feel some functionality missing in Selenide.

## How to get WebDriver
Step 1:

`import static com.codeborne.selenide.WebDriverRunner.getWebDriver`

Step 2:
Use method `getWebDriver` everywhere you need, e.g.:
```
getWebDriver().findElement(By.id("username"))
```


## Which browser Selenide uses
todo

## How to run Selenide with custom profile
todo