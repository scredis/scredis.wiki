By default, most commands return String values. On relevant commands, however, you can tell scredis the type of data you expect and it will be parsed for you. Indeed, selected commands have an extra implicit parser argument, meaning that you can parse any type as long as you provide an implicit parser for it.

```scala
def get[A](key: String)(implicit parser: Parser[A] = StringParser): Option[A]
```

The library already provides parsers for all Scala basic types, namely **Array[Byte]**, **String**, **Boolean**, **Short**, **Int**, **Long**, **Float** and **Double**. All parsers and implicit values are located in **scredis.parsing** and **scredis.parsing.Implicits**, respectively. See example below.

```scala
import scredis._
import scredis.parsing.Implicits._

val client = Client()

client.set("counter", 5)
val counter = client.get[Int]("counter")

client.set("my-utf16-string", "Hello World!".getBytes("UTF-16"))
val myUtf16String = client.get[Array[Byte]]("my-utf16-string").map(new String(_, "UTF-16"))
```

When some data cannot be parsed, the thrown exception is wrapped into a **scredis.exceptions.RedisParsingException**.  

You can implement your own parsers by extending **scredis.parsing.Parser**.

```scala
abstract class Parser[A] {
  
  protected def parseImpl(bytes: Array[Byte]): A
  
  final def parse(bytes: Array[Byte]): A = try {
    parseImpl(bytes)
  } catch {
    case e: Throwable => throw RedisParsingException(e)
  }
  
}
```

```scala
import scredis.parsing.Parser

object StringParser extends Parser[String] {
  protected def parseImpl(bytes: Array[Byte]): String = new String(bytes, "UTF-8")
}
```