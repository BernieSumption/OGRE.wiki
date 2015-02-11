# A protocol for realtime object graph replication

OGRE is a system for transferring complex structured data over a network and then transmitting any changes to the data structure as a stream of deltas to the client-side structure.

## Introduction

Many client-server applications have the requirement that the client must respond rapidly to changes in server-side state. Examples include stock tickers, systems monitoring applications and sports results trackers.

Imagine a stock trading application that displays the values of thousands of stocks, updating the price displayed when the stock price changes. A file containing the names and prices of thousands of stocks could easily be tens or hundreds of kilobytes compressed.

If stocks change price about once every two minutes on average, then every second approximately 1% of the stocks being monitored by the client will change price. If this application has the requirement that the client be no more than a second behind the server, it is simply not an option to download, decompress and parse the complete data set every second. Instead, the client will only download the complete data set once at startup, and will then receive a stream of price changes as they occur and use these changes to update its local data set. In database terminology, this process is called replication, and the local copy is called a replicated slave.

In order to do this, the application must settle three technical issues:

  - How is the data encoded to be transferred over the network?
  - How is the stream of changes transmitted to the client?
  - How is each change applied to the client's data set?

There are a number of technologies that help application with items 1 and 2. Data can be encoded as XML, which is human readable, somewhat self-documenting and universally supported by programming languages, or in a binary format such as Protocol Buffers, Thrift or AMF which are more efficient and faster to parse than to XML. Technologies like Comet, message queuing systems or networking libraries like ZeroMQ make it easy to publish a stream of changes to multiple clients. Issues 1 and 2 are solved problems - the hardest part is deciding which of the many high-quality, free, open source software libraries to use!

Issue 3 on the other hand, has not been solved in a general-purpose way. Over and over again, application developers build ad hoc protocols for describing changes to their data set. OGRE aims to change this.

## How OGRE works

OGRE defines a platform-neutral way of representing complete object graphs, and updates to an object graph.

### Representing graph data

At the heart of OGRE is the Entity Data Representation: a standard representation of structured data that is flexible enough to store most data structures. In EDR, data is stored as **entities**. An entity is a unit of data, similar to an object in OO languages. Entities have **properties**, which are strongly typed members that contain single values like numbers, strings and references to other entities. Each entity has an associated **entity type**, which is the equivalent of a class in OO languages. The set of all available entity types is called a **type domain**, and a set of entities is called a **object graph**.

Enough theory, time for an example. This is a type domain for a basic social network:

![](https://github.com/BernieSumption/OGRE/blob/master/scratchpad/doc-images/ogre-paper-type-domain.png)

Notice that each friendship is an entity. In OGRE, properties can be references to single entities, so if you want to represent many-to-many properties like friendships, you need to use an intermediate entity type. This is similar to the use of linking tables in SQL.

Here's an object graph based on this type domain, in which Friendship entities are indicated with arrows:

![](https://github.com/BernieSumption/OGRE/blob/master/scratchpad/doc-images/ogre-paper-objectgraph.png)

Each entity has been given a unique ID. Every OGRE entity has an ID, and this is how references are represented. Programming environments have different ways of expressing relationships. Procedural languages use pointers or references. SQL databases use foreign keys. OGRE uses integer IDs.

### Encoding a complete graph

When an OGRE client first connects to an OGRE server, it downloads a complete representation of the object graph called the **snapshot**. This is encoded using the compact binary [[OGRE wire format]], but in the following examples I'll use a more readable JSON notation. The initial download might look like this:

```Javascript
snapshot: {
  typeDomainId: "Social Network",
  objectGraphId: "Toy Story characters",
  dataVersionScheme: "214A9A29-5887-4DE7-B55C-41400E1E0790",
  dataVersion: 1857,
  entities: [
    {type: "Person", id: 1, name: "Buzz Lightyear", dob: "2250-03-16", photo: "..."},
    {type: "Person", id: 2, name: "Woody", dob: "1785-08-22", photo: "..."},
    {type: "Person", id: 3, name: "Bullseye", dob: "1814-12-25", photo: "..."},
    {type: "Person", id: 4, name: "Jessie", dob: "1772-01-05", photo: "..."},
    {type: "Person", id: 5, name: "Stinky Pete", dob: "1761-11-08", photo: "..."},
    {type: "Friendship", id: 1, liker: 1, likee: 2},
    {type: "Friendship", id: 2, liker: 1, likee: 3},
    {type: "Friendship", id: 3, liker: 1, likee: 4},
    {type: "Friendship", id: 4, liker: 2, likee: 3},
    {type: "Friendship", id: 5, liker: 2, likee: 4},
    {type: "Friendship", id: 6, liker: 3, likee: 1},
    {type: "Friendship", id: 7, liker: 3, likee: 2},
    {type: "Friendship", id: 8, liker: 3, likee: 4},
    {type: "Friendship", id: 9, liker: 3, likee: 5},
    {type: "Friendship", id: 10, liker: 4, likee: 1},
    {type: "Friendship", id: 11, liker: 4, likee: 3}
  ]
}
```

The interpretation of the "entities" array should be clear now. The other fields need some explanation:

  * **typeDomainId:** an ID used to locate the type domain for this object graph. This is chosen by the programmer, and should be unique within the scope of an OGRE server to prevent clashes with other applications running on the same server. It is transmitted with each message, so should not be needlessly long.
  * ** objectGraphId:** uniquely identifies the object graph. This is used to distinguish between object graphs when there are several of them with the same type domain. Again, it is transmitted with each message, so should not be needlessly long.
  * **dataVersion:** this number increments each time the object graph changes. If a client has a graph with dataVersion 7, the next update it receives must be numbered 8. If not, then the client must download the whole object graph again. After reaching the highest value that can be stored in a 32 bit integer (2147483647), the counter rolls over to the smallest 32 bit integer value (-2147483648) and continues incrementing from there.
  * **dataVersionScheme:** a unique identifier that changes every time the dataVersion resets. If the server restarts and loses it's internal state, it may have to start the dataVersion counting from 1 again. When a client receives an update with a different dataVersionScheme to the previous update, it must download a new copy of the object graph.

### Encoding updates to a graph

After the client receives the whole graph structure, exactly three things can happen to the server-side state that makes the client out of date:

  - a new entity can be added to the graph
  - an entity can be removed from the graph
  - a property of an existing entity can be changed

If any of the above happen, the dataVersion property of the server-side graph will be incremented, and a **graph update** will be created. After downloading the complete initial graph structure, clients receive a stream of graph updates, each one of which can contain multiple changes to the object graph.

Let's introduce "Al" of Al's Toy Barn to the graph. He likes all the toys, but none of the toys like him except for Stinky Pete. Meanwhile, Buzz goes insane and decides that his name is Mrs Nesbit. The update message representing this change looks something like this:

```Javascript
updateMessage: {
  typeDomainId: "Social Network",
  objectGraphId: "Toy Story characters",
  dataVersionScheme: "214A9A29-5887-4DE7-B55C-41400E1E0790",
  dataVersion: 1858,
  entities: [
    {type: "Person", id: 6, name: "Al", dob: "1964-05-29", photo: "..."},
    {type: "Friendship", id: 12, liker: 6, likee: 1},
    {type: "Friendship", id: 13, liker: 6, likee: 2},
    {type: "Friendship", id: 14, liker: 6, likee: 3},
    {type: "Friendship", id: 15, liker: 6, likee: 4},
    {type: "Friendship", id: 16, liker: 6, likee: 5},
    {type: "Friendship", id: 17, liker: 5, likee: 6}
  ],
  updates[
    {type: "Person", id: 1, name: "Mrs Nesbit"}
  ],
  deletes: []
}
```

The first two fields - typeDomainId and objectGraphId - are used to uniquely identify the object graph that the update should be applied to. The next two fields - dataVersion and dataVersionScheme - allow the client to decide whether this message is a valid update to apply to its local object graph.

The 'entities' array contains complete entities that should be added to the graph. The 'updates' array contains updates to existing entities. Since the client already has a copy of the old entity, it is only necessary to send values for the properties that have changed. The 'deletes' array contains entities that have been removed from the object graph.

Once the client has established that the update message is valid, it applies it to the local object graph. Any new entities are added to the graph, any property updates are applied, and any old entities are removed. While this process is happening, the graph is locked because it might be in an inconsistent state. For example, a new Relationship entity might have been added to the graph before the Person that it refers to. Each update message must contain a set of changes that leaves the graph in a consistent state after the message has finished being processed.

So anyway, Stinky Pete leaves the scene in a toddler's backpack, in Pixar's typical "happy happy days, the bad guy is sentenced to an eternity of suffering" ending. The removal of an entity looks like this:

```Javascript
graphUpdate: {
  typeDomainId: "Social Network",
  objectGraphId: "Toy Story characters",
  dataVersionScheme: "214A9A29-5887-4DE7-B55C-41400E1E0790",
  dataVersion: 1859,
  entities: [],
  updates: [],
  deletes: [
    {type: "Person", id: 5}
  ]
}
```

Note that the update message doesn't have to explicitly remove any relationships involving Pete - the OGRE client will do that automatically.

That's how the OGRE protocol works. For a look at how the current OGRE client and server are implemented, check out the [[Architectural overview]].