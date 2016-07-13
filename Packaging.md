Target: JDK7
Junit : 4

In an appropriate project directory, expand:
marsrovers.zip

  * marsrovers/src – contains all Java code
  * marsrovers/test – contains the JUnit tests
  * marsrovers/ext – external libraries (only junit for compiling the tests).

An ant build.xml is included with following targets:
  * compile – compile the main project
  * compile.test – compile the junit tests
  * dist – creates the distribution
    * generates dist/lib/MarsRover.jar
  * run – runs the main example
  * test – runs the junit test suite
    * assumes that ant is setup and configured for ant-junit.jar.
    * It does use the ext/lib/junit-4.10.jar which is included
  * Drops the build and dist directories