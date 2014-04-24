  [1200]: https://github.com/sbt/sbt/issues/1200
  [1201]: https://github.com/sbt/sbt/issues/1201
  [22551430]: http://stackoverflow.com/questions/22551430

This is a more detailed spec on [sbt#1200 shell should display all evicted libraries on start up][1200], which was inspired by [StackOverflow#22551430 In SBT 0.13, does scalaVersion still control the version of scala used for compile, run and test?][22551430] Meet Alice, a build user. She is using future version of sbt.

## User Story: Warn if scalaVersion is no longer effective

Alice specifies her `scalaVersion` to 2.10.2. She also wants to use Akka 2.3.0.

```scala
scalaVersion := "2.10.2"

libraryDependencies += "com.typesafe.akka" %% "akka-actor" % "2.3.0"
```

When the first time Alice runs `clean` and `compile` or `update`, sbt detects that `scalaVersion` specified by Alice is no longer in effect and displays a friendly warning:

```
[warn] scala version was updated by one of library dependencies:
[warn] - org.scala-lang:scala-library:2.10.2 -> 2.10.3
```

This warning should apply to any of the libraries from "org.scala-lang" organization including reflection libraries, XML libraries etc.

## User Story: Warn if direct dependencies include suspect binary incompatibilities of Java libs

Alice includes Apache commons-io 1.4 and 2.4 in a project:

```scala
id := "p1"

libraryDependencies ++= Seq(
  "commons-io" % "commons-io" % "2.4",
  "commons-io" % "commons-io" % "1.4"
)
```

When the first time Alice runs `clean` and `compile` or `update`, sbt detects that there's a potentially binary incompatible libraries in her project's direct dependencies, and displays a warning indicating that the source of the dependencies is her build:

```
[warn] There may be incompatibilities among your library dependencies.
[warn] Here are the libraries that were evicted:
[warn] - commons-io:commons-io:1.4 (parent: p1_2.10) -> 2.4
```

### Note

Parent info is available as "caller" in ivy resolution report:

```xml
			<revision name="1.4" evicted="latest-revision" evicted-reason="" downloaded="false" searched="false" conf="default(compile), default, compile, runtime, master" position="-1">
				<evicted-by rev="2.4"/>
				<caller organisation="p1" name="p1_2.10" conf="compile" rev="1.4" rev-constraint-default="1.4" rev-constraint-dynamic="1.4" callerrev="0.1-SNAPSHOT"/>
				<artifacts>
				</artifacts>
			</revision>
```

## User Story: Warn if transitive dependencies include suspect binary incompatibilities of Java libs

As the project is getting bigger, Alice decides to split it up into two parts.

```scala
lazy val util = (project in file("util")).
  settings(
    libraryDependencies += "commons-io" % "commons-io" % "1.4"
  )

lazy val app = (project in file("app")).
  settings(
    libraryDependencies += "commons-io" % "commons-io" % "2.4"
  ).
  dependsOn(util)
```

When the first time Alice runs `clean` and `compile` or `update` on `app` project, sbt detects that there's a potentially binary incompatible libraries in her project's dependencies graph, and displays a warning indicating that the source of the dependencies is her build:

```
[warn] There may be incompatibilities among your library dependencies.
[warn] Here are the libraries that were evicted:
[warn] - commons-io:commons-io:1.4 (parent: util_2.10) -> 2.4
```

### Note

Ivy resolution report includes the parent's name:

```xml
			<revision name="1.4" evicted="latest-revision" evicted-reason="" downloaded="false" searched="false" conf="default(compile)" position="-1">
				<evicted-by rev="2.4"/>
				<caller organisation="util" name="util_2.10" conf="compile" rev="1.4" rev-constraint-default="1.4" rev-constraint-dynamic="1.4" callerrev="0.1-SNAPSHOT"/>
				<artifacts>
				</artifacts>
			</revision>
```
