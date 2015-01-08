## Elevator Pitch

Spring Data Neo4j enables simpel object-graph mapping using annotated entities. As part of the Spring Data project it leverages the powerful template, mapping and repository abstractions.

## Code-Teaser 

````java
@NodeEntity
class Movie {
    @GraphId Long id;
	@Indexed String title;
	@RelatedToVia Set<Role> cast;
}

Iterable<Movie> movies = movieRepository.findByCastActorName("Keanu Reeves");
````

## Versions, Compatibility with Neo4j versions

* 2.2.1.RELASE is compatible with Neo4j 1.8.x and Neo4j 1.9.x
* 3.0.RELEASE will be compatible with Neo4j 2.0

## Download, Configuration, Setup

It is available on Maven Central and the SpringSource Maven repositories as well as a download from springsource.org.
Depending on the used modules, use different artifact-id's.

````xml
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-neo4j[-aspects|-rest|-cross-store]</artifactId>
	<version>2.2.1.RELEASE</version>
</dependency>
````

## General usage  

### Neo4j Introduction

Neo4j is a transactional, open-source graph database. A graph consists of labeled nodes connected by directed, typed relationships. 
Both can have arbitrary key-value properties. Graphs are explored by finding patterns starting at some initial set of nodes.
A graph query language like Cypher helps expressing complex operations in a readable way. Neo4j makes it easy to store and query complex, 
connected domains and support use-cases that require non-obvious answers. Of course it also runs your typical graph algorithms.

### Startup, Shutdown of the database

If you run embedded, you declare either the path to the graph database in your spring config or provide a bean reference to a `GraphDatabaseService` bean.
Running against Neo4j server requires a bean reference to `SpringRestGraphdatabase` with the appropriate URL configured. There are other options for HA or
running as Server Extension, please refer to the documentation for this.

The graph database lifecycle will be handled by the spring container, a `appCtx.close()` shuts the database down.

### How to use Transactions

With the Spring Framework you usually use declarative transaction management with annotations, make sure that your config enables the transaction managment and
the annotation scanning for `@Transactional`. There is also `@Neo4jTransactional` for co-existence with a relational transaction manager.


### How to run a Cypher statement with parameters

## Example "social movie database"

    (user)-[rating:RATED]->(movie)<-[role:ACTED_IN]-(actor)

### How to create a actor playing in a movie
                      
### How to find a movie by title

#### How to index a movie by title and use the index for search

### How to find actors and roles

### How to update properties on actor and role

### How to delete an actor (and his roles)

### How to do a complex query (actors of a movie, co-actors)
                                      
## How to test

## Next steps
                       
* more examples http://spring.neo4j.org/examples
* documentation http://spring.neo4j.org/docs
* source-code http://spring.neo4j.org/source
* how-to-contribute GitHub Pull Requests, Neo4j CLA, Springframework CLA

## Resources

*
* Authors: Michael Hunger, Lasse West-Nielsen, Oliver Gierke, David Montag
* neo4j.org               
* neo4j.org/tracks/cypher
* neo4j.org/drivers
* neo4j.org/q_and_a
