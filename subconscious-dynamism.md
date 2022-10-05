The web’s secret superpower was that URLs are interpreted by the server dynamically. This enabled the evolution of CGI scripts and made the web an open-ended system.

What is analogous to a dynamic server in Subconscious?

## Geists as "servers"

C: I have imagined that it is geists (or something of their kin) and a presumed ability to let a geist resolve its referencing link (at least in part). Although the topology I imagined is different - instead of calling out to a server to do the work, you load the geist locally and invoke it by referencing it with a sublink.

G: Geists playing the role of the “server” is a compelling analogy. So you could reference something through a Geist and it will generate a response.

G: Maybe Sublinks file eventually becomes a Geist... Like how Tracery grammars will get retconned Geists.

C: Yes, as I have imagined structuring the data, all that sublinks does is give you pointers into your corpus. So, if you want your pointers to be decided for you, you could theoretically delegate the construction of the pointer set to a geist
It may be easier to think of it as an alternative set of pointers rather than a substitute.

G: If hashes are like our IP addresses, perhaps Geists are like DNS? `@geist/foo -> cid`.

G: Another way to see this is that any bytes can be made a cid so if a Geist produces a response and we also have a “publish”/“save” mechanism we can also do anything. As an alternative to requiring Geists to emit CIDs, we could have them emit responses (~ an HTTP response). Then it would become the responsibility of the hosting system to publish them. Depending on context, this might be a user action, or automatic.

C: Sublinks files, subtext files, all files, are presented as a generic SubDAG - a tuple of headers, body content and ancestry. If a Geist produces a SubDAG node, it can be used to represent any of our content types.

C: You could have an entire subspace emitted by a geist.

G: I perk up any time I see a universal API like this. Lego dot.

C: So you can name a geist catbot and get a kitten via `@catbot/kitten-of-the-day` or something.

C: Maybe one more idea: as you curate your "namefile" of named subspaces, perhaps you can "name" a geist to address into it directly as though it were a sovereign subspace.

C: Thinking of them as a sovereign subspace, capturing their output could be seen as analogous to capturing the output of another user's subspace (to the extent you want to facilitate moving notes from one subspace to another)

C: There is something I like a lot about the geist being a dynamic, sovereign subspace that you run locally: if we limit the geist externalities to the things a user may do with sublinks that means geists can invoke other geists without the danger of leaking user data (because other geists are also run locally)

G: There's something really cool about this. With Geists it's like you're bringing the dynamism "in house" into a space you control (your device or server). So if you imagine a FB equivalent in Subconscious terms, it would be a Geist that you choose to run on your instance, interpreted within the context of your data (which is  "dumb"  cids). E.g. `@facebook/notifications` would be something derived from your library of known CIDs.