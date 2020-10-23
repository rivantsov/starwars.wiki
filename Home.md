(in progress)

## StarWars Example - Step-by-step guide to NGraphQL
  *A step-by-step guide to building a GraphQL API in .NET with [NGraphQL](https://github.com/rivantsov/ngraphql)*
  
### Welcome to GraphQL on .NET
Welcome to the exciting world of GraphQL! In this guide we will be building a GraphQL API for a simple Star Wars application. Star Wars theme is widely used as a reference sample in guides and documentation. Most GraphQL implementations provide a sample Star Wars API. So does _NGraphQL_.
A few helpful links first: 

[GraphQL Official Specification](https://spec.graphql.org/June2018/)

[Learn GraphQL](https://graphql.org/learn/)

Use these documents to check on particular GraphQL aspects that we will be talking about below. There are plenty of other guides, articles, blog posts about GraphQL - use them to learn more about GraphQL, what it is and what's is it good for. 

_NGraphQL_ is not the first implementation of GraphQL for .NET, there are others - see the links at the bottom of [NGrapQL home page](https://github.com/rivantsov/ngraphql). The ultimate goal of this sample project and this guide is show you that _NGraphQL_ is a real thing, **it can be used to build large APIs for complex real-world applications**. It provides a real .NET-style development path - everything is strongly-typed, managed, properly contained within clearly identified scopes (not registered in world-big containers). It provides excellent performance, implements all extended features of the specification (introspection, directives, parallel execution, etc). 

**We would abstain from criticizing other solutions - explore all, compare, decide for yourself. Our goal here is show that _NGraphQL_  is an excellent platform for building GraphQL APIs in .NET. **   

### Step 0 - the application
Before we start with GraphQL API, we need to have an application. That's not a problem in real world cases, as application usually already exists and is doing someting useful - and the task is build an API that exposes it to the users and external API clients. NGraphQL is an app-first library - you build an API on top of the existing app. 

So we need an app - a set of classes that describe the data model, the Star Wars world, repositories (or equivalent) holding the data etc. From the existing sample implementations out there we can derive the following applicaiton model. There are Episodes (movies), Starships, Humans and Droids (with common interface Character); there are also episode reviews, with star ratings and comments. Humans have friends (characters - droids or humans), and also associated starships that they piloted. 

We model these concepts with simple types/classes in the [Types folder](https://github.com/rivantsov/starwars/tree/master/StarWars/Types). 

One thing to notice is that episodes (movies) are encoded as c# _enum_: 

```c#
/// <summary>The episodes in the Star Wars trilogy</summary>
public enum Episode {
  /// <summary>Star Wars Episode IV: A New Hope, released in 1977. </summary>
  Newhope,
  
  /// <summary>Star Wars Episode V: The Empire Strikes Back, released in 1980. </summary>
  Empire,
  
  /// <summary>Star Wars Episode VI: Return of the Jedi, released in 1983. </summary>
  Jedi
}
```

It seems like a strange choice to use enum here, but that's how it's done in other examples out there, Episode is a GraphQL enum, so we just follow the trend. The type and all values have XML comments - these will appear in the final GraphQL schema document as descriptions of the corresponding enum and values. NGraphQL allows you to use the c# enum directly in the GraphQL API definition - you just register it with API - and it will appear there along with Xml comments/descriptions. 

We also define another enum _Emojis_ that we add to 'standard' Star Wars schema, just to show one important case - multi-valued enums:

```c#
  [Flags]
  public enum Emojis {
    None = 0, 

    Like = 1, 

    Dislike = 1 << 1,

    Smile = 1 << 2, 

    Excited = 1 << 3,

    Bored = 1 << 4,
  }
```
This is a c# 'flags' enum, a concrete value may have multiple values/flags set. The _Review_ class has a field of this type to allow reviewer to add emoji icons to the review: 

```c#
 public class Review {
    public Episode Episode;
    public int Stars;
    public string Commentary;
    public Emojis Emojis; 
  }
```

The multi-valued enums in GraphQL are represented as arrays of values (names or quoted strings in Json). We will show how _NGraphQL_ handles the conversion automatically between c# enums and their GraphQL representations in input/output streams.  
Other than that remark, there is nothing unusual in our application model definition - just regular data classes. We will call them _Entities_ - the data objects of the application to distinguish from types that will be used to define the GraphQL API.

We intentionally do not match exactly the application model to the model of the GraphQL API that we try to build - and API models of other implementations - just to show that they do not need to match exactly, as it is the case with real world APIs. For example, Character is a class, not interface like in other GraphQL sample APIs; we will define Character in our GraphQL API. 

We define the _StarWarsApp_ class that represents the application. It holds the collections of objects (Characters, Sharships, Reviews) that contain the actual data. It also defines methods that define the programming API. We create the sample data when we create the instance of the _StarWarsApp_ class. 

Finally, we place all these types into a separate _StarWars_ project - this is our core application. Note that this app does not reference _NGraphQL_ library - it is the app, no GraphQL stuff yet; this will be added in a separate API project.  

### StarWars API - what we try to build
Before we actually start building the API, we would like to show what the end result looks like - this will make it easier to follow the building steps. The GraphQL defines its own Interface Definition Language (IDL), and I would insist that this is a different Language, from the language we use for queries at execution time; they look similar but these two are distinct languages. 

A GraphQL API is completely described by the Schema document (well, almost completely). Here is the schema for the Star Wars GraphQL API that we are building. 

```graphql
# StarWars Schema

scalar Double
scalar ID
scalar DateTime
scalar Date
scalar Time
scalar Uuid


"The episodes in the Star Wars trilogy"
enum Episode {

  "Star Wars Episode IV: A New Hope, released in 1977."
  NEW_HOPE

  "Star Wars Episode V: The Empire Strikes Back, released in 1980."
  EMPIRE

  "Star Wars Episode VI: Return of the Jedi, released in 1983."
  JEDI
}


"Units of length or height."
enum LengthUnit {

  "The standard unit around the world."
  METER

  "Primarily used in the United States."
  FOOT
}


"""
Encodes emoji(s) accompanying review. This enum is added to demonstrate use of multi-valued (Flags)
            enums in NGraphQL
"""
enum Emojis {
  LIKE
  DISLIKE
  SMILE
  EXCITED
  BORED
}


"A character from the Star Wars universe"
interface Character {

  "The ID of the character"
  id: ID!

  "The name of the character"
  name: String!

  "The friends of the character or an empty list if they have none"
  friends: [Character!]!

  "The movies this character appears in"
  appearsIn: [Episode!]!
}


"The input object sent when someone is creating a new review"
input ReviewInput {

  "0-5 stars"
  stars: Int!

  "Comment about the movie; optional"
  commentary: String!
  emojis: [Emojis!]!
}

union SearchResult = Human | Droid | Starship


"A humanoid creature from the Star Wars universe"
type Human implements Character {

  "Height in the preferred unit; default is meters"
  height (unit: LengthUnit! = METER): Float

  "The ID of the human"
  id: ID!

  "What this human calls themselves"
  name: String!

  "This human's friends or an empty list if they have none"
  friends: [Character!]!

  "The movies this human appears in"
  appearsIn: [Episode!]!

  "The home planet of the human or null if unknown"
  homePlanet: String

  "Mass in kilograms or null if unknown"
  mass: Float

  "A list of starships this person has piloted or an empty list if none"
  starships: [Starship!]!
}


"An autonomous mechanical character in the Star Wars universe"
type Droid implements Character {

  "The ID of the droid"
  id: ID!

  "What others call this droid"
  name: String!

  "This droid's friends or an empty list if they have none"
  friends: [Character!]!

  "The movies this droid appears in"
  appearsIn: [Episode!]!

  "This droid's primary function"
  primaryFunction: String!
}

type Starship {

  "Length of the starship along the longest axis"
  length (unit: LengthUnit! = METER): Float

  "The ID of the starship"
  id: ID!

  "The name of the starship"
  name: String!
  coordinates: [[Float!]]
}


"Represents a review for a movie"
type Review {

  "The movie"
  episode: Episode!

  "The number of stars this review gave 1-5"
  stars: Int!

  "Comment about the movie"
  commentary: String!
  emojis: [Emojis!]!
}

type Query {
  starship (id: ID!): Starship!
  characters (episode: Episode!): [Character!]!
  character (id: ID!): Character!
  reviews (episode: Episode!): [Review!]!
  search (text: String!): [SearchResult!]!
  episodes: Episode!
  starships: [Starship!]!
}

type Mutation {
  createReview (episode: Episode!, reviewInput: ReviewInput!): Review!
}

type Schema {
  query: Query
  mutation: Mutation
}
```

This schema document was generated by the already constructed app that we are building now. This is a bit of a cheating, just for illustration purposes. In the real life you won't start with a schema - you start with an application. You might hand-write the API description as GraphQL schema to serve as a guiding target, and that's what we pretend to be doing here. 

> **Schema-first vs Code-first**. Many existing GraphQL implementations provide so-called schema-first scenario - when you generate (almost) entire API code from the schema document. _NGraphQL_ does not support this - and this is by design. It turns out to construct a GraphQL API on top of the existing application you have to define many c# aspects (types, mappings, settings) that simply cannot be derived from a GraphQL schema. Rather, it is these c# assets that completely define the API schema (and its document). It is more straightforward process to start building these assets and then get the final schema document from the implementation.

Let's briefly discuss what is in the document above. It starts with listing of Scalar types - no all of them, but only custom ones that the application (or underlying library) added to the standard list described in the spec. _NGraphQL_ defines the following: _Double_, _ID_, _DateTime_, _Date_, _Time_, _Uuid_.

We see three Enum types, an interface, one input type _ReviewInput_ (will be used to submit new review), followed by GraphQL object types: _Human_, _Droid_, _Starship_, _Review_. These object types represent our application's data classes. 

At the end we see special _GraphQL_ types: _Query_, _Mutation_ and _Schema_. The _Query_ type defines all top-level read operations for the API. We can get startships, characters (humans and droids) - either all or single by Id. We can get reviews for an episode, episode list. Finally, there is a _search_ method - it returns humans, droids and starships with names matching the search test. The return type is a union list, and the union type _SearchResult_ is defined in the document as well.      


### Building GraphQL API - general process outline
Now having an app, we can start building a GraphQL API for it. We want to expose for reading all of the entities in the underlying application model - Sharships, Humans, Droids, Reviews. We would like to also provide a method (mutation) for adding a review for an episode. 

Our high-level plan is the following: 
1. Define all necessary GraphQL data types that represent the app data.
1. Define the top-level methods in Query and Mutation GraphQL types, using special IQuery and IMutation interfaces; 
1. Define the API module, and register all types defined in previous steps, so that they are included into the final model. We will define mappings (entity <-> GraphQL type) in this step, and define and map the resolver methods. 
1. Define the top-level _StarWarsApi_ class representing the entire GraphQL API and register the API module with it 

At this point we have the API definition ready. We can start a GraphQL server and provide it with the API definition. This server accepts GraphQL requests as .NET objects and returns responses as GraphQL objects as well. The response data is represented as trees of nested dictionaries. This server is not yet a Json-based Web/HTTP-enabled server; but it can be used in direct-call unit tests, to verify basic functionality. We will construct the HTTP server as a next step. 

To construct the HTTP server, we will add a reference to the _NGraphQL.Http_ package, and simply create an instanse of the Http server providing it with the plain server constructed in the previous step. We will hook this server with ASP.NET-core infrastructure to start the Web service. We can hit the GraphQL endpoint from a remote Http client; or we can play with the API using _Graphiql_ interactive testing tool. 
   
  
### GraphQL API - data model
The GraphQL API is defined by a set of _type_ definitions; you can see these types in the schema document printout. With _NGraphQL_ you define these types using .NET classes and interfaces that closely match what you see in the GraphQL schema (no lengthy expression chains to define a single field like in other .NET GraphQL solutions!). 

In the following sub-sections we will review different _kinds_ of GraphQL types and how we will use them in the API we build: 

#### Scalars


#### Enum 
GraphQL enums are represented directly by c# enums. You can make new enums, or you can directly use the enums from the applicaiton layer - that's what we gonna do in our Star Wars API. We will use _Episode_, _LengthUnit_, _Emojis_ defined in the app. 

GraphQL enums look quite differently from c# enums. The values are ALL_CAPS style; in the output JSON data, enum values are represented as quoted string constants. Luckily, _NGraphQL_ handles the conversion automatically. For the _Episode.NewHope_ c# value will be translated to/from "NEW_HOPE" constant. The other nice feature is Xml comments handling - they will be automatically attached as descriptions to the GraphQL enum definition.

There is an important case with GraphQL enums - multi-valued fields, these are often used in samples and documentation. They are defined as arrays of enums. The direct equivalent of this concept is c# _Flags_ enums, decorated with _FlagsAttribute_ with each value explicitly assigned a single-bit integer constant. The _NGraphQL_ engine helps here as well - all c# enums marked as Flags are automatically translated to enum arrays in field and argument definitions. 

To sum it up, it appears we do not need to do anything extra with enums - we will use them as-is in the GraphQL API.

#### Object type
These are the main data container types, they are used to return complex data in response from the server. 

#### Input type

#### Interface 

#### Union


### Query and Mutation types

### API Module - registration and mappings

(to be completed)

