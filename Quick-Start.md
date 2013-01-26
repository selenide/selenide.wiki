How to start?

Just put [selenide.jar](http://search.maven.org/remotecontent?filepath=com/codeborne/selenide/1.9/selenide-1.9.jar) to your project.

For Maven, Ivy, Gradle etc., users: add the following dependency to your project:

    <dependency org="com.codeborne" name="selenide" revision="1.9"/>

Import the following methods:

    import static com.codeborne.selenide.Navigation.*
    import static com.codeborne.selenide.DOM.*

And start writing UI Tests!

    @Test
    public void userCanLoginByUsername() {
      open("/login");
      $(By.name("user.name")).setValue("johny");
      $("#submit").click();
      $(".username").shouldHave(text("Hello, Johny!"));
    }

You can find some Selenide usages in the example project [Hangman](https://github.com/asolntsev/hangman/blob/master/selenide/test/ee/uitest/HangmanSpec.java).

There is also a separate project with examples of Selenide usages:
[selenide_examples] (https://github.com/codeborne/selenide_examples)