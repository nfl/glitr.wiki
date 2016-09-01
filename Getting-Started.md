## Contents

1. [[Getting The Binaries|getting-started#getting-the-binaries]]
2. [[Building|getting-started#building]]
3. [[The Code|getting-started#the-code]]

#Hello World

### Getting The Binaries

Example for Maven:

```xml
<dependency>
    <groupId>com.nfl.dm.shield</groupId>
    <artifactId>glitr</artifactId>
    <version>x.y.z</version>
</dependency>
```

Example for gradle:

```gradle
compile("com.nfl.dm.shield:glitr:x.y.z")
```

### Building

To build:

```
$ git clone git@github.com:NFL/glitr.git
$ cd glitr/
$ ./gradlew build
```

### The Code

To create a new GLiTR instance, simply use the builder:
```java
return GlitrBuilder.newGlitrWithRelaySupport()
        .withNodeFetcherService(nodeFetcherService)
        .withQueryRoot(new Viewer())
        .withMutationRoot(new MutationType())
        // add potential custom data fetchers
        // .addCustomDataFetcherFactory(SomeAnnotation.class, someAnnotationBasedDataFetcherFactory)
        .build();
```

The two entry points into GraphQL are the two Operations (`query` and `mutation`). For the `query` Operation, begin by creating a new Viewer class with a getter method (very important as GLiTR will scan for getters). Note that the use of a top-level Viewer is required to enable the use of Relay.
```java
@GraphQLDescription("Global node. Entry point needed for Relay.")
public class Viewer {
    public Root getViewer(DataFetchingEnvironment environment) {
        return new Root();
    }
}
```

Passed to the Viewer is the Root class, where the actual, underlaying GraphQL endpoints are exposed. As above, each endpoint to be exposed requires a getter. Further, the `@GlitrArgument` annotation allows a simple way to set the GraphQL Argument(s) for a given endpoint (note that multiple Arguments are supported by enclosing your `@GlitrArgument` annotations in an `@GlitrArguments` container). 
```java
@GraphQLDescription("Where it all begins.")
public class Root {

    @Argument(name = "someDomainObject", type = String.class , nullable = true)
    private SomeDomainObject someDomainObject;

    public SomeDomainObject getSomeDomainObject() {
        return someDomainObject;
    }
```

The other GraphQL Operation, `mutation`, works similarly. Here, the `@GlitrArgument` annotation defines the input fields that are used during persistence and the getter is responsible for first persisting the object, then calling the requisite data fetcher required to retrieve the response requested by the client.
```java
@GraphQLDescription("Where to persist something.")
public class MutationType {

    @Argument(name = "input", type = SomeMutationInput.class, nullable = false)
    public SomeMutationPayload getSomeMutation(DataFetchingEnvironment env) {
        SaveSomethingFunc mutation = new SaveSomethingFunc();
        MutationDataFetcher mutationDataFetcher = new MutationDataFetcher(SomeMutationInput.class, new SomeValidator(), mutation);
        return (SomeMutationPayload) mutationDataFetcher.get(env);
    }
}
```

Included below is a dummy domain implementation to complete the example and illustrate what one might look like. Specifics are left at the discretion of your particular needs and implementation.
```java
public class SaveSomethingFunc implements RelayMutation<SomeMutationInput, SomeMutationPayload> {

    public SomeMutation call(SomeMutationInput mtnInput, DataFetchingEnvironment env) {
        SomeDomainObject someDomainObject = persist(mtnInput);
        return new SomeMutationPayload().setSomeDomainObject(someDomainObject);
    }

    public SomeDomainObject persist(SomeMutationInput mtnInput) {
        // persistenc logic goes here
    }
}
```

```java
public class SomeMutationPayload extends RelayMutationType {

    private SomeDomainObject someDomainObject;

    public SomeDomainObject getSomeDomainObject() {
        return someDomainObject;
    }

    public SomeMutationPayload setSomeDomainObject(SomeDomainObject someDomainObject) {
        this.someDomainObject = someDomainObject;
        return this;
    }
}
```

```java
public class SomeMutationInput extends RelayMutationType {

    private SomeMutation someMutation;

    public SomeMutation getVideo() {
        return video;
    }

    public SomeMutationInput setSomeDomainObject(VideoMtn someMutation) {
        this.someMutation = someMutation;
        return this;
    }

    public static class SomeMutation {

        private String someValue;

        public String getSomeValue() {
            return someValue;
        }

        public SomeMutation setSomeValue(String someValue) {
            this.someValue = someValue;
            return this;
        }
    }
}
```