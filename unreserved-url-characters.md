Related to [[slashlinks]], [[wikilinks]], [[wikilink title normalization]]

https://datatracker.ietf.org/doc/html/rfc3986

Unreserved characters:

```abnf
unreserved  = ALPHA / DIGIT / "-" / "." / "_" / "~"
```

The reserved characters have to be encoded only under certain circumstances. The reserved characters are:

```abnf
reserved    = gen-delims / sub-delims

gen-delims  = ":" / "/" / "?" / "#" / "[" / "]" / "@"

sub-delims  = "!" / "$" / "&" / "'" / "(" / ")"
            / "*" / "+" / "," / ";" / "="
```

> URI producing applications should percent-encode data octets that correspond to characters in the reserved set unless these characters are specifically allowed by the URI scheme to represent data in that component. ([#](https://datatracker.ietf.org/doc/html/rfc3986#:~:text=URI%20producing%20applications%20should%20percent%2Dencode%20data%20octets%20that%0A%20%20%20correspond%20to%20characters%20in%20the%20reserved%20set%20unless%20these%20characters%0A%20%20%20are%20specifically%20allowed%20by%20the%20URI%20scheme%20to%20represent%20data%20in%20that%0A%20%20%20component.))

## Allowed file name characters

[[allowed file name characters]] - `%` is allowed everywhere we care about. So, we could do:

```abnf
slashlink = "/" 1*body
body = reserved / unreserved
reserved = "%" / "/"
unreserved = ALPHA / DIGIT / "-" / "_"
```

...Which would allow special characters, including UTF16 characters to be encoded in a way that is portable for all (relevant) file systems.

## Lossy title normalization and unreserved URL characters

The set of unreserved URL characters is small enough that you cannot create lossless [[wikilink title normalization]] without reaching for reserved characters.