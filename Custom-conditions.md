# List of custom conditions, created by Selenide community

* [Moving](#moving)
* [Child](#child)
* [ValueInAttribute](#valueInAttribute)
* [TextOfLength](#textOfLength)

## Moving

**Author:** Andrejs Kalnačs [@andrejska](https://github.com/andrejska) 

**Description:** Checks that element is moving

**Note:** Element should implement `Locatable`

**Sample:** `$("#loginLink").should(moveAround(300))`

**Code:**

```java
public static Condition moveAround(int movePeriod) {
  return new Condition("moveAround") {
    @Override
    public CheckResult check(Driver driver, WebElement element) {
      if (!(element instanceof Locatable)) {
        throw new RuntimeException("Provided WebElement is not Locatable, cannot understand if it moving or not");
      }
      Point initialLocation = ((Locatable) element).getCoordinates().inViewPort();
      Selenide.sleep(movePeriod);
      Point finalLocation = ((Locatable) element).getCoordinates().inViewPort();
      return new CheckResult(!initialLocation.equals(finalLocation), null);
    }
  };
}
```

## Child

**Author:** Olivier Grech [@olivier-grech](https://github.com/olivier-grech) 

**Description:** Check condition on child 

**Sample:** `$$("#multirowTable tr").filterBy(child("td:nth-child(2)", text("Norris")));`

**Code:**

```java
  public static Condition child(final String childCssSelector, final Condition condition) {
    return new Condition("child " + childCssSelector + " with " + condition.getName()) {
      @Nonnull
      @Override
      public CheckResult check(Driver driver, WebElement element) {
        WebElement child = element.findElement(By.cssSelector(childCssSelector));
        return condition.check(driver, child);
      }
    };
  }
```

## ValueInAttribute

**Author:** Ostap Oleksyn [@ostap-oleksyn](https://github.com/ostap-oleksyn) 

**Description:** Check if element attribute contains given value. **Case sensitive**

**Note:** You can also give a name such as `attributeContains` for better readability.

**Sample:** `$("#task").shouldHave(valueInAttribute("class", "done"));`

**Code:**

```java
public static Condition valueInAttribute(String attributeName, String value) {
  return new Condition(String.format("value '%s' in attribute '%s'", value, attributeName)) {
    @Override
    public CheckResult check(Driver driver, WebElement element) {
      String attributeValue = getAttributeValue(element, attributeName);
      return new CheckResult(attributeValue.contains(value), attributeValue);
    }
  };
}
```

## TextOfLength

**Author:** Andrei Solntsev [@asolntsev](https://github.com/asolntsev) 

**Description:** Check input text lenght

**Sample:** `$("#random-username").shouldHave(new TextOfLength(42));`

**Code:**

```java
private static class TextOfLength extends Condition {
  private final int expectedLength;

  public TextOfLength(int expectedLength) {
    super("text if length " + expectedLength);
    this.expectedLength = expectedLength;
  }

  @Override 
  public CheckResult check(Driver driver, WebElement webElement) {
    String text = webElement.getText();
    return new CheckResult(text.length() == expectedLength, text);
  }
}
```