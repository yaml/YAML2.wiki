### Allow scalars to contain invalid UTF-8 and UTF-16

Current YAML prevents the use of UTF-8 in any byte-oriented interface if there is any possibility that a byte string will be needed that is not a valid UTF-8 encoding. This is _always_ true if the system being controlled does not enforce valid UTF-8, in particular systems that wish to transition from older encodings (so existing data is almost always not going to be valid UTF-8). Of particular concern are filenames on Unix/Linux systems.

All proposed "solutions" are all equivalent to "double encoding" the UTF-8, which actually produces (to a reader of the YAML file) ISO-8859-1 encoding. This will mean that strings that are real UTF-8 will be unreadable in the YAML file, while strings that happen to be ISO-8859-1 _will_ be readable! This is exactly counter-productive if the purpose is to try to transition _to_ Unicode, as it makes Unicode unreadable, while making the legacy encoding readable and thus encouraging it's use!

There are exactly equivalent problems for invalid UTF-16, at least in the official YAML spec. However due to the knowledge that such sequences can physically exist by Windows programmers, most (all?) implementations of YAML support this in various ways. There needs to be official support for invalid UTF-16 as well, and any design should be compatible with existing implementations.
