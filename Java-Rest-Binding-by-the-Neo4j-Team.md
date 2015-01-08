The Java-Rest-Binding offers a Java-API to access the [REST-API](http://docs.neo4j.org/chunked/milestone/rest-api.html) of the Neo4j-Server and provides also a drop-in replacement for the GraphDatabaseService interface for simple use-cases that are not performance critical. Both Cypher queries as well as traversals are executed on the server side.

## Code-Teaser 

````java
RestGraphDatabase gdb = new RestGraphDatabase(rest);
RestNode node = gdb.createNode(map("title","The Matrix"),"Movie");
Result<Node> matrix = gdb.query("match m:Movie where m.title={title} return m",map("title","The Matrix")).to(Node.class).getSingle();
````

## Versions, Compatibility with Neo4j versions

* Version 1.9.RC1 is compatible with Neo4j 1.9.GA
* Version 2.0.M02 is compatible with Neo4j 2.0.M02


## Download, Configuration, Setup

It is available on [GitHub](http://github.com/neo4j/java-rest-binding) and in the [Neo4j Maven Repository](http://m2.neo4j.org).

### Maven dependency, accordingly for other build systems

````xml
<dependency>
	<groupId>org.neo4j</groupId>
	<artifactId>java-rest-binding</artifactId>
	<version>1.9.RC1</version>
</dependency>
````

## General usage  

````java
String url="http://localhost:PORT/db/data";
RestApi rest = new RestApiFacade(url,[user],[pass]);

QueryExecutor executor = new RestCypherQueryExecutor(rest);
executor.query("start n=node:node_auto_index(title={title}) return n",map("title","Forrest Gump"));

GraphDatabaseService rdb = new RestGraphDatabase(rest);
RestNode node = rdb.findNodeById(100);
````

### Neo4j Introduction

Neo4j is a transactional, open-source graph database. A graph consists of labeled nodes connected by directed, typed relationships. 
Both can have arbitrary key-value properties. Graphs are explored by finding patterns starting at some initial set of nodes.
A graph query language like Cypher helps expressing complex operations in a readable way. Neo4j makes it easy to store and query complex, 
connected domains and support use-cases that require non-obvious answers. Of course it also runs your typical graph algorithms.

### Startup, Shutdown of the database

As the Neo4j server hosts the database that is connected to, the lifecycle lies in starting and stoppign the server `bin/neo4j start|stop`.

### How to use Transactions

Each http request to the server runs in its own transaction. The only exception is the [batch-REST-Api](http://docs.neo4j.org/chunked/milestone/rest-api.html) which can run several operations in one single transaction


### How to run a Cypher statement with parameters

QueryExecutor executor = new RestCypherQueryExecutor(rest);
Iterator<String> titles = executor.query("start n=node:node_auto_index(title={title}) return n.title",map("title","Forrest Gump")).to(String.class);

## Example "social movie database"

    (user)-[rating:RATED]->(movie)<-[role:ACTED_IN]-(actor)

### How to create a actor playing in a movie

````java
Node keanu = rdb.createNode(map("name","Keanu Reeves"),"Actor");
Node matrix = rdb.createNode(map("title","The Matrix"),"Movie");
keanu.createRelationshipTo(matrix, "ACTED_IN", map("role","Neo"));
````
                      
### How to find a movie by title

only possible with Cypher, client-side iteration is not sensible

````java
  Node matrix=executor.query("start n=node(*) where n.title! = {title} return n;",map("title","The Matrix")).to(Node.class).getSingle();
````

#### How to index a movie by title and use the index for search

````java
rdb.index().forNodes("Movie").add(matrix,"title",matrix.getProperty("title"));

Node foundMovie=rdb.index().forNodes("Movie").get("title","The Matrix").getSingle();
````

### How to find actors and roles

````java
  for (Relationship role : matrix.getRelationships(Types.ACTED_IN,Direction.INCOMING)) {
     String roleName = (String)role.getProperty("role");
     Node actor = role.getStartNode();
     String actorName = (String)actor.getProperty("name");
  }
````

### How to update properties on actor and role

````java
actor.setProperty("name","Tom Hanks");
role.setProperty("difficulty","easy");
````

### How to delete an actor (and his roles)

````java
for (Relationship r : actor.getRelationships()) {
	r.delete();
}
actor.delete();
````

### How to do a complex query (actors of a movie, co-actors)

````java
````
                                      
## How to test

You can test with an embedded Neo4j Server by using the `WrappingNeoServer` around a database of your choice, preferably an `ImpermanentGraphDatabase`.
Then you connect your `RestApiFacade` to `http://localhost:PORT/db/data`

````java
private WebServer startWebServer(GraphDatabaseAPI gdb, int port, boolean auth) {
    final ServerConfigurator config = new ServerConfigurator(gdb);
    config.configuration().setProperty(Configurator.WEBSERVER_PORT_PROPERTY_KEY,port);
    final WrappingNeoServer wrappingNeoServer = new WrappingNeoServer(gdb, config);
    final WebServer webServer = wrappingNeoServer.getWebServer();
    if (auth) webServer.addFilter(new TestAuthenticationFilter(), "/*");
    wrappingNeoServer.start();
    return webServer;
}
````

## Next steps
                       
* more examples // Gensen, Community Graph, Spring Data Neo4j
* documentation // github
* source-code // github
* how-to-contribute // github

## Resources

* Authors personal page
* neo4j.org               
* neo4j.org/tracks/cypher
* neo4j.org/drivers
* neo4j.org/q_and_a
