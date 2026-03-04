[[Home]]

## Contents
1. [Lambda](#lambda)
2. [Streams](#stream)
	1. [Transformation of `List<a<b>> to List<b<a>>`](#streamReverse)
	2. [Collect Max/Min with summarizing](#summarizingLong)
	3. [Collect toMap](#toMap)
	4. [Collect Partitioning](#partitioningBy)
	5. [Collect Counting](#collectors-downstream)
	6. [Collector GroupBy to EnumMap](#stream-collectors-groupby)
	7. [Stream TakeWhile](#takewhile)
	8. [Stream reduce](#reduce)
	9. [Stream flatten](#flatmap)
	10. [NPE-Safe stream / collections](#null-safe-collections-stream)
4. [Constraints Validators](#Validators)
	1. [hibernate-validator or spring-boot-starter-validation](#constraints-validators)
5. [Deserializer - Jackson](#jackson)
	1. [@JsonRootName](#JsonRootName)
	2. [@JsonUnwrapProperty (generic annotation)](#JsonUnwrapProperty)
	3. [@JsonDeserialize(using = CustomDeserializer.class)](#JsonDeserialize)
6. [Junit Jupter](#junitjupter)
	1. [@ParameterizedTest unit test](#parameterizedTest)
	2. [@Assertions](#Assertions)
	3. [@Stepverifier](#Stepverifier)
7. [Spring Reactive Webflux](#Webflux)
	1. [Mono](#Mono)
	2. [Mono ZIP](#MonoZip)
	3. [Mono transformation](#mono-transform)
	4. [Flux - fromIterable](#ListToFlux)
	5. [Flux - fromStream]()
	6. [Flux ZIP]()
	7. [Mono/Flux delays](#Delay)
	8. [PublishOn/SubscribeOne](#publishon-subscribeon)
	9. [Infinite stream and Take operation](#flux-infinite-take)
	10. [Webflux API](#Webflux_API)
8. [Spring Service factory](#serviceFactory)
9. [Mono Error](#mono-error)
10. [Design](#Design)
	1. [Abstract Class Injection](#abstractClassInjection)
11. [Collections](#Collections)
	1. [Sorting](#Comparator)
	2. [List remove itens](#list-remove-items)
12. [Cache](#cache)
13. [Logs](#logs)



----
_My notes for the future_
```
Collections of useful snipped used in some moment and kept as know-how...
```

----
List 'java' process using network
```sh
# `-n` flag is for displaying IP addresses instead of host names.
# `-P` flag is for displaying raw port numbers
# 
lsof -i -P | grep LISTEN | grep java
```
#### #lambda  

```java
(parameter1, parameter2) -> { code block }
```

```java
Arrays.asList (1, 2, 3, 4).stream ().forEach (System.out::println);

```

----
#### #stream

##TODO list
// Infinite Stream https://www.javadevjournal.com/java/infinite-stream-with-java-8/
###### #streamReverse
```Java
/**  
 * Code to transformation of List<A<B>> to List<B<A>>  
 *     [A1[B1], A2[B1, B2], A3[B1, B2, B3]] => [B1[A1, A2, A3], B2[A2, A3], B3[A3]]
 *
 */
Map<Policy, List<Rule>> policiesAndRulesMap = allRuleFromAPI.stream()  
        .map(ruleAPI ->  
                ruleAPI.getListOfPolicyFromAPI.stream()  
                        .flatMap(policyFromAPI -> Stream.of(PolicyMapper.map(policyFromAPI)))
                        .collect(Collectors.toMap(
                        k -> k,
                        v -> Arrays.asList(RuleMapper.map(ruleAPI)))))
        .flatMap(map -> map.entrySet().stream()) // Stream of map to Stream of entries
/**
*	PART 1  
*     ([B1], [A1]),  
*     ([B2], [A1]),  
*     ([B2], [A2]),  
*     ([B3], [A1]),  
*     ([B3], [A2]),  
*     ([B3], [A3])
*/
        .collect(Collectors.toMap(
		        Entry::getKey,
		        v -> new ArrayList<>(v.getValue()),  
                (left, right) -> {  
                    left.addAll(right);  
                    return left;  
                })
        ); // Group the entry::key and merge values with the same key
/**
*  PART 2  
*     ([B1], [A1]),  
*     ([B2], [A1], [A2]),  
*     ([B3], [A1]), [A2]), [A3])
*/

List<Policy> policiesResponse = policiesAndRulesMap.entrySet()  
        .stream()  
        .flatMap(policyAPIListEntry -> {  
            policyListEntry.getKey().setRules(policyListEntry.getValue());  
            return Stream.of(policyListEntry);  
        })  
        .flatMap(entry -> Stream.of(entry.getKey()))  // get only key's
        .toList();
/**
*  PART 3  
*      [B1[A1], B2[A1,A2], B3[A1,A2,A3]
*/
```

###### #collections-to-string
```java
Stream.of("cat", "dog", "elephant", "fox", "rabbit", "duck")
  .collect(Collectors.joining(","))
//output "cat,dog,elephant,fox,rabbit,duck"
```
###### #summarizingLong
```Java
// SummaryStatistics to get Max and Min for a list
LongSummaryStatistics collect = bookings.stream()  
        .sorted(Comparator.comparing(Booking::getDate))  
        .map(Booking::getDate)  
        .map(LocalDate::toEpochDay)  
        .collect(
	        Collectors.summarizingLong(Long::longValue)
	    );

LocalDate from = LocalDate.ofEpochDay(collect.getMin());  
LocalDate to = LocalDate.ofEpochDay(collect.getMax());
```
###### #toMap
``` java
List<Master> listMasterDetails = List.of(new Master("name", List.of(new Detail("type"))))
Ex1.
Map<String, List<String>> mapped = listMasterDetails.stream()  
        .collect(Collectors.toMap(  
                Master::name,  
                master -> master.details.stream()  
                            .map(Detail::type)  
                            .toList()  
                ,
                (x1, x2) -> Stream.concat(x1.stream(), x2.stream()).toList())  //applying the merge function
        )

Ex2.
Map<String, String> mapped = listMasterDetails.stream()  
        .collect(Collectors.toMap(  
                Master::name,  
                master -> master.details.stream()  
                            .map(Detail::type)  
                            .collect(Collectors.joining(" - "))  
				,
				(a, b) -> a.concat(" - ").concat(b))  //applying the merge function
        )

```
###### #partitioningBy
```Java
// PartitioningBy to collect
Map<Boolean, List<Boolean>> collect = dates.stream()  
        .flatMap(date -> Stream.of(Objects.nonNull(date)))  
        .collect(
	        Collectors.partitioningBy(booking -> Objects.nonNull(booking))
        );
```

```java
// Collect partioning the result of a grouping
Mapper<Integer, Mapper<Boolean, List<String>>> mapper = listOfObjects.stream()
		.collect(Collectors.groupingBy(Object::id, 
				 Collectors.partitioningBy(obj -> Objects.nonNull(obj.msg()))));

List listOfObjctId1andMessageNotNull = mapper.get(1).get(true)
List listOfObjctId1andMessageNull = mapper.get(1).get(true)

```
###### #collectors-downstream
```Java
// Usage of Collectors.counting() as downstream function in another collector
Map<String, Long> soldCopiesStats = books.stream()
	.filter(book -> book.getSoldCopies() > 35)
	.collect(Collectors.groupingBy(Book::getAuthor, Collectors.counting()));
```
##### #stream-collectors-groupby
https://www.baeldung.com/java-groupingby-collector
```Java
// Using collectors to group by Enum type and create an EnumMap
public record SampleData(String name, StatusType status) { }  
  
enum StatusType { PENDING, CREATED, FAILED, CANCELED }

groupByStatus(List<SampleData> dataSource) {  
    return new EnumMap<>(dataSource.stream()  
            .collect(Collectors.groupingBy(SampleData::status))  
    );  
}
```
```Java
// Grouping in Map key Type

Map<Tuple, List<BlogPost>> postsPerTypeAndAuthor = posts.stream() 
	.collect(groupingBy(post -> new Tuple(post.getType(), post.getAuthor())));
```

###### #takewhile
```java
Stream.of("cat", "dog", "elephant", "fox", "rabbit", "duck")
  .takeWhile(n -> n.length() == 3)
  .forEach(System.out::println);

//output cat dog
```
###### #reduce
```java
// Stream to reduce
BigDecimal sumEasy = Stream.iterate(BigDecimal.ZERO, z -> z.add(BigDecimal.ONE))  
        .limit(20)  
        .reduce(BigDecimal.ZERO, BigDecimal::add);  

BigDecimal sumComplex = Stream.iterate(BigDecimal.ZERO, z -> z.add(BigDecimal.ONE))  
        .limit(20)  
        .reduce(BigDecimal.ZERO, (a, b) -> a.add(b), BigDecimal::add);
```
###### #flatmap
```Java
var listOfListObjects = List.of(List.of(new Object()));  
var ListObjects = listOfListObjects.stream()  
        .flatMap(List::stream)  
        .toList();

//More complex
listMerged.stream()                             // Stream<Root>
        .map(f -> f.getFirstLevelElements())    // Stream<FirstLevelElement>
        .map(s -> s.getSecondLevelElements())   // Stream<List<SecondLevelElement>>
        .flatMap(List::stream)                  // Stream<SecondLevelElement>
        .toList();                              // List<SecondLevelElement>
```
##### #null-safe-collections-stream

Complete description  [link](https://www.baeldung.com/java-null-safe-streams-from-collections)
```java
// Apache Commons CollectionUtils
Collection<String> collection;
emptyIfNull(collection).stream();

// Java SE 8's Optional
Collection<String> collection;
List<String> l = Optional.ofNullable(collection)
	.map(Collection::stream)
	.orElseGet(Stream::empty)
	.toList();

List<String> l = Optional.ofNullable(collection)  
	.orElseGet(Collections::emptyList);
```


----
#### #Validators 
###### #constraints-validators
- hibernate-validator or spring-boot-starter-validation
```java 
// @NotNull: a constrained _CharSequence_, _Collection_, _Map,_ or _Array_ is valid as long as it's not null, but it can be empty.
@NotNull(message = "Name may not be null") private String name;
// @NotEmpty: a constrained _CharSequence_, _Collection_, _Map,_ or _Array_ is valid as long as it's not null, and its size/length is greater than zero.
@NotEmpty(message = "Name may not be empty") private String name;
// @NotBlank: a constrained _String_ is valid as long as it's not null, and the trimmed length is greater than zero.
@NotBlank(message = "Name may not be blank") private String name;
```
----
#### #jackson
###### #JsonRootName


```JSON
{
	"wrapper_element": {
		"boolean_attribute": false,
		"result_type_car": {
			"id": 1234,
			"subject": "Super Car",
			"model": "Opel",
			"status": "NOT_IN_PRODUCTION",
			"create_date": "2022-03-29T15:57:25.717+02:00",
			"update_date": "2022-03-29T16:35:03.420+02:00",
			"close_date": "2022-03-29T16:35:03.414+02:00"
		}
	}
}
```
``` Java
@JsonRootName("wrapper_element")  
record SomeDTO(
	@JsonProperty("boolean_attribute") boolean booleanAttribute,  
	@JsonProperty("result_type_car")  
	@JsonFormat(with = JsonFormat.Feature.ACCEPT_SINGLE_VALUE_AS_ARRAY)
	List<Car> cars) {}
```

*For JsonRootName works is needed to set enable in the mapper the **DeserializationFeature.UNWRAP_ROOT_VALUE***

###### #JsonUnwrapProperty

```Json
{
	"devices": {
		"device": [
			{
			"id": 1,
			"name": "device-name",
			"ip": "127.0.0.1",
			"vendor": "Check Point",
			"device_type": "localhost"
			}
		]
	}
}
```
```Java
// Generic annotation for deserialization JsonUnwrapProperty.java
@Retention(RetentionPolicy.RUNTIME)
@JacksonAnnotationsInside
@JsonDeserialize(using = JsonUnwrapPropertyDeserializer.class)
public @interface JsonUnwrapProperty {
}

// Generic Deserialize used in the annotation JsonUnwrapPropertyDeserializer.java
public class JsonUnwrapPropertyDeserializer extends JsonDeserializer<Object> implements ContextualDeserializer {
	private JavaType unwrappedJavaType;
	private String unwrappedProperty;

	@Override
	public JsonDeserializer<?> createContextual(DeserializationContext deserializationContext, BeanProperty beanProperty)
		throws JsonMappingException {
		unwrappedProperty = beanProperty.getMember().getName();
		unwrappedJavaType = beanProperty.getType();
		return this;
	}

	@Override
	public Object deserialize(JsonParser jsonParser, DeserializationContext deserializationContext) throws IOException {
		ObjectNode treeNode = jsonParser.readValueAsTree();
		final TreeNode targetObjectNode = treeNode.findPath(unwrappedProperty);
		return !targetObjectNode.isMissingNode() ?
				jsonParser.getCodec().readValue(targetObjectNode.traverse(), unwrappedJavaType) : null;
	}
}
```
```Java
// Usage of JsonUnwrapProperty annotation DeviceResponse.java
class DeviceResponse{
	@Getter
	@JsonUnwrapProperty()
	@JsonProperty("devices")
	private List<OneDevice> device;
	}
```

###### #JsonDeserialize

Json Deserializer To HashMap using Annotation [link](https://www.baeldung.com/jackson-annotations)

```Java
@JsonAnySetter  
private Map<String, List<String>> mapp;
```

Custom Deserializer
```Json
{
	"devices": {
		"device": [
			{
				"id": 1,
				"name": "device-name",
				"ip": "127.0.0.1",
				"vendor": "Check Point",
				"device_type": "localhost"
			}
		]
	}
}
```
```Java
// Place holder class to use @JsonDeserialize(using = DeviceCustomDeserializer.class)
// with also @JsonRootName("devices")  DevicesResponse.java

@JsonRootName("devices")
@JsonIgnoreProperties(ignoreUnknown = true)
@JsonDeserialize(using = DeviceCustomDeserializer.class)
public class DevicesResponse {
}

// Custom Device Deserializer DeviceCustomDeserializer.java
public class DeviceCustomDeserializer extends StdDeserializer<Set<OneDevice>> {
	public DeviceCustomDeserializer() {
		this(null);
	}
public DeviceCustomDeserializer(Class<?> vc) { super(vc);}

@Override
public Set<OneDevice> deserialize(JsonParser jsonparser, DeserializationContext context) throws IOException {
	ObjectMapper mapper = new ObjectMapper();
	JsonNode deviceNode =context.readTree(jsonparser).get("device");
	return mapper.convertValue(deviceNode, new TypeReference<Set<OneDevice>>() {});
	}
}
```
```java
// At the end the in the usage will be cast to what is defined in the custom deserialization
final Set<OneDevice> devices = (Set<OneDevice>) mapper.readValue(json, DevicesResponse.class);
```

---
#### #junitjupter
###### #ParameterizedTest
* Method source:
```Java
private static Stream<Arguments> provideArgsForTest() {  
    return Stream.of(Arguments.of(new Object(), "",""));  
}

@ParameterizedTest  
@MethodSource("provideArgsForTest")  
void getNetworkObjects(Object expectedResponse, String key, String value) {
...
}
```
* Annotation Value source
```Java
@ParameterizedTest
@ValueSource(strings = {"", " ", null})
void isStringTest(String value) {
...
}
```
* CSV Source
```Java
@ParameterizedTest  
@CsvSource({  
        ",false",  
        "'',false",  
        "-1,false",  
        "33,false",  
        "23,true"})  
void isStringWhatExpectedTest(String value, boolean expected) {
...
}
```

###### #Assertions
```Java
Throwable runtime = Assertions.assertThrows(  
        ApiBadRequestException.class,  
        () -> ruleDocService.searchNetworkObjects(filterKey, value));  
Assertions.assertEquals(ApiBadRequestException.class, runtime.getClass());
```

```Java
Assertions.assertAll(  
        () -> Assertions.assertNotNull("true"),
        () -> Assertions.assertNull(null)
);
```

###### #Stepverifier
```Java
// On ERROR
Mockito.when(teamRepository.findByName(Mockito.anyString()))
	.thenReturn(Mono.empty());
          
StepVerifier
           .create(teamService.findByName("some name"))
           .expectErrorMatches(error -> error instanceof TeamServiceException)
           .verify();
    }

// ExpectNext
when(service.search(filterKey, value))
	.thenReturn(arrayListOfA);

StepVerifier.create(service.search(filterKey, value))  
        .expectNext(arrayListOfA)  
        .verifyComplete();
```


----
---
#### #Webflux
###### #Mono
- Mono   
```java
// Convet Mono<List<Object>> to List<Object>
List<Object> block = myService.MethReturMonoListObject().block();
```

```Java
// Adapter Mono<List<ResponseData>> from Mono<List<T>>
Mono<List<ResponseData>> listMono = service.returnMonoListSomething(name, value)  
        .log()  
        .flatMapIterable(listSomething -> listSomething.stream()  
                .map(ResponseDataMapper::map)  
                .toList())  
        .distinct()  
        .collectList();
```
```Java
// Mono.Zip
Mono.zip(
		// First List to zip, List Of Two
		listOne.stream()  
        .map(itemListOne ->  
                service.getMonoTwoFromItemListOne(itemListOne)  
                    .doOnNext(two -> log.info("Retrieve Two Information :{}", two))  
                    .map(Two::nameFromTwo))  
        .toList(), // Return List<Mono<Two>>
        // Second List to zip, For block the first list and cast to List<Two>
        // some magic to hold the execution until all items from first list is loaded
        data ->  
        Arrays.stream(data)  
                .map(Two.class::cast)  
                .collect(Collectors.toList()))
        ) // This return Tuple
```

```Java
public Mono<List<Response>> getDataFromIntegration(String Key, String value) {
        return service.returnMonoListA(key, value) // return Mono<List<A>>
                .log()
                .flatMapIterable(a -> a.stream()
                        .map(ResponseMapper::map)
                        .toList())
                .distinct()
                .collectList();
    } // Mapper A to Response
```

###### #MonoZIP
Mono Zip iteration
```Java
List<Mono<List<SomeDto>>> logsFromSomewhere = new ArrayList<>();
Mono.zip(logsFromSomewhere, data ->  
    Arrays.stream(data)  
        .map(obj -> (List<SomeDto>) obj)  
        .flatMap(List::stream)  
        .toList()
)
```
Mono ZIP from List
```java
var listAsyncCold = myListObject.stream()  
        .map(entry -> thirdApi.getTemperature(entry.getCity(), entry.getDate()))  
        .toList();  

//This Mono.zip will subscribe the listAsyncCold
return Mono.zip(listAsyncCold, data ->  
                Arrays.stream(data)  
                        .map(obj -> (List<Temperature>) obj)  
                        // As there are multiples call to thirdApi.getTemperature the response is List<List<Temperature>>
                        .flatMap(List::stream)  
                        .toList())  
        .switchIfEmpty(Mono.just(Collections.emptyList()));
```

Mono Zip walking thru zipping 
```Java
var fwrlrList = ArrayList<String>();

Mono.zip(
		fwrlrList.stream()  
			.map(fwrlr -> validateRequestValues(fwrlr)) //some method to return a Mono<Map<String, List<String>>> 
			.toList(), //before .toList() Stream<Mono<String, List<String>>> 
		data -> {  
			var list = Arrays.stream(data).map(HashMap.class::cast).toList();  //recovery the list from first part
			//manipulate the list as it's needed and return what you wants
			var errorMap = new HashMap<String, List<String>>();
			list.forEach(errorMap::putAll);
			//remove empty map from the list
			return errorMap.entrySet().stream()  
					.filter(entry -> !entry.getValue().isEmpty())  
					.collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));  
		}) // result from ZIP is Mono<Map<String, List<String>>>
		.flatMap(errorMap -> {  
			if (Objects.nonNull(errorMap) && !errorMap.isEmpty()) {  
				try {  
					return Mono.error(new ApiBadRequestException(new ObjectMapper().writeValueAsString(errorMap)));  
				} catch (JsonProcessingException e) {  
					return Mono.error(new ApiRemoteCall5xxException(HttpStatus.INTERNAL_SERVER_ERROR, e.getMessage()));  
				}  
			}  
			return Mono.empty(); //Need to return something 
		})

// Sample 2
Mono.zip(  
        (List.of("12")).stream()  
                .map(Mono::just)  
                .toList(),  
        data -> {  
            var list = Arrays.stream(data).map(String.class::cast).toList();  
            var r = new ArrayList<Integer>();  
            list.forEach(str -> r.add(Integer.parseInt(str)));  
            return r;  
        })  
        .map(list -> {  
            list.forEach(System.out::println);  
            return list;  
        });
```

Mono Zip multiples observables
```Java 
Mono.zip(serviceSearchBy("design"),serviceSearchBy("verify"), serviceSearchBy("identify targets"))
	.flatMap(data -> {
		var listMerged = Stream.of(data.getT1(), data.getT2(), data.getT3())
				.flatMap(List::stream)
				.toList();
		return Mono.just(listMerged);  
	});

// if has some dependenci for execution
Mono.zip(serviceSearchBy("design"),serviceSearchBy("verify")).zipWhen(data -> serviceSearchBy("identify targets"))
	.flatMap(data -> {
	    var listMerged = Stream.of(data.getT1().getT1(),      //data from ZIP T1
									data.getT1().getT2(),     //data from ZIP T2
								    data.getT2())            //data from ZIPWHEN T1
			    .flatMap(List::stream)
				.toList();
    return Mono.just(listMerged);  
} );
```
###### #mono-transform

> Transformation: List of Monos to Mono List
```Java
// List<Mono<Object>> => Mono<List<Object>>
Flux.fromIterable(myListOfMonos())    //Flux<Mono<Object>>
        .flatMap(Function.identity()) //Flux<Object>
		.collectList())               //Mono<List<Object>>

```
```Java
// Convert Mono object of List to a Flux
Mono<List<String>> monoWithList = Mono.empty();  
Flux<String> stringFlux = monoWithList  
        .flatMapIterable(Function.identity());
```
> Stream of Mono of Object to List of Objects
```java
var listOfObjects = Mono.zip(objectsList.stream().map(this::returnMonoOfObject).toList(),  
         data -> Arrays.stream(data).map(Object.class::cast).toList()))
 // elements in both list are a copy
 listOfObjects == objectsList
```
#fixZipProblemEmpty 
when one of Zip part return empty the complete zip return empty, to avoid it could use the Optional type
```java
var coldCallOne = myService.getUsers(); // Return Mono<List<User>>
var coldCallTwo = myService.getUsers(); // Return Mono<List<User>>

Mono.zip(
	coldCallOne.map(Optional::of)  
		.defaultIfEmpty(Optional.empty()), 
	coldCallTwo.map(Optional::of)
		.defaultIfEmpty(Optional.empty())
).map(tuple2 -> {
	var userOne = tuple2.getT1.orElse(emptyList()); // When empty return Optional.empty else the List of user
	var userTwo = tuple2.getT1.orElse(emptyList());
	return ... // Whatever is needed
	)
```
###### #ListToFlux
> From List to Flux
```java
var list = List.of("a", "b", "c", "d");
Flux<String> sequence = Flux.fromIterable(list);
```
###### #Delay
Mono Flux Delays
```java
//delay onNext call based on the duration
Mono.just(1, 2, 3)
	.delay(Duration.ofSeconds(2));

//delay the element based on the duration (the first will wait the time before)
Mono.just(1, 2, 3)
	.delayElement(Duration.ofSeconds(2));

Flux.just(1, 2, 3)
	.delayElements(Duration.ofSeconds(2));

//delay the subscription
Mono.just(1, 2, 3)
	.delaySubscription(Duration.ofSeconds(2));

Flux.just(1, 2, 3)
	.delaySubscription(Duration.ofSeconds(2));

//Delay until the publisher send signal or complete
Mono.just(1, 2, 3)
	.delaySubscription(Mono.delay(Duration.ofSeconds(2)));

Flux.just(1, 2, 3)
	.delaySubscription(Flux.just(1, 2, 3).delayElements(Duration.ofSeconds(2)));

//delay Sequence will delay all sequence with the time. Split the time by elements
Flux.just(1, 2, 3)
	.delaySequence(Duration.ofSeconds(2));

```
DelayUntil

```java
public Mono<String> updateUser(User userToSave) {
    return userRepository.save(userToSave) // 1. First, save the user. This returns a Mono<User>.
            .delayUntil(savedUser -> { // 2. Use delayUntil to trigger the audit log after the user is saved. 
                // This block receives the result from saveUserMono (the savedUser object).
                // We use it to create the audit log.
                // The original stream will pause until this inner Mono completes.
                return ReactorCoroutines.mono(
                    EmptyCoroutineContext.INSTANCE,
                    (scope, continuation) -> auditMessage.log(
                        LoggerAction.UPDATE, 
                        "admin", 
                        "UserManagement", 
                        "Updated user with ID: " + savedUser.getId(), // Use the savedUser here
                        continuation
                    )
                );
            })
            .map(savedUser -> "User " + savedUser.getName() + " updated successfully."); // The savedUser is preserved and available here
}
```
###### #Webflux_API 
Web client connection
Client consumer sync and async services

###### #publishon-subscribeon
```Java 
// PublishOn is used to change the task execution context for the all operations or until find another PublishOn. To do this the Scheduler is used.
// Schedulers.immediate() => execute using the same thread that call subscribe.  
    coldFluxOfNumbers  
            .publishOn(Schedulers.immediate())  
            .map(num -> {  
                log.info("Execution for {} by thread {}", num, Thread.currentThread().getName());  
                return num;  
            })
            
// Schedulers.single() => single and reusable thread is created.  
    coldFluxOfNumbers  
            .publishOn(Schedulers.single())  
            .map(num -> {  
                log.info("Execution for {} by thread {}", num, Thread.currentThread().getName());  
                return num;  
            })
            
// Schedulers.newSingle() => a dedicated single thread just for the caller.  
    coldFluxOfNumbers  
            .publishOn(Schedulers.newSingle("new-single"))  
            .map(num -> {  
                log.info("Execution for {} by thread {}", num, Thread.currentThread().getName());  
                return num;  
            })

// Schedulers.boundedElastic() => This thread pool contains 10 * number of CPU cores you have.  
    coldFluxOfNumbers  
            .publishOn(Schedulers.boundedElastic())  
            .map(num -> {  
                log.info("Execution for {} by thread {}", num, Thread.currentThread().getName());  
                return num;  
            })  
  
// Schedulers.parallel() => It creates as many workers as you have CPU cores.  
    coldFluxOfNumbers  
            .publishOn(Schedulers.parallel())  
            .map(num -> {  
                log.info("Execution for {} by thread {}", num, Thread.currentThread().getName());  
                return num;  
            })
              
// SubscribeOn is used to change the context of the emission. This method will change the thread which is subscribed. The Schedulers also are used.
coldFluxOfNumbers  
        .publishOn(Schedulers.parallel())  
        .map(num -> {  
            log.info("Execution for {} by thread {}", num, Thread.currentThread().getName());  
            return num;  
        })  
        .subscribeOn(Schedulers.newSingle("new-pipe"))  
        .subscribe();
```
###### #flux-infinite-take
```java
// this produce an infinite call to my service each seconds until `BooleanExpressionValidatedWithMyServiceResponse` is TRUE
Flux.zip(Flux.interval(Duration.ofMillis(1000)), 
		Flux.fromStream(Stream.generate(() -> call.myService(parameterA))))  
    .flatMap(Tuple2::getT2)
    .takeUntil(returnOfMyService -> BooleanExpressionValidatedWithMyServiceResponse(returnOfMyService));

// the same of above without the Flux.zip and without creating a Stream of function
Flux.interval(Duration.ofMillis(1000))
	.flatMap(ignore -> call.myService(parameterA))
	.takeUntil(returnOfMyService -> BooleanExpressionValidatedWithMyServiceResponse(returnOfMyService));

// Using multiple take operation. In this case reactor will emit onNext until the time of `take(period)` ends or takeUtil(validation) is true
Flux.interval(Duration.ofMillis(1000))
	.flatMap(ignore -> call.myService(parameterA))
	.take(Duration.ofMinutes(3))
	.takeUntil(returnOfMyService -> BooleanExpressionValidatedWithMyServiceResponse(returnOfMyService));

// Use Take and TakeUntil to simulate background batch process
public Mono<Order> createOrder(OrderDTO request) {  
    return repository.save(request.toEntity())  
		.zipWhen(entity -> {  
			if("pending".equalsIgnoreCase(entity.getStatus())){  
				CompletableFuture.supplyAsync(() -> processInBackground(entity));  
			}  
			return Mono.just(entity);  
		})  
		.map(Tuple2::getT1);  
}

private Disposable processInBackground(Order entity) {  
    log.info("==> process started: {} ", entity);  
    return Flux.interval(Duration.ofSeconds(10))  
		.flatMap(ignore -> Mono.just(entity))  
		.take(Duration.ofMinutes(1))  
		.doOnNext(x -> log.info("==> process running:{} ", x))  
		.publishOn(Schedulers.boundedElastic())  
		.takeUntil(ent -> ent.getStatus().equalsIgnoreCase("completed"))  
		.map(ent -> {  
			if (new Random().nextInt(5) % 2 == 0) {  
				ent.setStatus("completed");  
			}  
			return ent;  
		})  
		.doOnComplete(() -> {  
			if ("pending".equalsIgnoreCase(entity.getStatus())) {  
				entity.setStatus("FAILURE");  
			}  
			repository.save(entity).subscribe();  
			log.info("==> process finished: {} ", entity);  
		})  
		.doOnError(err -> log.error(err.getMessage()))  
		.subscribe();  
}


```
###### #mono-error
https://stackoverflow.com/questions/67531829/how-to-handle-errors-in-reactive-spring-webflux
```Java 
//Mono.doOnError(e -> Log(e))
void monoDoOnError() {  
    Mono<Object> myMonoError = Mono.error(new Throwable("This mono got error!"))  
            .doOnError(consError -> System.out.println(consError.getMessage()))  
            .doOnNext(n -> System.out.println("There aren't execution after error!!"))  
            .log();
    StepVerifier.create(myMonoError)  
            .expectError(Throwable.class)  
            .verify();  
}  

//Mono.onErrorResume(Mono.just([something]))
void monoOnErrorResume() {  
    Mono<Object> myMonoError = Mono.error(new Throwable("This mono got error!"))  
            .doOnError(consError -> System.out.println(consError.getMessage()))  
            .onErrorResume(consError -> {  
                //do something  
                System.out.println("I know the error -> "+consError.getMessage());  
                return Mono.just(consError.getMessage());  
            })  
            .doOnNext(n -> System.out.println("There are execution after error!!"))  
            .log();  
    StepVerifier.create(myMonoError)  
            .expectNextCount(1)  
            .verifyComplete();  
} 

//Mono.OnErrorReturn([fallback value])
void monoOnErrorReturn() {  
    Mono<Object> myMonoError = Mono.error(new Throwable("This mono got error!"))  
            .doOnError(consError -> System.out.println(consError.getMessage()))  
            .onErrorReturn("I don't care about error and return provide a FallbackValue")  
            .doOnNext(n -> System.out.println(n))  
            .log();  
    StepVerifier.create(myMonoError)  
            .expectNextCount(1)  
            .verifyComplete();  
}

// onErrorContinue((err, obj) -> void)
void monoOnErrorContinue() {  
    Mono<Object> myMonoError = Mono.error(new Throwable("This mono got error!"))  
            .doOnError(consError -> System.out.println(consError.getMessage()))  
            .onErrorContinue((error, obj) -> System.out.print("I care about error, log it, but just skip the failure."))  
            .doOnNext(n -> System.out.println(n))  
            .log();  
    StepVerifier.create(myMonoError)  
            .expectNextCount(1)  
            .verifyComplete();  
}
```

----
#### #serviceFactory

```Java
@Service  
public class ServiceFactory {  
    private final Map<ServiceType, IService> servicesMap = new HashMap<>();  

    @Autowired  
    public ServiceFactory(List<IService> services) {  
        if (Objects.nonNull(services))  
            services.forEach(service -> servicesMap.put(service.getType(), service));  
        else            
	        throw new RuntimeException("List of IServices not found: ");  
    }  

    public IService getInstance(ServiceType serviceType) {  
        IService serviceInstance = servicesMap.get(serviceType);  
        if (Objects.isNull(serviceInstance))  
            throw new RuntimeException("Service not found: " + serviceType);  
        return serviceInstance;  
    }  
}
```


---
#### #Design  
###### #abstractClassInjection
**Setter Injection**
```Java
public abstract class BallService {

    private LogRepository logRepository;

	// Should use FINAL keyword to avoid override from subclass
    @Autowired
    public final void setLogRepository(LogRepository logRepository) {
        this.logRepository = logRepository;
    }
}
```
**Constructor Injection**
```Java
// Abstract class
public abstract class BallService {

    private RuleRepository ruleRepository;

    public BallService(RuleRepository ruleRepository) {
        this.ruleRepository = ruleRepository;
    }
}
 // Subclass implementation
@Component
public class BasketballService extends BallService {

    @Autowired
    public BasketballService(RuleRepository ruleRepository) {
        super(ruleRepository);
    }
}
```
Generic method
```java

public static final List<Character> charList = "hello world people!!".chars()
							.mapToObj(c -> (char) c).toList();

public static final List<Integer> intList =
							Stream.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10).toList();

public static <T> List<T> callRecursively(int limit, int start, List<T> bucket) {
	bucket.addAll((List<T>) intList.subList(start, start + limit));
	bucket.stream().forEach(i -> System.out.print(i));
	if (start < intList.size() - 1) {
		callRecursively(limit, start + limit, bucket);
	}
	return bucket;
}
```

---
### #Collections
##### #Comparator

Ways to create a comparator
```Java
Arrays.asList(1,2,4,5).stream()
	.sorted(Comparator.comparing(Integer::valueOf));

// String sort
Arrays.asList("Barcelona", "Madrid", "Paris").stream()
	.sorted(Comparator.naturalOrder())
	.sorted(Comparator.reverseOrder())
	.sorted(String.CASE_INSENSITIVE_ORDER)
	.sorted(Comparator.comparing(String::toString));

// Objects sort
Comparator<MyClass> byAge = Comparator.comparing(MyClass::getAttributeAge);
list.stream().sorted(byAge);


```
###### #Common-elements-arrays
```Java
// Find common elementes between 2 arrays with HashSet
// Collections1.retainAll(Collections2)
// Complexity: O(m+n) + Auxiliary: O(m+n)

var set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4));  
var set2 = new HashSet<>(Arrays.asList(1, 9, 8, 4));  
  
set1.retainAll(set2);
// set1 == [1, 4]
```
######  #list-remove-items
```Java
List<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add(null);
fruits.add("Banana");
fruits.add(null);

fruits.removeIf(Objects::isNull);

assertEquals(fruits.size(), 2);

List<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add(null);
fruits.add("Banana");
fruits.add(null);

while (fruits.remove(null));

assertEquals(fruits.size(), 2);

List<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add(null);
fruits.add("Banana");
fruits.add(null);

List<String> listWithoutNull = fruits
        .stream()
        .filter(Objects::nonNull)
        .collect(Collectors.toList());

assertEquals(listWithoutNull.size(), 2);
```
###### #cache
Cache Strategy for reactive projects
- https://www.baeldung.com/spring-webflux-cacheable



###### #logs
Java's Built-in SSL Debugger 
```cmd
java -Djavax.net.debug=all -jar your-application.jar
JAVA_OPTS="-Djavax.net.debug=all"

// To filter the log use `| grep` and the filter
Ex. for inspecting cf app log removing the lines with hexa 
cf logs APP | grep -v -E "ERR 0|OUT "
```