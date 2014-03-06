This document details the desired workflow/use cases of the sbt project natures feature.   This is a loosely specified, poorly defined set of "stories" (or terminal outputs) that we hope show our goal towards improving the consumption and definition of plugins within the sbt ecosystem.


## Story:  User adds pgp plugin to the build.

User opens `project/plugins.sbt` and adds the line:

```scala
// Was here before.
addSbtPlugin("com.typesafe.play" % "sbt-plugin" % "2.3.0")

addSbtPlugin("com.typesafe.sbt" % "sbt-pgp" % "1.0")
```

The user's `build.sbt` file is unchanged.    The pgp plugin's required natures should be detected on any default/play projects and added to these projects automatically.

## Story: User wants to aggregate tasks on a project, but not have that project actually have any behavior.

User takes his existing `build.sbt` file:

```scala
val lib = project

val web = project.addPlugins(Web, PlayPlugin).dependsOn(lib) // scala is default
```

And declares the root project to be a "non-ivy" project which aggregates the others:

```scala
val lib = project

val web = project.addPlugins(Web, PlayPlugin).dependsOn(lib)

val root = Project("root", file(".")).disablePlugins(IvyModule).aggregate(lib,web)
```

## User Story: User wants to create an sbt plugin that enhances play projects.

1. The user declares a dependency from his plugin to the play plugin:

Note:  This is in `build.sbt`, not `project/plugins.sbt`
```scala
name := "my-play-build-plugin"

organization := "my.company"

version := "1.0"

sbtPlugin := true

addSbtPlugin("com.typesafe.play" % "sbt-plugin % "2.3.0")
```
 
2. The user declares his plugin settings via the `AutoPlugin` interface.  This will ensure that the PlayPlugin is enabled for a project before adding its own settings.

`src/main/scala/MyPlugin.scala`:

```scala
import play.PlayPlugin

object MyPlugin extends sbt.AutoPlugin {
  def select = PlayPlugin

  // These will only be added to projects that have the play plugin settings added as well.
  def projectSettings = Seq(sbt.Keys.prompt := "awesome is enabled >")
}
```


## User Story:  User attempt to use a plugin which is not configured correctly.

1.  User add the sbt-pgp plugin to `project/plugins.sbt`:

```scala
addSbtPlugin("com.typesafe.sbt" % "sbt-pgp" % "1.0")
```

User attempts to call a pgp task from a project where it is not enabled:

```
sbt>  publishSigned
error: publishSigned is not defined on project 'root'.
       This tasks is defined by the 'com.typesafe.sbt.SbtPgp' plugin but was not enabled.
       To enable, please add the following plugin(s):
       * sbt.plugins.IvyModule
```

## User Story:  User wants to ensure plugin XYZ has its settings loaded last

User adds the following to their `build.sbt`:

```scala
import AddSettings._

val autoPluginsExceptXYZ = autoPlugins(_ != XYZ)
val enableXYZ = autoPlugins(_ == XYZ)

val important = project.autoSettings(autoPluginsExceptXYZ, enableXYZ, projectSettings, defaultSbtFiles, userSettings)
```

This would ensure the following setting order:

1. All auto plugins enabled for the project except the XYZ plugin
2. The XYZ plugin specficially
3. The settings configured via Build.scala files directly on project instances
4. Any .sbt files found in the baseDirectory of the build.
5. Any settings found in .sbt files of the User's sbt home (`~/.sbt/0.13`)

## User Story:  user wants to create a C++ workflow that does not include the Java workflow

1. User creates a 'root' plugin representing the core C++ features:

```scala
object CppPlugin extends RootPlugin {
   override def projectSettings = ...
   override def globalSettings = ...
}
```

2. Create a helper project instantiation.

```scala
def cppProject(name: String, dir: File): Project =
    Project(name,file).disablePlugin(plugins.JvmModule).addPlugins(CppPlugin)
```