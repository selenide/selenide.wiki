Some of Selenide methods are marked as "**not recommended**".

Here is an explanation why.

### The good
We assume a proper UI test should 
1. emulate user actions (open a browser, type text, click elements)
2. check an expected outcome. 

The check should be in form of "should*" methods:
* `$("h1").shouldBe(visible)`
* `$(".btn").shouldBe(enabled)`
* `$(".error").shouldNot(exist)`

As a bonus, these methods have built-in "waiting" mechanism, thus making your test stable. 

### The bad
We believe there should not be IFs in tests. 
Instead of IF in test, you should write two tests: one for "true" case and the other for "false" case. 

### The "not recommended"
That's why we think it's a bad idea to use `is*`, `get*` or `size()` methods in tests. 
Such methods 
* Don't wait for anything - may cause flaky tests
* Can be used for IFs - a bad idea
* Can be used for custom assertions. 
  * while it might be possible, it's probably a bad idea because it
    * doesn't wait for anything
    * doesn't take screenshots automatically etc.
  * we recommend using `$.shouldBe(anyCustomCondition)` instead of `assertEquals("foo", $.getBar())`. 
  * we recommend using `$$.shouldHave(size(n))` instead of `assertEquals(n, $$.size())`.


Still, we are open for discussions. :) 
You can share your opinions and influence Selenide design!