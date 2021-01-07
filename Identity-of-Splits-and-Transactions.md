acc is `gnucash.gnucash_core.Account`

    sl1 = acc.GetSplitList()
    sl2 = acc.GetSplitList()

## The splits compare to identity

    sl1[0] == sl2[0]
    => True

The comparison is done by `Split.__eq__`

    def __eq__(self, other):
         return self.Equal(other, True, False, False)

This is `xaccSplitEqual` in Split.c

## The python object are separate objects
    sl1[0]
    <gnucash.gnucash_core.Split at 0x7f42bc6902b0>

    sl2[0]
    <gnucash.gnucash_core.Split at 0x7f42bc6902b0>

`0x7f42bc6902b0 != 0x7f42bc6902b0`

## The swig instances are separate objects

    sl1[0].instance
    <Swig Object of type 'Split *' at 0x7f42bc6d1f30>

    sl2[0].instance
    <Swig Object of type 'Split *' at 0x7f42bee11150>

    0x7f42bc6d1f30 != 0x7f42bee11150

## Questions
* are objects identical on the c(++)-level?
* should objects be identical on the python level?

I had expected to get identical Split objects on the python level and was surprised when I didn't.


