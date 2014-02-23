# Releasing AstCreator to Maven Central

First, the procedure at https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide is the primary source.  An actual release comes down to:

~~~
mvn release:clean
mvn release:prepare
mvn release:perform
~~~

But!  This procedure is for full releases, not snapshots.  More notes to come.