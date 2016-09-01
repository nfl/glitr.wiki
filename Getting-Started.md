## Contents

1. [[Getting The Binaries|getting-started#getting-the-binaries]]
2. [[The Code|getting-started#the-code]]
3. [[Building|getting-started#building]]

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

### The Code

```java
return GlitrBuilder.newGlitrWithRelaySupport()
        .withNodeFetcherService(nodeFetcherService)
        .withQueryRoot(new Viewer())
        .withMutationRoot(new MutationType())
        // add potential custom data fetchers
        .addCustomDataFetcherFactory(SomeAnnotation.class, someAnnotationBasedDataFetcherFactory)
        .build();
```

```java
@GraphQLDescription("Global node. Entry point needed for Relay.")
public class Viewer {
    public Root getViewer(DataFetchingEnvironment environment) {
        return new Root();
    }
}
```

```java
@GraphQLDescription("Where it all begins.")
public class Root {

    @Argument(name = "someDomainObject", type = String.class , nullable = true)
    private SomeDomainObject someDomainObject;

    public SomeDomainObject getSomeDomainObject() {
        return someDomainObject;
    }
```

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

### Building

To build:

```
$ git clone git@github.com:NFL/glitr.git
$ cd glitr/
$ ./gradlew build
```