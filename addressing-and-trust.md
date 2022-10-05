An analogy for the relationship I see between DNS and IPFS.

- IPFS: this is what it is
- DNS: this is what it _means to me_

The trust involved in DNS, the fact that an origin is _owned_ and _mutable_ is used as a feature. When you reference a document via DNS, what you are referencing is:

```
<name> is what <bytes> means to <origin> at time <now>
```

By collecting a series of observations over time, you can understand what `<name>` has meant to `<origin>` over time.

When collecting observations, we snapshot both the DNS address, and the corresponding IPFS Content ID. This gives us the choice of:

- Pointing to what `<origin>` says `<name>` means `<now>`
- Pointing to the bytes of a particular observation by referencing content ID

Together, origins and Content IDs provide a mechanism for supporting pluralism. We can agree on the the bytes, while assigning differing meanings to those bytes (by pointing to differing bytes with the same `<name>`).

### Through the lens of Zooko's Triangle

Zookok's Triangle (https://web.archive.org/web/20011020191610/http://zooko.com/distnames.html) states that naming systems cannot be all three of these at once:

- Secure. The name reliably points to what it is supposed to, and not to an imposter.
- Decentralized. There is no central authority in the naming system that can fail, or be corrupted.
- Human-meaningful. The name makes sense and is memorable. gordonbrander.com, or @gordonbrander, for example.

Typical naming systems choose either secure-decentralized, or secure-meaningful.

The proposal above suggests we choose _both_ secure-decentralized _and_ secure-meaningful, by collecting the information needed to allow for either choice, and allowing authors to choose the one that is most appropriate for their circumstance.

## Related

- https://subconscious.substack.com/p/software-scarcity