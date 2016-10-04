## Contents
  
1. [[Schema Definition|manual#schema-definition]]

# Manual

### Schema Definition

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
for more details. Whenever a POJO is used as a graphql argument input type, it is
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

##### Lists and NonNull

For lists, Any implementing class of [Collection](https://docs.oracle.com/javase/7/docs/api/java/util/Collection.html) is supported.

To declare a type as being non null annotate getters or fields with `@GraphQLNonNull`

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
