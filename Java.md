[Get Rid of Equals, CompareTo and toString] (https://dzone.com/articles/get-rid-of-equals-compareto-and-tostring?edition=147251&utm_source=Daily%20Digest&utm_medium=email&utm_content=DZone%20Daily%20Digest&utm_campaign=dd%202016-02-20&userid=340751) by Emil Forslund  

[Java 8 Predicates and Functions] (http://www.byteslounge.com/tutorials/java-8-predicates-and-functions) By Gonçalo Marques  

[Parsing Any Language in Java in 5 Minutes Using ANTLR] (https://dzone.com/articles/parsing-any-language-in-java-in-5-minutes-using-an?edition=150251&utm_source=Daily%20Digest&utm_medium=email&utm_content=DZone%20Daily%20Digest&utm_campaign=dd%202016-03-01&userid=340751) by (Federico Tomassetti)

[The Importance of Immutability in Java] (https://dzone.com/articles/the-importance-of-immutability-in-java?edition=157275&utm_source=Daily%20Digest&utm_medium=email&utm_content=DZone%20Daily%20Digest&utm_campaign=dd%202016-04-06&userid=340751) by (Sam Atkinson):

>An immutable object is one whose state cannot and will not change after it’s initial creation. Immutable objects are great, mostly because they are Thread safe.

>Interestingly, almost all of the new features in Java 8 (Date and Time, Optionals and Streams) have been implemented in an immutable fashion.

>*How to Create an Immutable Object in Java*? **The main action is to mark all fields as final**. This obviously means they cannot change after initial construction. Beware though, that you can still have a final field where the Object contained is mutable. In this case it is necessary to copy the Object when initially set in the constructor, and provide a copy of the Object when it is being accessed from outside the class.

>If you succeed in making all your fields immutable then you may choose to also **make them public** - and remove redundant getters.

<<**Effective Java**>>:

>Classes should be immutable unless there's a very good reason to make them mutable....If a class cannot be made immutable, limit its mutability as much as possible.

**Objects are cheap**. Even Oracle thinks so:

>The impact of object creation is often overestimated and can be offset by some of the efficiency associated with immutable objects. These include decreased overhead due to garbage collection, and the elimination of code needed to protect mutable objects from corruption.

[Writing One-liners in Java 8] (https://dzone.com/articles/writing-one-liners-in-java-8?edition=157265&utm_source=Daily%20Digest&utm_medium=email&utm_content=DZone%20Daily%20Digest&utm_campaign=dd%202016-04-01&userid=340751) by Sg Ganesh