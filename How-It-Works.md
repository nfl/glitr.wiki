## Contents

1. [[What is a GraphQL Schema?|how-it-works#what-is-a-graphql-shema]]
2. [[What is the TypeRegistry?| how-it-works#what-is-the-typeregistry]]
3. [[What are the annotations for?| how-it-works#what-are-the-annotations-for]]

## What is a GraphQL Schema?
The GraphQL Schema is the graphical representation of the domain that will be exposed by GraphQL for `query` and `mutation` Operations. It's worth noting that, while this is how data is exposed, it need not be how it is persisted. This decoupling is one of the major advantages of GraphQL.

## What is the TypeRegistry?
The GLiTR type registry is really the foundational element of the entire library. It is where the bulk of the work is done and largely what drives this framework.

## The DataFetchers

***CompositeDataFetcher***: Chain of Responsibility pattern for the servicing of a request, the CompositeDataFetcher will pass a request along a sequential list of DataFetchers until it handled. This implementation allows one or more DataFetchers to serve as a backup (e.g. if the element isn't found try this other DataFetcher that fetches from another source) as well as creates a more lenient system if if multiple ways of fetching have been defined but only one was intended such as when an Annotation is present for which there is an Annotation based DataFetcher defined and the developer seeks to override it's behavior without removing the Annotation.

***OverrideDataFetcher***: TODO

***MutationDataFetcher***: DataFetcher used when GraphQL operation is a mutation.

***BatchedCompositeDataFetcher***: The only difference with CompositeDataFetcher is it implements the BatchedDataFetcher interface to be picked up by the BatchedExecutionStrategy.

## What are the annotations for?

***GlitrArgument***: Identifies and defines the GraphQL arguments available for a given field. These are what can be used when querying said field.

***GlitrArguments***: A container for the GlitrArgument annotation, allowing multiple arguments for a given field.

***GlitrDescription***: Allows for a string description that'll be exposed in the GraphQL schema. This is a great way to describe and document right within a codebase.

***GlitrForwardPagingArguments***: Enables paging for given field, exposing pageInfo to clients.

***GlitrIgnore***: Marks a field to be ignored during schema creation. Useful for internal variables that shouldn't litter the schema.

***GlitrNonNull***: Denotes a field that is not optional.