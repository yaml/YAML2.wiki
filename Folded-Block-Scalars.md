Folded Block Scalars should be removed from the language. They offer almost no abilities not offered by the other forms, and yet are hardly ever implemented correctly. Folded scalars have a lot of edge cases.

    folded: >
      This content is
      folded and has trailing newline.
    quoted:
      "This content is
      folded and has trailing newline.\n"

NOTE: We should write some tests to see which implementations get this right. 

## Tests

This:

    x: >
      foo
      bar
      baz

Produces:

    {"x": "foo bar baz\n"}

This:

    x: >
      foo
       bar
      baz

Produces:

    {"x": "foo\n bar\nbaz\n"}

That is probably to precious. It uses a wiki-ish syntaxism that doesn't belong in YAML. No emitter would produce it. And no human would remember how it works. So it is not useful.

## Proposal to replace folded with new quoting rules

The only thing that folded offers us over quoted folding, is a trailing newline.

Currently:

    x: "foo
      "
    y: "foo "

produce the same values. There is probably no usage of the first form. So we should make this work:

    x: "foo
      "
    y: "foo\n"
    z: >
      foo

all produce the same value.

Further, these two are currently the same:

    x: "
      foo"
    y: " foo"

You would never see the first in real life. So we make it:

    x: "
      foo"
    y: "foo"

Then we can make the following work:

    x1: "
      foo"
    y1: "foo"
    z1: >-
      foo
    x2: "
      foo
      "
    y2: "foo\n"
    z2: >
      foo

This means that when you have a folded paragraph, you don't need to put the first line on the same line as the key (to avoid the extra space).

    folded paragraph: "
      This means that when you have a folded paragraph, you don't need to put
      the first line on the same line as the key (to avoid the extra space)."

Looks great! We have completely obviated any usefulness of the folded scalar form.

Getting rid of the folded form that nobody really understands, will be a good move for YAML, whose detractors think it is too complicated.

## Comments

At first read, your conclusion seems like a nice one. But then that trailing quote strikes me as out of place relative the the first, and I start to wonder did we really gain anything in this trade.
I also want to ask how this picture might change if YAML adopts the literal format as the default format.



