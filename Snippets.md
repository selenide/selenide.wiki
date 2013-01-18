### Follow a link:
    followLink(By.id("submit"));

### Wait for an event
    $(".username").shouldHave(text("John"));

Yes, all "should"- methods automatically wait until web element appears and gets given property (text in this example). Timeout is 4 seconds by default.

### Wait for an event with a timeout (longer than default):
    waitUntil("#username", hasText("Hello, Johny!"), 8000);
Note that you need "waitUntil" methods in rare specific cases - when you definitely know that this is a long-lasting query, and event is designed to happen after a pause (longer than default 4 seconds).

### Get list of matched elements
    $$("#paymentScheduleTable tr")

### Get element by index
    $("#paymentScheduleTable tr", 5)

### Clear browser cache
    clearBrowserCache();

### Hamcrest-style checks
    assertThat($("#insuranceDetailsHeader").getText(), equalTo("Страховые полисы"));
    assertThat($$("#paymentScheduleTable tr").size(), equalTo(7));


# Concise API
Here we will provide some examples how Selenide can be used to write short and expressive UI tests.

### Example 1: Checking the page title
LONG way:

    assertEquals("EPP", getElement(By.tagName("title")).getText());

SHORTER way:

    assertElement(By.tagName("title"), hasText("EPP"));

CONCISE way:

    assertEquals("EPP", title());

### Example 2: Checking the number of elements
LONG way:

    assertEquals(2, getElements(By.className("item")).size());

CONCISE way:

    assertEquals(2, $$(".item").size());

### Example 3: Finding elements inside parent
LONG way:

    assertThat( getElement(By.id("documentsTable")).findElement( By.tagName("tbody")).findElements( By.tagName("tr")).size(), equalTo(4));

CONCISE way:

    assertThat($$("#documentsTable tbody tr").size(), equalTo(4));
