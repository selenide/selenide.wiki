How to start?

Just put [selenide.jar](http://search.maven.org/remotecontent?filepath=com/codeborne/selenide/2.16/selenide-2.16.jar) to your project.

For Maven, Ivy, Gradle etc., users: add the following dependency to your project:
```xml
<dependency org="com.codeborne" name="selenide" revision="2.16"/>
```

Import the following methods:
```java
import static com.codeborne.selenide.Selenide.*;
import static com.codeborne.selenide.Condition.*;
```
And start writing UI Tests!
```java
@Test
public void userCanLoginByUsername() {
   open("/login");
   $(By.name("username")).setValue("johny");
   $("#submit").click();
   $(".success-message").shouldHave(text("Hello, Johny!"));
}
```

You can find some Selenide usages in the example project [Hangman](https://github.com/selenide-examples/hangman/blob/master/test/uitest/selenide/HangmanSpec.java).

There is also a separate project with examples of Selenide usages:
[selenide-examples] (https://github.com/selenide-examples)