Back to [home](https://github.com/Technolords/library-log4j2-elasticsearch/wiki) or [research](Research)

# Research: of Appender

#### Index
- [Introduction](Research-of-Appender#introduction)
- [Research](Research-of-Appender#research)

## Introduction

See also:
- https://stackoverflow.com/questions/24205093/how-to-create-a-custom-appender-in-log4j2
- http://logging.apache.org/log4j/2.x/log4j-core/apidocs/index.html

## Research

A snippet from the article states:

> When you annotate your custom Appender class with @Plugin(name="MyCustomAppender", ...., the plugin name becomes the configuration element name, so a configuration with your custom appender would then look like this:

```xml
<Configuration packages="com.yourcompany.yourcustomappenderpackage">
  <Appenders>
    <MyCustomAppender name="ABC" otherAttribute="...">
    ...
  </Appenders>
  <Loggers><Root><AppenderRef ref="ABC" /></Root></Loggers>
</Configuration>
```