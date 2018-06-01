# List of community created conditions

* [[Moving|Moving]]
* [Moving](#moving)

## Moving
**Description:** Checks that element is moving

**Note:** Element should implement {@link Locatable}

**Sample:** `$("#loginLink").should(moveAround(300))`

**Code:**
```
public static Condition moveAround(int movePeriod) {
  return new Condition("moveAround") {
    @Override
    public boolean apply(WebElement element) {
      if (!(element instanceof Locatable)) {
        throw new RuntimeException("Provided WebElement is not Locatable, cannot understand if it moving or not");
      }
      Point initialLocation = ((Locatable) element).getCoordinates().inViewPort();
      Selenide.sleep(movePeriod);
      Point finalLocation = ((Locatable) element).getCoordinates().inViewPort();
      return !initialLocation.equals(finalLocation);
    }
  };
}
```