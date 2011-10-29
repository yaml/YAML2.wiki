Folded Block Scalars should be removed from the language. They offer almost no abilities not offered by the other forms, and yet are hardly ever implemented correctly. Folded scalars have a lot of edge cases.

    folded: >
      This content is
      folded and has trailing newline.
    quoted:
      "This content is
      folded and has trailing newline.\n"

NOTE: We should write some tests to see which implementations get this right. 