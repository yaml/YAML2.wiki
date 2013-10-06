This document is based off experience to date. Some of the assertions made here
are strawmen, some are concrete. (ie YAML is a work in progress).

Join #yaml on irc.freenode.net to join the discussion.

----

# The YAML Stack

When most people think of YAML processing they think of 2 specific functions:
`Load` and `Dump`. `Load` takes a YAML stream of unicode chars and turns it
into a native language object, and `Dump` does the reverse. It seems very
simple, and that's intentional, but what happens underneath is complex.

Load and Dump each have a "stack" of processing phases that information is
transformed through. Each phase takes information from one defined state to
another. There are 4 states: Character Stream, Event Tree, Node Graph, Native
Object. Each stack has 3 phases, each taking data from one state to the next.

For example in the Load stack we want to transform from Stream to Object state.
The 3 phases are Parse, Compose, Construct. Parse goes from Stream to Tree,
then Compose goes from Tree to Graph, and finally Construct goes from Graph to
Object. Conversely, the Dump stack has the Deconstruct, Decompose and Emit
phases to go in the opposite direction.

It looks like this:

    Load Stack                       Dump Stack
    ===========================================
             ┌>    Native Object    >┐
             ^                       v
     Construct                       Deconstruct
             ^                       v
             ^      Node Graph       v
             ^                       v
       Compose                       Decompose
             ^                       v
             ^      Event Tree       v
             ^                       v
         Parse                       Emit
             ^                       v
             └<  Character Stream   <┘

As YAML information travels through the Load Stack, specific information from
the character stream is used and discarded. Going the other way, through the
Dump stack, the same specifics must be added back, to create the desired
stream.

The foremost principle in the YAML language is that it should be human
friendly. Easy to read, understand and write. Syntax and extra information is
kept to a minimum. All the …

In each phase, there are a number of steps to be taken. The following is a
general description of the steps.

## Parse Phase

The parser takes a YAML character stream and turns it into a stream of events.
There are 10 YAML event types:

* start-stream
* end-stream
* start-document
* end-document
* start-mapping  (tag, anchor)
* end-mapping
* start-sequence (tag, anchor)
* end-sequence
* scalar         (value, tag, anchor, implicit)
* alias          (anchor)

In addition to parsing, there are certain tasks the parser must perform:

1. Explicit tags are made fully qualified. (Apply %TAG rules).
2. Unescaping, folding and/or chomping of string values must be performed
   according to the rules of the scalar quoting styles.
3. Plain scalars and scalars with an explicit tag of '!' should have the
   'implicit' flag set to true.

Note: No other transformations should take place in the Parse phase.

Information consumed (not preserved):

* Comments
* Formatting whitespace
* Scalar quoting style
* Scalar escaping
* Headers/separators
* %TAG directives

## Compose Phase

The composer turns events into a YAML in-memory, cyclic graph of nodes.

1. Connect alias nodes to their anchor node.
2. Assign tags to nodes with no explicit tag.
3. Canonicalize scalar values.
4. Detect duplicate mapping keys.

Information consumed:

* Node kind
* Key order
* Anchor/Alias names
* Implicit flag

## Construct Phase

The constructor turns the YAML node graph into its final form, usually nested
objects in the/a runtime model of the programming language being used.

For every tag used in the graph, there should be a transform method to create
the native object.

* Recursively call the registered transform for each node.
* Use the return value as the final native object.

Information consumed:

* Tags

## Deconstuct Phase

This is the first phase of the Dump stack. When dumping, each phase needs to
"unconsume" or *generate* the matching extraneous information that is
"consumed" in the Load stack.

Every native object type has a transform method to create a YAML node for the
graph.

* Recursively call the deconstruct transform for each native object.
* Insert the return value into the Node Graph.

Information generated:

* Tags for all nodes.

## Decompose Phase

Turn the graph into a series of events:

1. Generate anchor and alias names for nodes with mulitple references.
2. Remove tags that don't need to be explicit.
3. Transform scalars from canonical to desired form.

Information generated:

* Node kind
* Key order
* Anchor/Alias names
* Implicit flag

## Emit Phase

Create the final Unicode stream, that is the desired YAML output.

1. Emit %TAG directives if needed and desired.
2. Escape, fold and otherwise prepare the string values according to the rules
   of the scalar quoting styles desired.
3. Emit nodes in the requested style if permittable, else in a permittable
   style.

Information generated:

* Formatting whitespace
* Scalar quoting style
* Scalar escaping
* Headers/separators
* %TAG directives

# YAML Schema

YAML has a concept that is often referred to as "Schema", although it is bigger
in scope than normal usages of that word. Loosely, Schema means all the
information not explicitly found inside a YAML stream, that is needed for YAML
processing (Loading/Dumping). This section will attempt to further clarify the
concept of Schema.

Schema info comes from at least 4 places:

1. Hardcoded into specific YAML framework implementations.
2. Configuration options specified by users of these frameworks.
3. Transforms provided in OO classes. (to_yaml, from_yaml).
4. Schema definition documents associated with a YAML operation.

Note: In 2013, #4 does not really exist.

YAML documents are purposely ambiguous. By themselves, they mean nothing. Or
rather no specific meaning can be inferred. To know what a YAML document
*means*, you must associate it with a Schema.

In pratice, this ends up being not noticed. For example, you dump a Ruby object
with the Psych framework, and you get an expected YAML stream. No schema was
used. Right?

Wrong. Psych *is* the schema. It has rules for what to do when. Maybe some of
the objects had classes with YAML transforms defined. Those were part of the
Schema you used. Maybe you used an option to sort mapping keys on output. That
also was part of your Schema.

This is all good. It weighs ease-of-use vs ownership/responsibility and puts
everything in the right place.

The problem is that it has not been made clear to implementors by the yaml-core
group, how exactly to apply schema. More importantly it has not been made clear
what the default schema (no config or class transforms) should be.

In practice, the most important thing an implementation should do is make sure
that it can equivalently load any object that it dumps. In other words, it
should roundtrip within its own, handcrafter Schema.

Of secondary concern is roundtripping across implematations. This is where JSON
has succeeded and YAML has failed, so far.

In YAML there are 3 Kinds of Nodes (map/seq/scalar). Each node has a Type.
Every Type has a Tag, which is a URL. The URL uses a domain name owned by
somebody (some entity). That entity can *define* any number of Types. How this
is done has never been made clear.

A long time ago (pre-2005) yaml-core made some type definitions and posted them
here: http://yaml.org/type/. Many implementors assumed that they needed to
support all these types, and apply them in their *default* schema. (This is not
the case.)

At some point a year or two later, yaml-core loosely decided that the only
reasonable schema to use was one containing the data types supported by JSON.

More specifically, the implicit scalars true/false/null should be loaded as
their boolean and null objects. An implicit scalar that looks like a JSON
number should be loaded as a number object. An empty implicit scalar should be
loaded as a null object. Any other scalar should be loaded as a string.

That's what the default schema should do. If it did that, then roundtripping of
native objects that only use JSON types, would work in YAML.

But what about timestamp (<-- insert your favorite type here)?

The yaml.org defined types are certainly useful and should be supported... but
not in the default schema. That is to say, the user of the implementation needs
to indicate somehow that they want to include timestamp in the Schema. Usually
this type of thing is done via configuration of the loader and dumper objects,
but there are other ways to do it.

If there was a common set of types (schema) they could be bundled into a config
option. There could also be an implementation that used a non-standard schema
as the default. Say, Psych::AllYamlTypes, or somesuch, if this was a really
common thing. This makes expectations clear.

Finally, the most powerful solution is to have a YSD (YAML Schema Document)
that clearly defines your intended schema and associate that with your YAML
processing.

There is no such thing yet, but "we are working on it". We also need to figure
out how Schema docs are associates and/or discovered by YAML tools.

Join #yaml on irc.freenode.net to join the discussion.
