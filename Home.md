## (Not So) Frequently Asked Questions

### What is a TSID?

It's quite an [old idea](https://en.wikipedia.org/wiki/Snowflake_ID).

TSID Creator is just one implementation of that idea.

### Why the name "Time Sortable Identifier"?

<strike>At the time, I couldn't come up with a more fitting name, and I'm not even certain if "sortable" is a recognized word. So, that's on me. :)</strike>

<strike>You might refer to it as a Time-Sorted Unique Identifier, Twitter Snowflake Identifier, Time Sequence Identifier, Time Stamp Identifier, or any other term that suits your preference, as long as it conveys the intended meaning.</strike>

<strike>Ultimately, it's just a name, and you're free to choose one that resonates with people and effectively communicates the concept.</strike>

It is now called [Time-Sorted Unique Identifier](https://vladmihalcea.com/uuid-database-primary-key/). Sounds better. :)

### Why does the timestamp start on January 1, 2020?

The TSID Creator was introduced in that particular year. In your application, you have the flexibility to choose any starting date you prefer, but it's essential to maintain consistency. For instance, if you opt for the date 1990-01-01, ensure its uniform use throughout the entire application.

### Why does the TSID's lifetime end in 69 or 139 years?

Because these durations are the maximum that 41 or 42 bits can accommodate.

If your programming language or database exclusively supports signed integer data types, the initial bit of the identifier will function as a sign bit. Consequently, the threshold will be reached within 69 years.

In programming languages and databases that support unsigned integers, the threshold extends to 139 years.

If the identifier is stored in string or byte array format, an uncommon practice for a 64-bit value, the limitation also extends to 139 years.

### What happens when the timestamp reaches its limit?

Honestly, I don't know what will happen in 69 or 139 years.

### What is a node identifier?

It is a way to identify the ID generator.

The function of the node identifier is to prevent collisions between IDs produced by more than one ID generator.

When you have more than one process generating IDs, there is a relatively high probability of a collision in a 64-bit ID. But when you say that each generator will have a unique node identifier in your application, you eliminate that collision probability.

This can be a virtual machine ID, a container ID, a running process ID, an app instance ID etc. You are the one who says what it means within the context of your application.

If you have only one process for generating IDs, you don't have to worry about collisions within your application.

### What is a counter?

It's just a bunch of bits that are incremented each time a new identifier is generated. And when the timestamp changes, these bits are randomly reset.

The function of these bits is to ensure that the identifiers are always monotonic. I mean, that an identifier is always greater than the previous identifier.

This prevents collisions between identifiers created by the same generator. Since identifiers never go backwards, there is no risk of collision with identifiers that were previously created by a single generator.

Of course, the system clock can go backwards, causing the risk of identifier collisions. But we can't do much about it.

### Why is the random component split in two?

I know it's a little confusing. When I first implemented TSID Creator, the last 22 bits were completely random. So I decided to split this chunk of bits into two subcomponents. I keep calling it "random" because these subcomponents are still initialized randomly.

The two subcomponents *work together* to ensure uniqueness within the application.

The node identifier prevents collisions between more than one generator, making identifiers produced by different generators never collide.

The counter avoids collisions in a single generator, ensuring that the generated identifier never collides with other identifiers produced by the same generator.

### Why Crockford base-32 encoding?

Because it's ULID encoding and because it's very efficient.

Nothing prevents you from encoding the TSID in an encoding of your choice, like [base-62](https://en.wikipedia.org/wiki/Base62) for example.

<strike>In the current implementation of TSID Creator, this is the only encoding.</strike>

### Why are there 3 TSID variants (256, 1024 and 4096)?

This can also seem confusing.

But, in fact, there is only one type of identifier implemented by TSID Creator.

What changes are the number of bits reserved for the node identifier and for the counter.

I could have just implemented the 1024 node variant, as that's what was used in Twitter Snowflake. I split it into 3 because I thought it would be convenient.

Today I realize that the 256 node variant is the most used.

### What is the difference between `TsidCreator` and `TsidFactory` classes?

`TsidCreator` class is the easiest way to generate TSIDs.

`TsidFactory` class is the factory that actually creates the TSIDs. This class can be configured to create TSIDs however you see fit. For example, you can change the amount of bits reserved for the node identifier, you can change the start date of the timestamp, you can change the random number generator, etc.

### What is the `Tsid` class?

`Tsid` class is a [value object](https://dev.to/kirekov/spring-boot-power-of-value-objects-1oah).

In some applications, it may be more convenient to use a value object than a basic data type like `long` or `String`.

### Why is the timestamp 42 bits?

Because it was the default in Snowflake Twitter IDs.

In fact, the Twitter Snowflake timestamp is 41 bits long. I added 1 bit to turn the TSID into an *unsigned* integer, doubling the lifetime of TSIDs. It also made integer format sorting consistent with string format sorting.

Some implementations of the concept have different bit counts for timestamps. For example, the Mastodon timestamp is 48 bits long.

In the current implementation of TSID Creator, this number of bits cannot be changed.

### Why is the node identifier 10 bits by default?

Because it was the default in Snowflake Twitter IDs.

If you want, you can use any number of bits between 0 and 20. But if you do that, you're also changing the number of bits in the counter.

In Twitter Snowflake, this node idea actually consisted of two parts: Datacenter ID and Worker ID. These two things added together give 10 bits.

### Why is counter 12 bits by default?

Because it was the default in Snowflake Twitter IDs.

If you want, you can use any number of bits between 2 and 22. But for that you have to change the number of bits of the node identifier.

------------------------------------------------------

*Nobody asked me any of this. I use this text format to try to better explain the decisions I had to make during the implementation of the TSID Creator. The questions I've included here are ones I think I would ask myself if I saw this project for the first time. Hope this is helpful.*
