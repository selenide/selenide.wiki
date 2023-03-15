When you want wait two elements : A or B
How to do it ?

$("A").shouldBe(
                new CustomMatch("test",
                        (webElement) -> webElement.isDisplayed() || $(B).isDisplayed()));
