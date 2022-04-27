<!-- @format -->

# Literal Characters

Match a literal character .
The letter A matches the letter A in a string.
It's sensitive by default

/car/ matches "car'

/car/ matches the first three letters of "carnival"

It doesn't matches the entire string.

# Standar (non-global) matching

The earliest (leftmost) match is always preferred.
It is going toread the string from the letf to right
And when it comes to the first match in the string, it will stop

/zz/ pizzazz , it will match the first zz not the second one

# Global matching

All matches are foiund throughout the text`

/zz/g pizzazz match both zz
