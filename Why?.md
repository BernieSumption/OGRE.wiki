Consider a simple system with three types (expressed here as Java interfaces) describing living arrangements:

```java
interface House {
    Location getLocation();
    Set<Person> getOccupants();
}
interface Location {
    String getDescription();
    double getLatitude();
    double getLongitude();
}
interface Person {
    String getName();
    int getAge();
    int getTwitterFollowCount();
}
```

If you wanted to send some data matching the above format to a web client, you might use the following chunk of XML:

```xml
<house>
    <address>
        <description>101 Mulholland Drive</description>
        <latitude>34.131256</latitude>
        <longitude>-118.490337</longitude>
    </address>
    <occupants>
        <person>
            <name>Betty Elms</name>
            <age>23</age>
            <twitterFollowCount>1</twitterFollowCount>
        </person>
    </occupants>
</house>
<house>
    <address>
        <description>1600 Pennsylvania Avenue</description>
        <latitude>38.898648</latitude>
        <longitude>-102.962308</longitude>
    </address>
    <occupants>
        <person>
            <name>Barack Obama</name>
            <age>49</age>
            <twitterFollowCount>5733854</twitterFollowCount>
        </person>
        <person>
            <name>Michelle Obama</name>
            <age>46</age>
            <twitterFollowCount>50805</twitterFollowCount>
        </person>
    </occupants>
</house>
```

Now, there are two problems with this representation.

  - The Speed Problem: most of the text is taken up with tag names and angle brackets. The real data is around 20% of the whole message size. Also, XML is (relatively) slow to parse.
  - The Update Problem: if the screen needs to update when Barack Obama gets 24 more twitter followers then the whole XML file must be downloaded again. XML has no built-in method for saying "use the data you have already downloaded, but change Barack's twitterFollowCount to 5733878"

The Speed Problem has been solved over and over again by developers inventing custom binary data formats to efficiently store their application's structured data. These solutions only worked for the application that they were designed for. Recently it has also been solved in a general way by products like Thrift, Avro and Protocol Buffers that provide very efficient binary storage for any application's structured data. By using these products, any developer can have efficient binary data storage with very little development effort.

The Update Problem has also been solved over and over again by developers inventing custom protocols for streaming changes to their application's data. For example, a developer might use a publish-subscribe messaging channel to broadcast a real-time stream of updates to people's twitterFollowCounts. Again, these protocols work only for the application they were designed for.

OGRE is my attempt to solve The Update Problem in a general way. It uses Protocol Buffers to solve The Speed Problem - there's no need to re-invent that wheel. On top of Protocol Buffers it adds a method of streaming any changes to the server-side data set so that the client-side data is always in sync.

In my past projects I have had to solve The Update Problem many, many times. If OGRE is sucessful, it will be the last time that I, and perhaps you, ever have to solve it.