# Neo4jClient, for .NET, by Readify (Wiki section is work in progress)
                                     
A .NET client for Neo4j. Supports basic CRUD operations, Cypher and Gremlin queries via fluent interfaces, and some indexing operations.

## Code-Teaser 

````java
var booksQuery = client
    .Cypher
    .Start(new { root = client.RootNode })
    .Match("root-[:HAS_BOOK]->book")
    .Where((Book bk) => bk.Pages > 5)
    .Return<Node<Book>>("book");
````

## Versions, Compatibility with Neo4j versions

Versions are released _very_ frequently via NuGet: http://nuget.org/packages/Neo4jClient/

Neo4jClient is compatible with Neo4j 1.8.x and Neo4j 1.9.x. As of Neo4jClient 1.0.0.589, it works with Neo4j 2.0, but 2.0 specific features are not yet supported. (For example, labels.)

## Download, Configuration, Setup

Neo4jClient ships exclusively as a [NuGet package](http://nuget.org/List/Packages/Neo4jClient).

To install it:
* Open the package manager console in Visual Studio: Tools | Library Package Manager | Package Manager Console
* Run **Install-Package Neo4jClient**

This only installs the client. To install a Neo4j database on a Windows server, visit
http://www.neo4j.org/download/windows

## General usage  

### Neo4j Introduction

Neo4j is a transactional, open-source graph database. A graph consists of labeled nodes connected by directed, typed relationships. 
Both can have arbitrary key-value properties. Graphs are explored by finding patterns starting at some initial set of nodes.
A graph query language like Cypher helps expressing complex operations in a readable way. Neo4j makes it easy to store and query complex, 
connected domains and support use-cases that require non-obvious answers. Of course it also runs your typical graph algorithms.

### Startup, Shutdown of the database

Not applicable

### How to use Transactions

Each http request to the server runs in its own transaction.

Support for batching multiple requests in the one transaction (via REST batch) is not yet included.

### How to run a Cypher statement with parameters

Neo4jClient's fluent Cypher interface leverages Cypher parameters automatically.

For example, a fluent query like this:

````java
var booksQuery = client
    .Cypher
    .Start(new { root = client.RootNode })
    .Match("root-[:HAS_BOOK]->book")
    .Where((Book bk) => bk.Pages > 5)
    .Return<Node<Book>>("book");
````

Results in a JSON payload like this:

````java
{
    "query": "START root=node({p0}) MATCH root-[:HAS_BOOK]->book WHERE bk.Pages > {p1} RETURN book",
    "parameters": {
        "p0": 0,
        "p1": 5
    }
}
````

## Example "social movie database"

    (user)-[rating:RATED]->(movie)<-[role:ACTED_IN]-(actor)

### How to create a actor playing in a movie

````java
// Create relationship with root node, so we can access the movie.
// Create movie and relationship in one go, so there is only one access to the database
var movie = client.Create(new Movie { Title = "The Matrix" }, new HasMovie(client.RootNode));

var actor = client.Create(new Actor { Name = "Keanu Reeves" }, new ActedIn(movie, new ActedInProperties { Role = "Neo" }));

// ---------------
// Declarations

public class Movie
{
    public string Title { get; set; }
}

public class Actor
{
    public string Name { get; set; }
}

public class ActedIn : Relationship, IRelationshipAllowingSourceNode<Actor>, IRelationshipAllowingTargetNode<Movie>
{
    public ActedIn(NodeReference<Movie> targetNode, ActedInProperties actedInProperties) : base(targetNode, actedInProperties) { }
    public override string RelationshipTypeKey { get { return "ACTED_IN"; } }
}

public class ActedInProperties
{
    public string Role { get; set; }
}

public class HasMovie : Relationship, IRelationshipAllowingSourceNode<RootNode>, IRelationshipAllowingTargetNode<Movie>
{
    public HasMovie(NodeReference<Movie> targetNode): base(targetNode) {}
    public HasMovie(NodeReference<RootNode> rootNode) : base(rootNode) { } 
    public override string RelationshipTypeKey { get { return "HAS_MOVIE"; } }
}
````
                      
### How to find a movie by title

````java
var movies = client
            .Cypher
            .Start(new { root = client.RootNode })
            .Match("root-[:HAS_MOVIE]->movie")
            .Where((Movie movie) => movie.Title == "The Matrix")
            .Return<Node<Movie>>("movie")
            .Results;
````

#### How to index a movie by title and use the index for search

````java
// index a movie by title

var theMatrix = new Movie { Title = "The Matrix" };

client.Create(
    theMatrix,
    new IRelationshipAllowingParticipantNode<Movie>[0],
    new[]
    {
        new IndexEntry("Movie")
        {
            { "Title", theMatrix.Title }
        }
    });

//  use the index for search

IEnumerable<Node<Movie>> movies = client
                                  .Cypher
                                  .Start(new { movie = Node.ByIndexLookup("Movie", "Title", "The Matrix" )})
                                  .Return<Node<Movie>>("movie")
                                  .Results;
````

### How to find actors and roles

````java
// Find all actors playing in the movie The Matrix, and their roles
var actorsAndRoles = client
    .Cypher
    .Start(new { theMatrix = theMatrix })
    .Match("actor-[r:ACTED_IN]->theMatrix")
    .Return((actor, r) => new
    {
        Actor = actor.As<Node<Actor>>(),
        // ActedInProperties contains all properties of the relationship, such as Role
        ActedInProperties = r.As<Node<ActedInProperties>>()
    })
    .Results;
````

### How to update properties on actor and role

````java
client.Update(actor, node => { node.Name = "Hugo Weaving"; });
client.Update(movie, node => { node.Title = "The Matrix Reloaded"; });
````

### How to delete an actor (and his roles)

````java
client.Delete(actor, DeleteMode.NodeAndRelationships);
````

### How to do a complex query (actors of a movie, co-actors)
                                      
````java
// Find all movies that Keano Reeves played in, and his co-actors in each movie
// Cypher pattern:
// keanoReeves-[:ACTED_IN]->movie<-[?:ACTED_IN]-coActor

var moviesAndCoactors = client
    .Cypher
    .Start(new { keanoReeves = keanoReeves })
    .Match("keanoReeves-[:ACTED_IN]->movie<-[?:ACTED_IN]-coActor")
    .Where((Actor coActor) => coActor.Name != "Keanu Reeves")
    .Return((movie, coActor) => new
    {
        Movie = movie.As<Node<Movie>>(),
        CoActor = coActor.As<Node<Actor>>()
    })
    .Results;
````

## How to test

Not applicable

## Next steps
                       
* [more examples](https://bitbucket.org/Readify/neo4jclient/wiki/Home)
* [documentation](http://hg.readify.net/neo4jclient)
* [source-code](http://hg.readify.net/neo4jclient/src)
* [how-to-contribute](http://hg.readify.net/neo4jclient/pull-requests)

## Resources

* Authors personal page
* http://neo4j.org
* http://neo4j.org/develop/dotnet               
* http://neo4j.org/tracks/cypher
* http://neo4j.org/drivers
* http://neo4j.org/q_and_a