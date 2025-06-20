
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
Possible solution for set audit modified date during the save repository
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
#### REST api
```
// Configuration

// Server
// Client 
// Error handling 
```

#### WebSockets api
```
// Configuration

// Server
// Client 
// Error handling 
```

#### Server-Sent Events api
```
// Configuration

// Server
// Client 
// Error handling 
```