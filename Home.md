# How to build project

1. clone git repo
2. cd to project directory
3. run "mvn install"

# How to run application
1. cd to directory containing artifact:

cd crawler/target

ls

crawler-1.0-SNAPSHOT.jar

2. Create application configuration file e.g.

cat crawler.properties

crawler.start-url=http://alvinalexander.com/blog/post/java/java-how-read-from-url-string-text

crawler.thread-count=10

crawler.search-depth=2

crawler.top-limit=100

You can find configuration example under src/main/resources/crawler.properties

3. Run command
java -jar crawler-1.0-SNAPSHOT.jar crawler.properties

Application will print output to stdout

4. Application uses two libraries: jsoup and loj4j, they are copied by maven into dependent-jars/ directory, this directory is added to classpath in manifest file of crawler.jar. So java locates them automatically when you run the above java command. However it could be an issue when e.g. crawler.jar is copied into another place without dependent-jars. But this is mostly a deployment issue.