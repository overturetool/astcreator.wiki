## Snapshot releases to oss.sonatype.org

* You need a login to access oss.sonatype.org; get it from their jira tracker
* Then you need to setup your settings.xml correctly, with those login details
* Then it's just a matter of doing `mvn deploy`

## Releasing to Maven Central

First, the procedure at https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide is the primary source.  An actual release comes down to:

~~~
mvn release:clean
mvn release:prepare
mvn release:perform
~~~
