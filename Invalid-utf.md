### Allow scalars to contain invalid UTF-8 and UTF-16

Current YAML prevents the use of UTF-8 in any byte-oriented interface if there is any possibility that a byte string will be needed that is not a valid UTF-8 encoding. This is _always_ true if the system being controlled does not enforce valid UTF-8, in particular systems that wish to transition from older encodings (so existing data is almost always not going to be valid UTF-8). Of particular concern are filenames on Unix/Linux systems.

All proposed "solutions" are all equivalent to "double encoding" the UTF-8, which actually produces (to a reader of the YAML file) ISO-8859-1 encoding. This will mean that strings that are real UTF-8 will be unreadable in the YAML file, while strings that happen to be ISO-8859-1 _will_ be readable! This is exactly counter-productive if the purpose is to try to transition _to_ Unicode, as it makes Unicode unreadable, while making the legacy encoding readable and thus encouraging it's use!

There are exactly equivalent problems for invalid UTF-16, at least in the official YAML spec. However due to the knowledge that such sequences can physically exist by Windows programmers, most (all?) implementations of YAML support this in various ways. There needs to be official support for invalid UTF-16 as well, and any design should be compatible with existing implementations.

### Proposed changes to quoted scalars for invalid UTF-8

It is only possible to place invalid UTF-8 in a scalar by using the double-quoted notation. My proposal is to alter the meaning of \xNN where NN is in the range 0x80-0xFF to instead indicate a "raw code unit" value. The meaning of \xNN for NN less than 0x80 is unchanged (but in effect compatible with this description).

Any API to a YAML-reading spec that retrieves a scalar in UTF-8 encoding would get a byte string where these escapes are turned into exactly this byte value, placed between the adjacent UTF-8 encoded characters or other raw byte values.

An API that returns UTF-16 (or UTF-32) would return code units (and thus Unicode characters) exactly equal to the value. This preserves compatibility with the current meaning of \xNN for such an api and is also much easier to describe (there are proposals to turn UTF-8 errors into 0xDC00+N in UTF-16 but I believe this will destroy the current useful ability to encode invalid UTF-16 into UTF-8 strings in a lossless manner).

A YAML-reading library _may_ provide an API that returns the offsets into the returned scalars that all raw code bytes are so that a reader may do some other action with these escapes.

It is possible to arrange several \xNN sequences in a row so that the bytes form a valid UTF-8 encoded character. I think this should, technically, be invalid YAML input. However implementations are unlikely to detect this and are allowed to interpret it as _either_ the same as \uNNNN for the matching character, or preserve the individual \xNN values. These rules allow an implementation to use UTF-8 internally, while not requiring it.

### Proposed changes to quoted scalars for invalid UTF-16

It is only possible to place invalid UTF-16 in a scalar by using the double-quoted notation. My proposal is to alter the meaning of \uNNNN where NNNN is in the range 0xD800 through 0xDFFF from being an invalid sequence to being a "raw code unit" value. The meaning of all other \uNNNN values is unchanged.

Any API to a YAML-reading library that retrieves a scalar in UTF-16 encoding would get exactly these word values, placed between the adjacent UTF-16 encoded characters or other raw code units.

Any API to a YAML-reading library that retrieves a scalar as UTF-8 will turn each of these into three bytes, using the obvious UTF-8 encoding of the values.

Any API to a YAML-reading library that retrieves a scalar as UTF-32 will turn each of these into the exactly matching Unicode code point.

A YAML-reading library _may_ provide an API that returns the offsets into the returned scalars that all raw code units are so that a reader may do some other action with these escapes.

It is possible to arrange two \uNNNN sequences in a row so that they form a valid UTF-16 encoded character. An implementation _must not_ interpret this as the matching \U00NNNNNN character. For instance the UTF-8 API must return 6 bytes, not 4, for this pair. This rule is necessary to allow a YAML output routine to be able to write arbitrary UTF-8 without excessive complexity in the quoting rules.

### Invalid encodings in YAML files

The YAML spec should state that invalid UTF-8 or UTF-16 in the input file is a parsing error.

However if an implementation decides (perhaps with an option switch) to not produce such errors, it _must_ interpret each invalid UTF-8 byte exactly the same as \xNN notation described above, and invalid UTF-16 words exactly the same as \uNNNN notation described above.

Such an option is useful to read YAML files produced by code that did not correctly quote it, or to make very light-weight YAML parsers.
