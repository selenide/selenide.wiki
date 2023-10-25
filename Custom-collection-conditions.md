To create a custom collection condition, you need to inherit class `com.codeborne.selenide.CollectionCondition`.

```java
class AllTextsStartingWith extends CollectionCondition {
  @Nonnull
  @CheckReturnValue
  public CheckResult check(Driver driver, List<WebElement> elements) {
    Object actualValue = // TODO Your logic here;
    boolean passed = // TODO Your logic here;
    return new CheckResult(passed, actualValue);
  }

  @Override
  public void fail(CollectionSource collection, CheckResult lastCheckResult, @Nullable Exception cause, long timeoutMs) {
    throw new AssertionError("TODO", lastCheckResult.getActualValue(), collection, explanation);
  }
}
```

Find an up-to-date example in Selenide tests:
https://github.com/selenide/selenide/blob/main/src/test/java/integration/collections/CustomCollectionConditionTest.java#L49