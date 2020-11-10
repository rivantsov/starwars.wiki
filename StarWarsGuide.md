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

## Before the API - the application
Before we start with GraphQL API, we need to have an application. That's not a problem in real world cases, as application usually already exists and is doing someting useful - and the task is build an API that exposes it to the users and external API clients. NGraphQL is an app-first library - you build an API on top of the existing app. 

So we need an app - a set of classes that describe the data model, the Star Wars world, repositories (or equivalent) holding the data etc. From the existing sample implementations out there we can derive the following applicaiton model. There are Episodes (movies), Starships, Humans and Droids (with common interface Character); there are also episode reviews, with star ratings and comments. Humans have friends (characters - droids or humans), and also associated starships that they piloted. 

We model these concepts with simple types/classes in the [Types folder](https://github.com/rivantsov/starwars/tree/master/StarWars/Types). 

One thing to notice is that episodes (movies) are encoded as c# _enum_: 

```c#
/// <summary>The episodes in the Star Wars trilogy</summary>
public enum Episode {
  /// <summary>Star Wars Episode IV: A New Hope, released in 1977. </summary>
  NewHope,
  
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

We define the _StarWarsApp_ class that represents the application. It holds the collections of objects (Characters, Sharships, Reviews) that contain the actual data. It also defines methods that define the programming API. We create the sample data when we create the instance of the _StarWarsApp_ class. 

Finally, we place all these types into a separate _StarWars_ project - this is our core application. Note that this app does not reference _NGraphQL_ library - it is the app, no GraphQL stuff yet; this will be added in a separate API project.  

## StarWars API Schema document - what we are building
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

Let's briefly discuss what is in the document above. It starts with listing of Scalar types - no all of them, but only custom ones that the application (or underlying library) added to the standard list described in the spec. _NGraphQL_ defines the following: _Double_, _ID_, _DateTime_, _Date_, _Time_, _Uuid_.

We see three Enum types, an interface, one input type _ReviewInput_ (will be used to submit new review), followed by GraphQL object types: _Human_, _Droid_, _Starship_, _Review_. These object types represent our application's data classes. 

At the end we see special _GraphQL_ types: _Query_, _Mutation_ and _Schema_. The _Query_ type defines all top-level read operations for the API. We can get startships, characters (humans and droids) - either all or single by Id. We can get reviews for an episode, episode list. Finally, there is a _search_ method - it returns humans, droids and starships with names matching the search test. The return type is a union list, and the union type _SearchResult_ is defined in the document as well.
  
## GraphQL API - data model
The GraphQL API is defined by a set of type definitions; you can see these types in the API Schema document. With _NGraphQL_ you define these types using .NET classes and interfaces that closely match what you see in the GraphQL schema (no lengthy expression chains to define a single field like in other .NET GraphQL solutions!). 

### Enums 
GraphQL enums can be represented directly by c# enums. You can make new enums, or you can directly use the enums from the applicaiton layer - that's what we gonna do in our API. We will use _Episode_, _LengthUnit_, _Emojis_ defined in the app and register them directly with the API definition. 

GraphQL enums (in schema and queries) look quite differently from c# enums. The values are ALL_CAPS style; in the output JSON data, enum values are represented as quoted string constants. Luckily, _NGraphQL_ handles the conversion automatically. For the _Episode.NewHope_ c# value will be translated to/from "NEW_HOPE" constant. The other nice feature is Xml comments handling - they will be automatically attached as descriptions to the GraphQL enum definition.

There is an important case with GraphQL enums - multi-valued fields, these are often used in samples and documentation. They are defined as arrays of enums. The direct equivalent of this concept is c# _Flags_ enums, decorated with _FlagsAttribute_ with each value explicitly assigned a single-bit integer constant. The _NGraphQL_ engine helps here as well - all c# enums marked as Flags are automatically translated to enum arrays in field and argument definitions. 

### Object types
These are the main data container types, they are used to return complex data in response from the server. 
We define GraphQL types as c# classes with similar names and properties: 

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
Notice the underscore at the end of class name: *Starship\_*. We use it to distinguish the class from the underlying _Starship_ class in our application. We could use the same name, the API class is in different namespace, but this can become messy. So we recommend this convention - add underscore at the end of API class names. The _NGraphQL_ engine cutsoff this prefix automatically when generating the GraphQL schema. 

We see a lot of Xml comments - these will appear as descriptions in the GraphQL schema document. 

> Make sure you **enable generation of XML documentation file in project properties** if you want _NGraphQL_ to find Xml comments and copy them into GraphQL descriptions. 

### List types
GraphQL specification defines lists as a separate type kind. To define a list-type field (or argument/parameter) in c# mirror class, you just use an array or _IList<>_ of the desired type - it will be matched to a List GraphQL type.
So c# member declaration 

```c#
    IList<ICharacter_> Friends { get; }  // c#
```
will produce the following field in GraphQL schema: 

```graphql
  friends: [Character!]!
```
> __Important: use interface _IList<T>_, not class _List<T>_ - the engine will throw error at startup__
 
### Input types
GraphQL defines a separate _Input_ type kind for data objects that are sent to the API as input. These types are very similar to Object types, with a few restrictions: input types cannot have fields with parameters, and they cannot use Object types as field types. Input types are defined as c# classes, just like Object types; the main difference is _InputType_ attribute:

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
 Now we can use the interface in Object type classes declarations: 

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
Now, having defined data 'container' types, we are ready to define the special top-level GraphQL types: Query, Mutation, Schema. 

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

Most of the members have a \[Resolver(name)\] attribute; this is a designation of the method in the resolver class(es). The resolver method will provide the actual implementation of the field at runtime. We will discuss resolvers in the next section. Note that these interfaces have no actual implementations in c# - no classes that implement it. They are simply containers for metadata, and implementations are provided by the mapped resolvers - which in fact have a bit different signature. 

For the GraphQL top-level _Schema_ type we do not need to define anything c# - it will be generated by the engine automatically, as it has a fixed structure (well, almost fixed). 

## Resolvers
The resolver classes are containers for **resolvers** - the methods that implement the API logic. They handle the API-to-application interactions. We create a single resolver class for our API: [StarWarsResolvers](https://github.com/rivantsov/starwars/blob/master/StarWars.Api/StarWarsResolvers.cs)

Here is an example of a resolver method signature: 
```c#
    public float? GetHeight(IFieldContext fieldContext, Human human, LengthUnit unit) {
      // ...
    }
```

The first resolver parameter should be _IFieldContext_. For resolvers on fields defined on object types the second parameter must match the parent type - its type must be the entity type mapped to the object type returned by the field. The rest of the parameters must match the arguments of the field. Resolver methods can be sync or async.

Notice that the parent type *Human* is not the API class with underscore-ending name *Human\_* - rather, it is the application-defined entity *Human*. This is a general rule to remember - resolver methods operate in application type space - they accept application types as parameters and return these types as return values - not the API-defined types. The conversion back and forth is handled by the _NGraphQL_ engine.     

### API Module - Types Registration and Mappings
_NGraphQL_ uses two-level modular API structure. The API is composed of multiple modules, each defining API elements for a separate applicaton area. This simplifies construction of large APIs. Other GraphQL implementation use somewhat similar technique called 'schema stitching'. 

In fact some of the core _NGraphQL_ functionality is provided by system modules automatically included in the final API. The standard and extended _Scalar_ definitions are provided by the Core module. The introspection functionality is implemented by Introspection module. 

We will create a single _StarWarsApiModule_ with all of the API definitions and resolver classes registered with it. We inherit our module class from the base class _GraphQLApiModule_ and do most of the registration in the consructor:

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

### Starting GraphQL Server and executing queries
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
Note that this server is not the HTTP/Json enabled server. Its request and response are .NET objects, not JSON or Http request data. To serve over HTTP, we need to instantiate the GraphQL HTTP server. But this server we created is enough to run unit tests against it. 

### Starting GraphQL Http Server
_NGraphQL_ provides a set of classes and support utilities for starting a Web-enabled GraphQL server on ASP.NET Core framework. We need to add a reference to the package _NGraphQL.Http_. Once the package is installed, the initialization and integration with ASP.NETCore infrastructure is straightforward: 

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
      // We setup CORS allow-all policy to allow Graphicl page to reach the service
      services.AddCors(options =>
      {
        options.AddPolicy(name: "AllowAll", builder => { 
          builder.WithOrigins("*"); builder.WithHeaders("*");
        });
      });
    app.UseGraphQLServer(Program.StarWarsHttpServer);
  }
```
Notice 'allow-all' CORS policy setup - this is necessary for access from Graphiql page. 

In our Star Wars example we implement HTTP server as a simple console app; we start the self-hosted service:  
```c#
    public static string ServiceUrl = "http://127.0.0.1:60000";

    private static void StartWebHost() {
      var hostBuilder = WebHost.CreateDefaultBuilder()
          .ConfigureAppConfiguration((context, config) => { })
          .UseStartup<Startup>()
          .UseUrls(ServiceUrl)
          ;
      _webHost = hostBuilder.Build();
      Task.Run(() => _webHost.Run());
      Debug.WriteLine("The service is running on URL: " + ServiceUrl);
    }
```
Our service creates 2 endpoints at the local host address: POST and GET, according to [recommendations here](https://graphql.org/learn/serving-over-http/). 
We will be running the console app as a backend server for the Graphiql UI client, that we will use to run sample queries interactively.    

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

## Introspection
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

## Batching (Data Loader replacement)
There is one crucially important feature of NGraphQL, a solution for what is known as (N+1) problem. 
Let's look at an example. Imagine the server receives the following query: 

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
The _starships_ field is implemented with a resolver method, and it appears this method will be called N times, once for each human in the output list. If the data store is a database, this will result in (N + 1) roundtrips to the database server - one for the characters list plus N for starships, hence the name - 'N+1' problem. This is exremely wasteful and unacceptable in real-world applications.  

Most GraphQL implementations use the Data Loader pattern. An extra layer (Data Loader) is injected between the GraphQL API code and the data store. This layer 'suspends' all calls for data until the very end, and executes all at once, in a batch. I think this approach is quite tricky and not so easy to use in the real world apps.   

NGrapQL solves it differently. It relies on direct implementation of batching logic in resolvers, and it provides all necessary information for the batched operation. On the very first call the resolver would ignore the parent parameter (Human), and instead retrieve the entire list of parents (humans) for which is will be called. Then it executes the batch call to the data store for all parents, and posts the resulting value(s) for all parents back into the runtime: 

```c#
  public IList<Starship> GetStarshipsBatched(IFieldContext fieldContext, Human human) {
    var allParents = fieldContext.GetAllParentEntities<Human>();
    var shipsByHuman = allParents.ToDictionary(h => h, h => h.Starships); //  _app.GetFriendLists(allParents);
    fieldContext.SetBatchedResults<Human, IList<Starship>>(shipsByHuman);
    return null; // the engine will use batch results dict to lookup the value
  }
```

Once the resolver call completes, the engine will not call it anymore - it already has the results for all Humans. So we end up with a single call to the resolver and a single call to the datastore.   

## Schema-first vs Code-first
Other GraphQL implementations provide a so-called schema-first scenario - when you generate (almost) entire API code from the schema document. _NGraphQL_ does not support this - and this is by design. It turns out, to construct a GraphQL API on top of the existing application, you have to define many c# aspects (types, mappings, settings) that simply cannot be derived from a GraphQL schema. Rather, it is these c# assets that completely define the API schema (and its document). It is more straightforward process to start building these assets and then get the final schema document from the implementation.

