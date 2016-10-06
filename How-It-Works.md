## Contents

1. [[What is a GraphQL Schema?|how-it-works#what-is-a-graphql-shema]]
2. [[What is the TypeRegistry?| how-it-works#what-is-the-typeregistry]]
3. [[What are the annotations for?| how-it-works#what-are-the-annotations-for]]

## What is a GraphQL Schema?
The GraphQL Schema is the graphical representation of the domain that will be exposed by GraphQL for `query` and `mutation` Operations. It's worth noting that, while this is how data is exposed, it need not be how it is persisted. This decoupling is one of the major advantages of GraphQL.

## What is the TypeRegistry?
The GLiTR type registry is really the foundational element of the entire library. It is where the bulk of the work is done and largely what drives this framework. The type registry is essentially a map of Java Classes to `GraphQLType`. It uses reflection to analyze the domain (starting with the Object passed to the `withQueryRoot` method when building a new `Glitr` Object using `GlitrBuilder`), completing two passes over the graph to build the map in its entirety.

The need for the second pass has to do with the cyclical nature of most graphs. In order to avoid cyclical references breaking the system, when one is encountered, a placeholder `GraphQLTypeReference` is created and then subsequently replaced on the next pass as the required types for the creation of the real Object become available.

To analyze the domain, `TypeRegistry` uses reflection to find the getters (with a sanitization check done to include boolean getters beginning with `is`), then uses the return type to either create the associated `GraphQLType` - and add it to the map - or inspect that Object, repeating the process. This is carried out for inputs (mutations) and outputs (queries), the end result being a GraphQL schema with DataFetchers mapped to their appropriate fields.

## The DataFetchers

***CompositeDataFetcher***: Chain of Responsibility pattern for the servicing of a field resolve, the `CompositeDataFetcher` will pass a request along a sequential list of DataFetchers until it is handled. This implementation allows one or more DataFetchers to serve as a backup (e.g. if the element isn't found try this other DataFetcher that fetches from another source) as well as creates a more lenient system if if multiple ways of fetching have been defined but only one was intended such as when an Annotation is present for which there is an Annotation based DataFetcher defined and the developer seeks to override it's behavior without removing the Annotation.

***OverrideDataFetcher***: See [[Override data fetcher outside the schema definition class|manual#override-data-fetcher-outside-the-schema-definition-class]]. It overrides whatever default data fetcher was provided by being ran first.

***RelayMutationDataFetcher***: DataFetcher used when GraphQL operation is a relay mutation.

***BatchedCompositeDataFetcher***: The only difference with `CompositeDataFetcher` is it implements the `BatchedDataFetcher` interface to be picked up by the `BatchedExecutionStrategy`.

## What are the annotations for?

***@GlitrArgument***: Identifies and defines the GraphQL arguments available for a given field. These are what can be used when querying said field.

***@GlitrArguments***: A container for the `@GlitrArgument` annotation, allowing multiple arguments for a given field.

***@GlitrDescription***: Allows for a string description that'll be exposed in the GraphQL schema. This is a great way to describe and document right from the code.

***@GlitrForwardPagingArguments***: Enables paging for given field, exposing `Connection` type and `pageInfo` attribute to clients.

***@GlitrIgnore***: Marks a field to be ignored during schema creation. Useful for internal variables that shouldn't litter the schema.

***@GlitrNonNull***: Denotes a field that is not optional.