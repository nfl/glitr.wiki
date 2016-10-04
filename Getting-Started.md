## Contents

1. [[Getting The Binaries|getting-started#getting-the-binaries]]
2. [[Hello World|getting-started#hello-world]]
3. [[Build It|getting-started#build-it]]
4. [[Running the tests|getting-started#running-the-tests]]

#Getting Started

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

### Hello World

This is the famous "hello world" in graphql-java with GLiTR:

```java
import com.nfl.glitr.graphql.Glitr;
import com.nfl.glitr.graphql.GlitrBuilder;
import com.nfl.glitr.graphql.domain.graph.annotation.GlitrDescription;
import graphql.GraphQL;
import graphql.schema.DataFetchingEnvironment;

import java.util.Map;

public class HelloWorld {

    public static void main(String[] args) {

        Glitr glitr = GlitrBuilder.newGlitr()
                .withQueryRoot(new Root())
                .build();

        GraphQL graphQL = new GraphQL(glitr.getSchema());

        Map<String, Object> result = (Map<String, Object>) graphQL.execute("{hello}").getData();

        System.out.println(result);
        // Prints: {hello=World!}
    }

    @GlitrDescription("Where it all begins.")
    public static class Root {

        public String getHello(DataFetchingEnvironment environment) {
            return "World!";
        }
    }
}
```

### Build it

To build:

```
$ git clone git@github.com:NFL/glitr.git
$ cd glitr/
$ ./gradlew build
```

### Running the tests

```
$ ./gradlew test
```
