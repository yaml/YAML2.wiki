Typically

    d: !!float 123             # also a float via explicit data type prefixed by (!!)
    e: !!str 123               # a string, disambiguated by explicit type
    f: !!str Yes               # a string via explicit type    

What if it's like this?

    d: (float) 123             # also a float via explicit data type prefixed by (!!)
    e: (str) 123               # a string, disambiguated by explicit type
    f: (str) Yes               # a string via explicit type    

