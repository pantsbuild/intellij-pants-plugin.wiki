Welcome to the intellij-pants-plugin wiki!

IntelliJ 2016.3:

1. For large repos, git integration has severe performance impact. [Ticket and workaround here](https://youtrack.jetbrains.com/issue/IDEA-164904#comment=27-1771582)

2. If you previously have Gradle and Groovy plugins disabled, they are now REQUIRED to run Pants Tests. JetBrains shuffled a few components around internally, so some landed in those plugins.

3. 2016.3 uses the native Mac finder for path input. If you do not like this, there is a [workaround](http://stackoverflow.com/a/33878143). Details are [tracked upstream](https://youtrack.jetbrains.com/issue/IDEA-163885). 

4. Minor issue observed in 2016.3 new feature "Run Recent Tests" that [it does not show past Pants Tests](https://youtrack.jetbrains.com/issue/IDEA-164963).