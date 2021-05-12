
Most of Selenide method use _lazy loading_ mechanism. They don't even try to find a web element in a browser until it's really needed (meaning, you perform some action with this element).

### What is lazy loading?
For example,

```java
  SelenideElement button = $("#loginButton");
```

does not call webdriver at all. 

But if you call, say, method `click` or `sendKeys` on it, then it asks webdriver to find the element:
```java
  SelenideElement button = $("#loginButton");   // takes 0 ms, does nothing. 
  button.click();                               // takes N ms, find and clicks the element
```

Here is few more examples that only create a wrapper object _without retrieving a web element_:

```java
  $("table").$("tr").$("td");
  $$("tr").filter(".active").first();
  $(".btn", 3);
```

### Why is this important?

In Selenium webdriver, people sometimes try to verify the existence of a web element by calling `WebDriver.findElement()`:

```java
  WebElement button = driver.findElement(By.className(".error"));  // expect to throws an exception
```

If you also need to check for element existence, you need to use method `$.should(exist)` or `$.shouldBe(visible)`:
```java
  $(".error");  // Wrong: doesn't check anything
  $(".error").should(exist);  // checks that element exists in DOM (but may be hidden or visible)
  $(".error").shouldBe(visible); // checks that element exists in DOM and is visible
  $(".error").shouldNot(exist);  // checks that element is not found in DOM
  $(".error").shouldNotBe(visible);  // checks that element is not visible (the element may be either hidden or absent)
```