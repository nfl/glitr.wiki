## Contents

1. [[Getting The Binaries|getting-started#getting-the-binaries]]
2. [[Hello World|getting-started#the-code]]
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

todo

### Building

To build:

```
$ git clone git@github.com:NFL/glitr.git
$ cd glitr/
$ ./gradlew build
```