## Contents
  
1. [[Schema Definition|manual#schema-definition]]
2. [[Data Fetching|manual#data-fetching]]
3. [[Mutations|manual#mutations]]

# Manual

### Schema Definition

#### Types

GLiTR allows defining the GraphQL Schema with POJOs. 
Here is a mapping table of the supported types:

| GraphQL type             | Java type                                                                                                   |
| :----------------------: | :------------------:                                                                                        |
| GraphQLString            | String                                                                                                      |
| GraphQLBoolean           | Boolean                                                                                                     |
| GraphQLInt               | Integer                                                                                                     |
| GraphQLFloat             | Float                                                                                                       |
| GraphQLObjectType        | Any POJO                                                                                                    |
| GraphQLInterfaceType     | Any interface type                                                                                          |
| GraphQLUnionType         | Not supported                                                                                               |
| GraphQLEnumType          | Any enum type                                                                                               |
| GraphQLInputObjectType   | Any POJO                                                                                                    |
| GraphQLList              | Any implementing class of [Collection](https://docs.oracle.com/javase/7/docs/api/java/util/Collection.html) |
| GraphQLNonNull           | See @GraphQLNonNull                                                                                         |

##### Creating a new Object Type

Since all types are discovered and inspected by GLiTR, creating a GraphQL type is as easy as creating a POJO.

Example:
```java
public class User {
    private String id;
    private Integer age;
    private String firstName;
    private String lastName;

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }
}
```

Note: Only methods starting with `get` are inspected by GLiTR.

##### Creating a new Interface Type

Same thing for interfaces.

Example: 
```java
public interface Person {
    Integer getAge();
    String getFirstName();
    String getLastName();
}
```

##### Creating a new Enum Type

Same thing for enums.

Example:
```java
public enum Gender {
    MALE,
    FEMALE;
}
```

##### Creating a Object-Input Type

Object input types are used inside GraphQL arguments. See `@GlitrArgument`
for more details. Whenever a POJO is used as a GraphQL argument input type, it is
registered as an object-input type. 

Note: A POJO registered as an object-input type can not be used as an object type elsewhere.
GraphQL type names must be unique.

Example:
```java
TODO: java sample with @GlitrArgument(name = "createUser", type = CreateUserInput.class, nullable = false)

public class CreateUserInput {
    private String firstName;
    private String lastName;

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }
}
```

##### Lists

For lists, Any implementing class of [Collection](https://docs.oracle.com/javase/7/docs/api/java/util/Collection.html) is supported.

#### GraphQL Type System with Annotations

##### NonNull (@GlitrNonNull)

To declare a type as being non null annotate either getters or fields with `@GlitrNonNull`

Example:
```java
public class User {
    private String id;

    @GlitrNonNull
    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }
}
```
or 
```java
public class User {
    @GlitrNonNull
    private String id;

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }
}
```

##### Arguments

GraphQL allows fields to have arguments. To add an argument, annotate either getters of fields with `@GlitrArgument`.

`@GlitrArgument` has multiple properties allowing to define proper behavior for the matching GraphQL argument.

Example:
```java
public class Root {
    private User user;

    @GlitrArgument(name = "id", type = String.class, nullable = false)
    public User getUserById() {
        return user;
    }
}
```

`@GlitrArgument` are repeatable.

Example:
```java
public class Root {
    private List<User> users;

    @GlitrArguments({
        @GlitrArgument(name = "firstName", type = String.class, nullable = false),
        @GlitrArgument(name = "lastName", type = String.class, nullable = false)})
    public List<User> getUsersByFirstNameAndLastName() {
        return users;
    }
}
```


##### API Description

GraphQL allows fields and types to hold a description. To add a description, annotate either class or field with `@GlitrDescription`.

Example:
```java
@GlitrDescription("Where it all begins.")
public class Root {
    private User user;

    @GlitrDescription("Retrieve a user by id.")
    @GlitrArgument(name = "id", type = String.class, nullable = false)
    public User getUserById() {
        return user;
    }
}
```

##### Prevent fields from being inspected

By default, GliTR scans all getters or fields in classes that are contained in the domain graph. 
If your POJOs hold properties or methods (which names start with `get`) that you do not want exposed in your API, annotate them with `@GlitrIgnore`. 

Example:
```java
@GlitrDescription("A user in the system.")
public class User {
    private String id;
    @GlitrIgnore 
    private Integer age; // age property won't be exposed
    private String firstName;
    private String lastName;

    public String getId() {
        return id;
    }

    public void setId(String id) {
        this.id = id;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }

    public String getFirstName() {
        return firstName;
    }

    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public void setLastName(String lastName) {
        this.lastName = lastName;
    }
}
```

### Data Fetching

GLiTR not only makes the schema definition seamless, it also allows definition of data fetchers. 

#### Override data fetcher inside the schema definition class

GLiTR scans for getters (or strictly, methods starting with `get`), by default a `PropertyDataFetcher` is registered. 
That is fine for very simple scenarios where we want to expose a POJO field value. 
Though GraphQL really shines where any field can have his custom data fetching logic. For instance users in our system could be accessible via an external API.
To tell GliTR we need to register a custom data fetcher for a particular field we just add a `DataFetchingEnvironment` argument to the getter method.

Example:
```java
@GlitrDescription("Where it all begins.")
public class Root {
    private User user;

    // service to fetch users 
    private userService;

    @GlitrDescription("Retrieve a user by id.")
    @GlitrArgument(name = "id", type = String.class, nullable = false)
    public User getUserById(DataFetchingEnvironment env) {
        // retrieve passed argument
        String userId = env.getArgument("id");
        // fetch our user 
        return apiService.fetch(userId);
    }
}
```

#### Override data fetcher outside the schema definition class

Mixing schema definition and data fetching logic is handy but if you prefer having clean schema definition POJO separated from your data fetchers it's also possible.
Add the override data fetcher to your GLiTR configuration. 

*Note: The method names must match*

Example:
```java
@GlitrDescription("Where it all begins.")
public class Root {
  
    @GlitrDescription("Retrieve a user by id.")
    @GlitrArgument(name = "id", type = String.class, nullable = false)
    public User getUserById(DataFetchingEnvironment env) {
        return null;
    }
}

public class RootDataFetcher {

    // service to fetch users 
    private userService;

    public User getUserById(DataFetchingEnvironment env) {
        // retrieve passed argument
        String userId = env.getArgument("id");
        // fetch our user 
        return apiService.fetch(userId);
    }
}

...
Glitr glitr = GlitrBuilder.newGlitr()
                .withQueryRoot(new Root())
                .addOverride(Root.class, new RootDataFetcher())
                .build();

```

#### Annotation based data fetcher

Defining data fetchers for every field can become a repetitive process. When parts of your domain are fetched in a similar way, you can create an annotation to help you to DRY.

Example:
Let say users are retrieved through a restful API. We could create a data fetcher that could handle all the fetching over a restful service.

Here is an example of such a data fetcher
```java
public class RestDataFetcher implements DataFetcher{

    private restService;
    
    public RestDataFetcher(String resource, String domain) {
        this.domain = domain;
        this.resource = resource;
    }

    public Object get(DataFetchingEnvironment environment) {
        return restService.fetch(domain, resource, environment.getArguments());
    }
}
```

and we can create a `Rest` custom annotation to denote that a GraphQL field should be resolved using the `RestDataFetcher` we just created.
```java
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.METHOD})
public @interface Rest {
    String resource();
    String domain();
}
```

We now add the annotation to the original getter.
```java
@GlitrDescription("Where it all begins.")
public class Root {
  
    @GlitrDescription("Retrieve a user by id.")
    @GlitrArgument(name = "id", type = String.class, nullable = false)
    @Rest(resource = "/users/{id}", domain = "api.nfl.com")
    public User getUserById(DataFetchingEnvironment env) {
        return null;
    }
}
```

Finally we register the annotation and its data fetcher with GLiTR
```java
...
Glitr glitr = GlitrBuilder.newGlitr()
                .withQueryRoot(new Root())
                .addCustomDataFetcher(Rest.class, new RestDataFetcher("/users/{id}", "api.nfl.com"))
                .build();

```

#### Data fetcher factory 

We can go one step further and delegate the creation of the data fetchers to a factory. 
This allows the extraction of valuable data directly from the field, method, class or annotation


Example: Just implement the `AnnotationBasedDataFetcherFactory` interface.
```java 
public class RestDataFetcherFactory implements AnnotationBasedDataFetcherFactory {

    @Override
    public DataFetcher create(@Nullable Field field, 
                              @Nonnull Method method, 
                              @Nonnull Class declaringClass, 
                              @Nonnull Annotation annotation) {
        // extract valuable data directly from the field, method, class or annotation
        Rest restAnn = (Rest)annotation;
        return new RestDataFetcher(restAnn.resource(), restAnn.domain());
    }
}
```

Finally we register the annotation and its factory with GLiTR
```java
...
Glitr glitr = GlitrBuilder.newGlitr()
                .withQueryRoot(new Root())
                .addCustomDataFetcherFactory(Rest.class, new RestDataFetcherFactory())
                .build();
```

#### Order of precedence of data fetcher strategies

If multiple data fetching strategies are registered for the same GraphQL field, they will be executed in the following order: 

1. Override data fetcher outside class
2. Override data fetcher inside class
3. Data Fetcher factory if registered, or annotation based data fetcher

### Mutations

Mutation operations all hang off a root type. To expose mutations with GLiTR register the entry point.

```java
...
Glitr glitr = GlitrBuilder.newGlitr()
                .withQueryRoot(new Root())
                .withMutationRoot(new MutationType())
                .build();
```


```                
public class MutationType {

    @GlitrArgument(name = "createUserInput", type = CreateUserInput.class, nullable = false)
    public User getCreateUser(DataFetchingEnvironment environment) {
        Map inputMap = env.getArgument("input");
        CreateUserInput input = JsonUtils.convertValue(inputMap, CreateUserInput.class);
        // could validate input
        // save 
        User user = new User("user1");
        user.setFirstName(input.getFirstName());
        user.setLastName(input.getLastName());
        return user;
    }
}

public class CreateUserInput {
    private String firstName;
    private String lastName;
    
    public String getFirstName() {
        return this.firstName;
    }
    
    public void setFirstName(String firstName) {
        this.firstName = firstName;
    }
    
    public String getLastName() {
        return this.lastName;
    }
    
    public void setLastName(String lastName) {
        this.lastName = lastName;
    }
}
                
```

### Relay Support

To enable Relay, GLiTR needs to be initialized using `newGlitrWithRelaySupport`. 

Example:
```java
Glitr glitr = GlitrBuilder.newGlitrWithRelaySupport() // with Relay support!
                .withQueryRoot(new Viewer())
                .withMutationRoot(new MutationType())

```

#### Pagination

Relay pagination introduces the concept of [`Connection`](https://facebook.github.io/relay/graphql/connections.htm) that wraps a collection into a page-information-aware object.
To expose a collection as being pageable, annotate the field or getter with `@GlitrForwardPagingArguments`. GLiTR will expose two arguments named `first` and `after`.

Example:
```java 
@GlitrDescription("A User Object")
public class User {

    private String id;
    @GlitrForwardPagingArguments
    private List<Todo> todoList;


    public String getId() {
        return id;
    }

    public User setId(String id) {
        this.id = id;
        return this;
    }

    public List<Todo> getTodoList() {
        return todoList;
    }

    public User setTodoList(List<Todo> todoList) {
        this.todoList = todoList;
        return this;
    }
}
```

To handle pagination we create a custom data fetcher

```java
public class UserOverrideDataFetcher {

    public Connection getTodoList(DataFetchingEnvironment env) {
        User user = (User) env.getSource();
        return (Connection) new SimpleListConnection(user.getTodoList()).get(env);
    }
}
```
and register it with GLiTR.
```java
... 
Glitr glitr = GlitrBuilder.newGlitrWithRelaySupport()
        .withQueryRoot(new Root())
        .withMutationRoot(new Mutation())
        .addOverride(User.class, new UserOverrideDataFetcher()) // we register the override for the User class
        .build();

```

#### Node field

TODO

#### Relay Mutations

TODO