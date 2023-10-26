To create a custom collection condition, you need to inherit class `com.codeborne.selenide.CollectionCondition`.

```java
class AllTextsStartingWith extends WebElementsCondition {
  @Nonnull
  @CheckReturnValue
  @Override
  public CheckResult check(Driver driver, List<WebElement> elements) {
    Object actualValue = // TODO Your logic here;
    boolean passed = // TODO Your logic here;
    return new CheckResult(passed, actualValue);
  }

  @Override
  public String errorMessage() {
    return "Texts not starting with prefix " + prefix; // TODO your message here
  }
}
```

Find an up-to-date example in Selenide tests:
https://github.com/selenide/selenide/blob/main/src/test/java/integration/collections/CustomCollectionConditionTest.java#L49