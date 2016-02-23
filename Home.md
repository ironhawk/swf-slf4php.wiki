# IMPORTANT NOTE!
**This documentation section is under development...** I will add more and more topics in the near future

# Basic usage

For **Basic usage** please refer to the README file in the project root folder!

# Table of contents

Here on the Wiki you can read about the following topics in more detail:
%TOC% here...

# Feature summary

   * Implements psr/log interface
   * We have Loggers and Appenders (output channel) - a Logger has logLevel AND can be configured to use multiple Appenders at the same time
   * **lf4php** has `MonologProxyAppender` out of the box so you can use [Monolog](https://github.com/Seldaek/monolog) as an implementation right now
   * Builder based architecture - for building up configuration easily
   * All config builder classes support JSON format so you can define your config in JSON files quickly
   * You can configure your Loggers on a namespace (aka package) basis which allows you to use different log levels / output channels (Appenders) at different packages (just like we regularly do in Java!)
   * If you are not configuring up logging then `LoggerFactory` will default to returning 'no operation' Loggers - you can configure logging later any time!
   * You can extend the framework to be able to work with other logging implementations as well. All you need to do is to create the appropriate Appender which acts as a "connector" to your favorite logging implementation.

