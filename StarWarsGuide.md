**(under construction)**

# Star Wars Sample GraphQL API - a guide to NGraphQL
  *A developer's guide to building a GraphQL API in .NET with [NGraphQL](https://github.com/rivantsov/ngraphql)*
  
## Welcome to GraphQL on .NET
Welcome to the exciting world of GraphQL! In this guide we will be building a GraphQL API for a simple Star Wars application. Star Wars theme is widely used as a reference sample in guides and documentation. Most GraphQL implementations provide a sample Star Wars API. So does _NGraphQL_.
_NGraphQL_ is a modern, high-performance framework for implementing GraphQL servers on .NET platform. 

This Guide provides detailed information and instructions on building a GraphQL API using a simple Star Wars application as an example. 

Use the following links to check on specific features of GraphQL protocol:  

[GraphQL Official Specification](https://spec.graphql.org/June2018/)

[Learn GraphQL](https://graphql.org/learn/)

## Step 0 - the application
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

## StarWars API - what we try to build
Before we actually start building the API, we would like to show what the end result looks like - this will make it easier to follow the steps. Here is the schema document for the Star Wars GraphQL API that we are building. 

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
  commentary: String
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

This schema document was generated by the already finished app that we are building now. This is a bit of a cheating, but we do this just for illustration purposes. In the real life you won't start with a schema - you start with an application. You might hand-write the API description as GraphQL schema to serve as a guiding target, and that's what we pretend to be doing here. 

> **Schema-first vs Code-first**. Many existing GraphQL implementations provide so-called schema-first scenario - when you generate (almost) entire API code from the schema document. _NGraphQL_ does not support this - and this is by design. It turns out to construct a GraphQL API on top of the existing application you have to define many c# aspects (types, mappings, settings) that simply cannot be derived from a GraphQL schema. Rather, it is these c# assets that completely define the API schema (and its document). It is more straightforward process to start building these assets and then get the final schema document from the implementation.

Let's briefly discuss what is in the document above. It starts with listing of Scalar types - no all of them, but only custom ones that the application (or underlying library) added to the standard list described in the spec. _NGraphQL_ defines the following: _Double_, _ID_, _DateTime_, _Date_, _Time_, _Uuid_.

We see three Enum types, an interface, one input type _ReviewInput_ (will be used to submit new review), followed by GraphQL object types: _Human_, _Droid_, _Starship_, _Review_. These object types represent our application's data classes. 

At the end we see special _GraphQL_ types: _Query_, _Mutation_ and _Schema_. The _Query_ type defines all top-level read operations for the API. We can get startships, characters (humans and droids) - either all or single by Id. We can get reviews for an episode, episode list. Finally, there is a _search_ method - it returns humans, droids and starships with names matching the search test. The return type is a union list, and the union type _SearchResult_ is defined in the document as well.
  
## GraphQL API - data model
The GraphQL API is defined by a set of type definitions; you can see these types in the API Schema document. With _NGraphQL_ you define these types using .NET classes and interfaces that closely match what you see in the GraphQL schema (no lengthy expression chains to define a single field like in other .NET GraphQL solutions!). 

In the following sections we will discuss how the _GraphQL_ API elements are defined through c# declarations and code. All of the c# types defining the GraphQL types are in [this folder](https://github.com/rivantsov/starwars/tree/master/StarWars.Api/Types).

Before we can start coding the API classes in our GraphQL API project, we need to add a reference to _NGraphQL_ nuget package. Once it's done, we need to add a reference to the namespace:

```c#
using NGraphQL.CodeFirst;
```  

Most of the types you need to define the API model are in this namespace.

### Enums 
GraphQL enums can be represented directly by c# enums. You can make new enums, or you can directly use the enums from the applicaiton layer - that's what we gonna do in our API. We will use _Episode_, _LengthUnit_, _Emojis_ defined in the app and register them directly with the API definition. 

GraphQL enums (in schema and queries) look quite differently from c# enums. The values are ALL_CAPS style; in the output JSON data, enum values are represented as quoted string constants. Luckily, _NGraphQL_ handles the conversion automatically. For the _Episode.NewHope_ c# value will be translated to/from "NEW_HOPE" constant. The other nice feature is Xml comments handling - they will be automatically attached as descriptions to the GraphQL enum definition.

There is an important case with GraphQL enums - multi-valued fields, these are often used in samples and documentation. They are defined as arrays of enums. The direct equivalent of this concept is c# _Flags_ enums, decorated with _FlagsAttribute_ with each value explicitly assigned a single-bit integer constant. The _NGraphQL_ engine helps here as well - all c# enums marked as Flags are automatically translated to enum arrays in field and argument definitions. 

### Object types
These are the main data container types, they are used to return complex data in response from the server. We have _Human_, _Droid_, _Starship_, _Review_ data types in out app. To expose them as GraphQL types, we need to define c# classes with similar names and properties. Here is how we define a class for a _Sharship_ app type: 

```c#
  /// <summary>A starship. </summary>
  [ObjectType]
  public class Starship_ {
    /// <summary>The ID of the starship </summary>
    [Scalar("ID")]
    public string Id { get; set; }

    /// <summary>The name of the starship </summary>
    public string Name { get; set; }

    /// <summary>Length of the starship, along the longest axis </summary>
    [GraphQLName("length")]
    public float? GetLength(LengthUnit unit = LengthUnit.Meter) { return default; }

    /// <summary> </summary>
    [Null] public float[][] Coordinates;
  }
```

First thing to notice - we see a lot of Xml comments - these will appear as descriptions in the GraphQL schema document. 

> Make sure you **enable generation of XML documentation file in project properties** if you want _NGraphQL_ to find Xml comments and copy them into GraphQL descriptions. 

The class is decorated with the \[ObjectType\] attribute - this is to distinguish it from input type classes discussed later. The class name ends with underscore (_) character - to avoid collision with the _Starship_ class defined in the application. This character will be automatically stripped by _NGraphQL_ engine. You can use the same name, this class is in a different namespace than application's _Starship_ class, but we prefer and recommend this approach with extra underscore for GraphQL types, to avoid occasional name collisions and confusion. We follow this convention for all types in our API.

As for the names of the fields/properties, these will be automatically converted to camelCase. You can explicitly specify the name of any type, field or argument using GraphQLName attribute - like for _GetLength_ method above. 

Next is the _Id_ property with the _Scalar_ attribute. _NGraphQL_ engine maps primitive types to scalars automatically, choosing the best match. But in case of the _Id_ property, the default mapping would be to String scalar type. But what we need it to map it to a special string-like scalar defined by the [_Relay_](https://relay.dev/docs/en/introduction-to-relay) library. _ID_ is simply a string that is used as a key and therefore has a promise of uniqueness between objects. With the _Scalar_ attribute we can designate a specific scalar among defined by the system.  
 
GraphQL schema is explicit about nullability of fields. _NGraphQL_ assumes that value types and strings are non-nullable by default - unless you add a \[Null\] attribute, like in _Coordinates_ field; this marks field type as nullable. Nullable value types like _float?_ (return type of _GetLength_) are mapped to nullable GraphQL types (without ! decorator), you do not need to add _Null_ attribute for these types.

Finally let's look at _GetLength_ method. GraphQL allows Object type fields to have arguments; these are expressed as c# methods in the definition class. All the elements of c# method will be translated into the field definition in GraphQL type, including argument type and default value. The body of the method should always be 'return default;' - this is an abstract declaration. 

You may ask - why not declare the method and class as abstract, and have no body. We actually cannot do this, due to some internal mechanics. 

One important thing to remember about object type classes like *Starship_* above is that 

>  __Object Type classes are never instantiated__ 
    
Their only role is to describe the GraphQL type, outline its 'shape'. Your code or NGraphQL engine will never create an object of this type. The object types in GraphQL are used only as return values in API responses - but they are never returned as a whole object, only as a subset of key-value pairs as specified in the selection subset in the query. 

So if these classes are never instantiated, we could make them abstract, right? There is one limiting case preventing us from declaring the class abstract. Later, we will need to define the mapping of this type to the application's _Starship_ type. These mappings use LINQ expressions with a _new_ operator, and this would cause compiler error if the class is abstract. So we have to use non-abstract classes, and use return-default bodies in all methods; these bodies will never be actually executed. 

Let's go back to the _GetLength_ method. If it has no real body, how is it invoked then? The actual executed method is the resolver that we will discuss later. _NGraphQL_ engine will find a resolver method with the same name and will use it at runtime as actual implementation. Here we rely on default match by name - there is a resolver method _GetLength_ in one of the resolver classes. You can specify the method name explicitly using the \[Resolver(methodName)\] attribute. See the [Human.Friends field/method](https://github.com/rivantsov/starwars/blob/master/StarWars.Api/Types/Human_.cs) as an example. 

> Note: **You CAN register an application-defined type directly as GraphQL type**, without defining a GraphQL class for it - if this type has only properties, no methods. In this case you map it to itself in the API Module constructor, after registering it. 

### List types
GraphQL specification defines lists as a separate type kind. The API may have lists of anything - scalars or other types. To define a list-type field (or argument/parameter) in c# mirror class, you just use an array or _IList<>_ of the desired type - it will be matched to a List GraphQL type.
So c# member declaration 

```c#
    IList<ICharacter_> Friends { get; }  // c#
```
will produce the following field in GraphQL schema: 

```graphql
  friends: [Character!]!
```
> __Important: use interface _IList<T>_, not class _List<T>_ - the engine will throw error at startup__
 
Notice the exclamation mark inside the brackets - it signals that list elements are not null. GraphQL allows lists that can contain nulls and it can be expressed in type reference. To explicitly express this in c#, you can use \[WithNulls\] attribute on the field. 
 

You can define higher rank lists (lists of lists) in a similar manner, but we recommend using c# arrays for this: 
```c#
    // c#
    [Null] public float[][] Coordinates;
```
maps into
```graphql
  # GraphQ
  coordinates: [[Float!]]
```

### Input types
GraphQL defines a separate _Input_ type kind for data objects that are sent to the API as input. These types are very similar to Object types, with a few restrictions: input types cannot have fields with parameters, and they cannot use Object types as field types. 

We have one input type in our API - _ReviewInput_; it is used in mutation method to submit a new review for a movie.

```c#
  /// <summary>The input object sent when someone is creating a new review </summary>
  [InputType, GraphQLName("ReviewInput")] //example of explicit name assignment
  public class ReviewInput_ {

    /// <summary>0-5 stars </summary>
    public int Stars;

    /// <summary>Comment about the movie, optional </summary>
    [Null]
    public string Commentary;

    public Emojis Emojis; 
  }
```

The only difference with the Object type class is the attribute \[InputType\]. Notice the \[Null\] attribute on _Commentary_ field - this will result in a nullable string type in GraphQL model (without !), while other fields are non-nullable:
 
```graphql
"The input object sent when someone is creating a new review"
input ReviewInput {

  "0-5 stars"
  stars: Int!

  "Comment about the movie, optional"
  commentary: String
  emojis: [Emojis!]!
}
```

### Interface types
GraphQL defines the concept of an interface type, which is very similar to interfaces in c# and other languages. We need to define the _Character_ interface, which will declare some common fields between _Human_ and _Droid_ types. We do not have this interface in our application (we have base class _Character_ instead); but we can add it in our API: 

```c#
  /// <summary>A character from the Star Wars universe </summary>
  public interface ICharacter_ {

    /// <summary>The ID of the character </summary>
    [Scalar("ID")]
    string Id { get; set; }

    /// <summary>The name of the character </summary>
    string Name { get; set; }

    /// <summary>The friends of the character, or an empty list if they have none </summary>
    IList<ICharacter_> Friends { get; }

    /// <summary>The movies this character appears in </summary>
    IList<Episode> AppearsIn { get; }
  }
```
We do not need any 'kind' attribute on interface definition unlike object or input types; _NGraphQL_ will recognize it as a GraphQL interface when we register it. The interface name will be _Character_ - the engine will strip off the initial 'I' and the ending undescore, to follow the GraphQL conventions. Now we can use the interface in Object type classes declarations: 

```c#
  [ObjectType]
  public class Human_ : ICharacter_ { // ...
```
 
The engine will list this interface in the 'implements' clause of the type declaration in the schema document. Once we declare an interface, we can use it as field type in object types.  
 

### Union types
The GraphQL concept of the _Union_ type is a bit foreign to c#, there is no direct match in .NET type system. _NGraphQL_ uses a predefined base generic type _Union_ to let you define unions like this: 

```c#
  public class SearchResult_ : Union<Human_, Droid_, Starship_> { }
```

There are overloads of _Union_ base type with up to 8 generic arguments.  


## Defining top-level types: Query, Mutation, Schema
Now, having defined add data 'container' types, we are ready to define the special top-level GraphQL types: Query, Mutation, Schema. 

> GraphQL specification also defines _Subscriptions_ type - for bi-directional communications. _NGraphQL_ supports this concept, but does not provide (yet) the implementation of the bi-directional API. 

The _Query_ and _Mutation_ types are reserved for defining the operations - the top-level API methods that provide the actual access points. The _Query_ lists read operations, while _Mutation_ contains update actions. 

> Note that it's not required that these top-level types have these names - it is just a convention; their role is identified by the designation of the _query_ and _mutation_ fields in the _Schema_ type. 

With _NGraphQL_ we define query and mutation types as c# interfaces marked with corresponding attributes: 

```c#
  [Query]
  interface IStarWarsQuery {

    [Resolver("GetEpisodes")]
    Episode Episodes { get; }

    [Resolver("GetStarships")]
    IList<Starship_> Starships { get; }

    [GraphQLName("starship")]
    Starship_ GetStarship([Scalar("ID")] string id);

    [GraphQLName("characters")]
    IList<ICharacter_> GetCharacters(Episode episode);

    [GraphQLName("character")]
    ICharacter_ GetCharacter([Scalar("ID")] string id);

    [GraphQLName("reviews")]
    IList<Review_> GetReviews(Episode episode);

    [Resolver(nameof(StarWarsResolvers.Search))]
    IList<SearchResult_> Search(string text);
  }

  [Mutation]
  public interface IStarWarsMutation {
    Review_ CreateReview(Episode episode, ReviewInput_ reviewInput);
  }
```

The names of the interfaces do not matter, they are used only as lists of members. All members (their derived fields) will appear in GraphQL schema in the _Query_ and _Mutation_ types. In fact, you can define and register multiple interfaces as queries (or mutations) - the engine will simply collect all member definitions from all of them. 

The members are either properties or functions; for a GraphQL field without arguments you can use either, but for field with arguments the method is the only choice. The _GraphQLName attribute is optional, you have to use it only if the field name is different from the c# member name. 

Most of the members have a \[Resolver(name)\] attribute; this is a designation of the method in the resolver class(es). The resolver method will provide the actual implementation of the field at runtime. We will discuss resolvers in the next section. Note that these interfaces have no actual implementations in c# - no classes that implement it. They are simply containers for metadata, and implementations are provided by the mapped resolvers - which in fact have a bit different signature. 

For the GraphQL top-level _Schema_ type we do not need to define anything c# - it will be generated by the engine automatically, as it has a fixed structure (well, almost fixed). 

## Resolvers
The resolver classes are containers for **resolvers** - the methods that implement the API logic. They handle the API to application interactions for non-trivial GraphQL fields and mutations. We create a single resolver class for our API: [StarWarsResolvers](https://github.com/rivantsov/starwars/blob/master/StarWars.Api/StarWarsResolvers.cs)

### Rules for resolver classes and instances
Here are some basic rules about resolver classes: 

* All mutations, top query operations and query fields with parameters must have resolver methods behind them. 

* **Not all fields need resolvers** - simple fields can be mapped directly to the properties of the corresponding entities (application types).  In this case the engine simply copies with necessary conversions the value from the application entity to the output stream, and it happens automatically. We will see how the object/entity mapping is configured in the next section, when we discuss API modules.
 
* You can define and register **multiple resolver classes**. Feel free to split the API logic between multiple classes.

* Resolver class must have a **default parameterless constructor**. The engine uses it to create an instance. 

* The resolver classes are **instantiated on a per-request basis** and their lifetime is limited to a single request. Resolver instances are never shared between requests. 

* A **resolver instance might be reused**, when the engine executes the methods within one query operation. Another case is a mutation - mutation operations are executed sequentially, so if the resolver methods reside in the same class, the same instance will be reused. 

* The execution engine might create **more than one instance of the same resolver class** when necessary - this happens when we execute a query with multiple operations. Following the GraphQL rules, the top-level query operations are executed in parallel, all at once. To provide the proper isolation and thread safety the engine creates an separate instance of a resolver class, even if it is the same class.

* You can implement the **initialization/completion logic** for a resolver class if it implements the _IResolverClass_ interface. Its _BeginRequest(IRequestContext)_ method is called right after the instance is created. The context parameter provides access to the request and to the global application instance

* One important observation. The resolver methods serve as a bridge between the GraphQL API layer and applicaton layer. When it comes to types used in parameters and return values, they operate almost exclusively in the application layer domain. **Complex, non-primitive object types and enums used in resolver methods are application types.**. So it is *Starhip*, not *Starship\_*. With few exceptions - input types and union types. The necessary conversions are done by the _NGraphQL_ engine.

### Resolver Methods Parameters
The resolver parameters must follow these rules: 
1. **The first parameter must be of type _IFieldContext_** - it provides the access to the current field and request execution context data.
2. Resolvers of fields defined on object types only: **the second parameter must match the parent type** - its type must be the entity type mapped to the object type returned by the field. 
3. The rest of the parameters must match the arguments of the field

Here is an example of a resolver method signature: 
```c#
    public float? GetHeight(IFieldContext fieldContext, Human human, LengthUnit unit) {
      // ...
    }
```
Notice that the parent type *Human* is not the API class with underscore-ending name *Human\_* - rather, it is the application-defined entity *Human*.  

### Return values of resolver methods
Here are the basic rules for return types of the resolvers, grouped by GraphQL field type kind:
* **Primitive types (Scalars)** - return CLR values as-is, the engine will make necessary conversions if necessary.
* **Enums** - Enum values in the output JSON stream are represented as string literals. The resolver should return the enum value, and the engine will convert it automatically. Enum arrays for \[Flags\] c# enums are mapped to Enum lists - the resolver should return the enum value (with multiple flags set), and the engine will convert it to array.
* **Interfaces** - the resolver method can return any type or Object, the engine will validate the actual returned object at runtime.
* **Unions** - the method should return an instance of the declared union API type, with actual object assigned to its _Value_ property. 
* **Object types** - the resolver should return the entity type (application data type) 
* **Lists** - the resolver must return either _List\<T\>_ or an array **T\[ \]** of element type. As for the element type, all previous rules apply. For higher rank arrays, return array of arrays: **T\[ \] \[ \] \[ \]** .

### Async resolver methods
You can define asynchronous resolver methods: 

```c#
    public async Task<Starship> GetStarshipAsync(IFieldContext fieldContext, string id) {
      await Task.Delay(10); 
      return _app.GetStarship(id);
    }
```

With an async resolver method, the entire call stack becomes async - because the _NGraphQL_ execution engine is fully async. 

### API Module - Types Registration and Mappings
_NGraphQL_ uses two-level modular API structure. The API is composed of multiple modules, each defining API elements for a separate applicaton area. This simplifies construction of large APIs. Other GraphQL implementation use somewhat similar technique called 'schema stitching'. 

In fact some of the core _NGraphQL_ functionality is provided by system modules automatically included in the final API. The standard and extended _Scalar_ definitions are provided by the Core module. The introspection functionality is implmented by Introspection module. 

We will create a single _StarWarsApiModule_, with all of the API definitions and resolver classes registered with it. We inherit our module class from the base class _GraphQLApiModule_ and do most of the registration in the consructor:

```c#
   public class StarWarsApiModule: GraphQLModule {
    public StarWarsApiModule(GraphQLApi api): base(api) {
      // Register types
      RegisterTypes(
        typeof(IStarWarsQuery), typeof(IStarWarsMutation),
        typeof(Episode), typeof(LengthUnit), typeof(Emojis),
        typeof(ICharacter_), typeof(Human_), typeof(Droid_), 
        typeof(Starship_), typeof(Review_), typeof(SearchResult_), typeof(ReviewInput_)
        );
      //resolvers
      RegisterResolvers(typeof(StarWarsResolvers));

      // map app entity types to GraphQL Api types
      MapEntity<Human>().To<Human_>(h => new Human_() {
        Mass = h.MassKg, 
      });
      MapEntity<Droid>().To<Droid_>();
      MapEntity<Starship>().To<Starship_>();
      MapEntity<Review>().To<Review_>();
      MapEntity<Character>().To<ICharacter_>();
      MapEntity<NamedObject>().ToUnion<SearchResult_>();      
    }   
  }
```

We do three things here: register all data model types, register resolvers, and map the applicaton entities to API data types. 
Types and resolver classes registration is straightforward - just calling the corresponding method. Let's discuss the mapping calls. 

The _MapEntity_ method maps the application entity *(Droid)* to the API class *(Droid\_)* representing the GraphQL Object type. The engine maps all matching properties by name. Whenever the resolver method returns an entity *Droid*, the engine uses mapping information to pickup the properties for the output selection set over *Droid\_* output type. 

In some cases mapping by name does not work, like with Mass/MassKg properties. In this case we provide mapping expressions to be used for the output property.

Overall, the mappings work together with resolvers - each field in the output Object type must have either mapping (default or with expression) or a resolver method. Otherwise the engine will indicate an error at initialization.  
  

### API Definition - StarWarsApi class
The final GraphQL API definition is represented by an API class - a subclass of the _GraphQLApi_. The main role of this class is to register all API modules that compose the API: 
 
```c#
  public class StarWarsApi: GraphQLApi {
    public readonly StarWarsApp App; 
    public readonly StarWarsApiModule MainModule; 

    public StarWarsApi(StarWarsApp app) {
      App = app; 
      MainModule = new StarWarsApiModule(this);
      this.RegisterModule(MainModule); 
    }
  }
```
We pass an instance of the app to the constructor and save it in the public field. Resolvers can reach this field - the engine provides them with the _StarWarsApi_ instance through context objects; the resolvers use the app object to access the actual data. The GraphQL API definition is completed, we are ready to start the server. 

Creating the API class completes the process of defining the GraphQL API. We now can use it in applications - to create the server instance and start serving the queries. 

### Starting GraphQL Server
Now having the Star Wars API defined, we can use it to create a server and start serving GraphQL queries:

```c#
  // at startup
  var app = new StarWarsApp();
  var api = new StarWarsApi(app);
  _server = new GraphQLServer(api); //save it in global singleton
  _server.Initialize();
```
To execute a query: 
```c#
  var req = new GraphQLRequest() { Query = "query { starships {name}}" };
  resp = await _server.ExecuteAsync(req);
  var data = resp.Data; // this is a name/value dictionary
  // don't forget to check resp.Errors
```
Note that this server is not the HTTP/Json enabled server. Its request and response are .NET objects, not JSON or Http request data. To server over HTTP, we need to instantiate the GraphQL HTTP server. But this server we created is enough to run unit tests against it. 

### Starting GraphQL Http Server
_NGraphQL_ provides a set of classes and support utilities for starting a Web-enabled GraphQL server on ASP.NET Core framework. The application need to reference the second nuget package _NGraphQL.Http_. Once the package is installed, the initialization and integration with ASP.NETCore infrastructure is straightforward: 

```c#
  // at startup
  var app = new StarWarsApp();
  var api = new StarWarsApi(app);
  var server = new GraphQLServer(api); 
  server.Initialize();
  Program.StarWarsHttpServer = new GraphQLHttpServer(server); //global singleton
```
and in startup class, Configure method: 
```c#
  public void Configure(IApplicationBuilder app) {
    app.UseGraphQLServer(Program.StarWarsHttpServer);
  }
```
In our Star Wars example we implement HTTP server as a simple console app. We will be running it as a backend server for the Graphiql UI client, that we will use to run sample queries interactively. There is one issue that we need to take care of. Graphiql UI is a web page that lives in a browser. The browser enforces cross-origin rules, so we need to add CORS allow-all policy to our API endpoint. This extra CORS code is quite simple, we use standard AspNetCore CORS package, so we will not go into details here.   

### Using Graphiql for interactive testing 
[Graphiql](https://www.gatsbyjs.com/docs/running-queries-with-graphiql/) is HTML/Js application that runs in browser and provides interactive UI for running GraphQL queries against the GraphQL server. What is cool is that it is just an HTML file - no any installation required. 

The Star Wars Sample includes the grapiql.html. It is already configured to target the local GraphQL HTTP server. We need to start the server before we open graphiql.html page. 

In Visual Studio, set the project _StarWars.HttpServer_ as startup and then run it. You will see console window appear with a few messages, saying that GraphQL server is running on local endpoint.
Next, locate the _graphiql.html_ file in file system and open it in browser (Chrome recommended). You will see the Graphiql UI page. Paste the following query and execute it: 

```graphql
query {
  starships{name, length}
}
```
You should see the response with a list of starships: 

![Starships query](graphiql1.png)

Play with the tool, run the sample queries involving starships, characters. Try search function. There are a few sample queries you can run in file SampleQueries.txt.  

### Batching (Data Loader pattern)
There is one crucially important feature of NGraphQL that we must discuss here - a solution for what is known as an (N+1) problem. Without a solution for N+!, a GraphQL implementation is simply not viable. This problem and a solution is commonly known as 'Data Loader' pattern, named after a Facebook library that provided the first solution. Most of the current GraphQL implementations we know of follow the same approach, more-less. 

Let's first explain what the problem is using an example. Imagine the server receives the following query: 

```graphql
qyery {
  characters (episode: JEDI) { 
    name
    ... on Human { 
      starships { name }
    }    
  }
}
```
If the _starships_ field is implemented with a resolver method, this method will be called N times, once for each human in the output list. If the data store is a database, this will result in N calls to the database. We will have N+1 roundtrips to the database - one for characters plus N for starships (hence the name - 'N+1' problme). This is exremely wasteful unacceptable in real world applications.  

Most GraphQL implementations use the Data Loader pattern. An extra layer (Data Loader) is injected between GraphQL logic and the adata store. This layer 'suspends' all calls for data until the very end, and executes all at once, in a batch. The implementation is quite tricky and not so easy to use in real world apps.   

NGrapQL solves it differently. On the very first call the resolver can ignore the current first parent, and retrieve the entire list of parents for which is will be called. Then it executes the batch call to the data store for all parents, and posts the resulting value(s) for all parents back into the runtime: 

```c#
    public IList<Starship> GetStarshipsBatched(IFieldContext fieldContext, Human human) {
      var allParents = fieldContext.GetAllParentEntities<Human>();
      var shipsByHuman = allParents.ToDictionary(h => h, h => h.Starships); //  _app.GetFriendLists(allParents);
      fieldContext.SetBatchedResults<Human, IList<Starship>>(shipsByHuman);
      return null; // the engine will use batch results dict to lookup the value
    }
```

The net result is that the resolver will not be called anymore, and the data is delivered using just one batched call.   

### Introspection
_NGraphQL_ engine fully supports [Introspection facility]() described by the specification. Try the following query in Qraphiql: 

```graphql
query  {
  __type(name: "Droid") { 
  	fields {
      name
      type { displayName }
    }
  }
}
```
You will see the list of fields of the _Droid_ type. Notice the _displayName_ in the output - this is an extension of the standard in _NGraphQL_. The official implementation makes it quite tricky to fully unfold the type definition - the type is in fact a nested list. The _displayName_ field provides a standard type specification printout, like *\[int!\]!*, without need to unfold the entire tree (but you still can do if you want).

