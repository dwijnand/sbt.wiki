The server aspects to sbt build will be exposed to build/plugin authors as follows:


# 1. Build Keys

A new key available which can be used to interact with the server:

```scala
val uiContext = taskKey[sbt.UIContext]("All user interaction should be driven through this interface.")
```

# 2. A UI interface

```scala
package sbt
sealed trait UIContext {
  /** Prompts the user for input, optionally with a mask for characters. */
  def readLine(prompt: String, mask: Boolean): Option[String]
  /** Ask the user to confirm something (yes or no) before continuing. */
  def confirm(msg: String): Boolean

  // TODO - Ask for input with autocomplete?

  /** Sends an event out to all registered event listeners. */
  def sendEvent[T: Format](event: T): Unit
  def sendGenericEvent(data: JsValue): Unit
}
private[sbt] abstract class AbstractUIContext extends UIContext
```

# 3. Plugin API

```scala
trait Plugin {
  ...
  def serializers: Seq[(AttributeKey[_], Format[_])] = Nil

  // Example types for keys....
  //  TaskKey[T] =>  AttributeKey[Task[T]] -> Format[T]
  //  SettingKey[T] => AttributeKey[T] -> Format[T]
  //  InputKey[T] => AttributeKey[InputTask[T]] -> Format[T]
}
```

# TODO - More information about the changes...