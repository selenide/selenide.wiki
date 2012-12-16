How to start?

Just put [selenide.jar](http://search.maven.org/remotecontent?filepath=com/codeborne/selenide/1.8/selenide-1.8.jar) to your project.

For Maven, Ivy, Gradle etc., users: add the following dependency to your project:

    <dependency org="com.codeborne" name="selenide" revision="1.8"/>

Import the following methods and let's start!

    import static com.codeborne.selenide.Navigation.*
    import static com.codeborne.selenide.DOM.*

And start writing UI Tests!

    @Test
    public void userCanLoginByUsername() {
      open("/login");
      $(By.name("user.name")).setValue("johny");
      $("#submit").click();
      waitUntil("#username", hasText("Hello, Johny!"));
    }

You can find some Selenide usages in the example project [Hangman](https://github.com/asolntsev/hangman/blob/master/selenide_1_8/test/ee/uitest/HangmanSpec.java).