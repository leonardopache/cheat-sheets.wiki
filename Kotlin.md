
[[Home]]

## Kotlin Cheatsheet

Short examples for file handling, JSON serialization, and API placeholders. The code below keeps the original snippets, but the sections now explain when to use them.

#### Read file
```kotlin

//From resources
// specifying the full path
val lines = File("src/main/resources/other_subdirectories/file.txt").readLines()

// only works inside a class
val lines = this::class.java.getResourceAsStream("file.txt")?.bufferedReader()?.readLines()
val text = this::class.java.getResource(fileName).readText(Charsets.UTF_8)

// works otherwise
val lines = object {}.javaClass.getResourceAsStream("file.txt")?.bufferedReader()?.readLines()

//With File from anywhere
val lines = File(fileName).bufferedReader().readLines()
val lines = File(fileName).readLines()
val text = File(fileName).inputStream().readBytes().toString(Charsets.UTF_8)
val text = File(fileName).readText(Charsets.UTF_8)
```

Use resource loading when the file is bundled with the application (for example `file.txt` inside `resources`). Use `File(fileName)` when reading a path such as `./tmp/hello-world.txt` from the filesystem.

#### Json   kotlinx.serialization.json.Json
```kotlin
implementation("io.ktor:ktor-serialization-kotlinx-json-jvm:3.0.3")
data class ResultWrapper(  
    val preview: Boolean,  
    val value: Int,  
    val result: Result,  
) {  
    data class Result(  
        val dateTime: Instant,  
        val title: String,  
        val userName: String,  
        val options: String? = null  
    )  
}
val jsonString ="""
      {  
        "preview": true,  
        "value": 0,  
        "result": {  
          "_time": "2025-01-09 09:43:33.000 UTC",  
          "title": "running shoes",  
          "UserName": "user007"  
        }  
      }  
""".trimIndent()

// String json to JsonElement (Map<String,*>)
val strJsonElement = (Json.parseToJsonElement(jsonString) as Map<String, *>)

// String json to Data class
val strJsonDataClass = Json.decodeFromString<ResultWrapper>(jsonString)

// Data class to String json
val result = ResultWrapper(  
    preview = true,  
    value = 100,  
    result = ResultWrapper.Result(  
        dateTime = Instant.now(),  
        title = "job",  
        userName = "myUser"  
    )  
)  
val dataClassToStrJson = Json.encodeToString(result)
```

Sample mapping idea:

- `preview`, `value`, and `result` are top-level fields.
- `UserName` in JSON is a good candidate for a custom serializer or `@SerialName` if the real payload uses mixed casing.

#### LocalDateTime Serializer
```kotlin
object UTCDateTimeStringSerializer: KSerializer<LocalDateTime> {  
    override val descriptor: SerialDescriptor  
        get() = PrimitiveSerialDescriptor("String", PrimitiveKind.STRING)  
  
    override fun deserialize(decoder: Decoder): LocalDateTime {  
	    //convert string like "2025-01-09 09:43:33.000 UTC" to ISO 8601 time zone format
        val format = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS z")  
        return java.time.LocalDateTime.parse(decoder.decodeString(), format).toKotlinLocalDateTime()  
    }  
  
    override fun serialize(encoder: Encoder, value: LocalDateTime) {  
        encoder.encodeString(value.toString())  
    }  
}

@Serializable(with = UTCDateTimeStringSerializer::class)  
val dateTime: kotlinx.datetime.LocalDateTime

val dt = "2025-01-09 09:43:33.000 UTC"
val format = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss.SSS z") 
println(LocalDateTime.parse(dt, format))
```

Possible solution for setting an audit `modifiedDateTime` during repository save:
```java
//one problem, the property need to be var and not v
entities.mapNotNull { document ->  
    document::class.memberProperties  
        .find { it.name == "modifiedDateTime" }  
        ?.takeIf { it is kotlin.reflect.KMutableProperty1<*, *> }  
        ?.apply { isAccessible = true }  
        ?.let { (it as kotlin.reflect.KMutableProperty1<*, *>).setter.call(document, Clock.System.now().toString()) }  
        ?.let { document }  
}
```

This approach uses reflection, so it is flexible but more fragile than explicit field updates. Prefer a typed interface when the model is under your control.

#### REST api
```
// Configuration

// Server
// Client 
// Error handling 
```

Use this section as a template: keep one example for server routes, one for a client call, and one for error mapping.

#### WebSockets api
```
// Configuration

// Server
// Client 
// Error handling 
```

Good fit for real-time flows such as `John` editing a shared document while `Jane` sees updates immediately.

#### Server-Sent Events api
```
// Configuration

// Server
// Client 
// Error handling 
```

Good fit for one-way server updates such as build progress, notifications, or log streaming.
