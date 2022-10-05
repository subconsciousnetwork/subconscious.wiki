# Design notes

## Scratch

- [x] Sensemaking: try mapping prompts and personas on top of diverge/converge. This might allow us to develop a systematized set of personas and provocations.
- [ ] Sketch out basic versions of top 5 story types

## Direction

An algorithmic home feed view that surfaces generative prompts. The feed uses simple local-first algorithms to generate updates (recent notes and also prompts) from your notes. The design goal is spark new ideas and connections.

See [[prompt/tips]].

Observations:

- Links can be used to direct the feed toward a useful framing. The algorithm doesn't have to be very smart.
- Perhaps we should have prompts underneath individual notes as well?
- Cards scale, non-card layouts offer more flexibility with layouts, staging, can make smaller catalogs feel bigger.

Structure:

- Is it a feed, or a report at this point?
- Think about links you can click to direct what shows up in the feed.

Design:

- **How should it make me feel?** Curious, open, surprised, thoughtful.
- **What is the design goal?** Primary: creative divergence. Secondary: creative convergence. Tertiary: reminders.

Further notes:

- "Tarot for thought" https://twitter.com/gordonbrander/status/1369366534162964491?s=20

## Structure

Three kinds of feed:

- Endless scroll (Facebook)
  - A sequence of cards
- Fixed-length page (Co-Star)
  - A single page per day.
  - The structure of the page itself may be curated. An artifact, rather than a list.
  - The ability to craft the design of the structure can make a small artifact feel big.
- Daily servings (Photos "For You", Futureland, Meditation apps)
  - Somewhere between Co-Star and Facebook.
  - The feed is broken up into daily reports/selections
  - Has some of the design possibilities of both.  

# Alpha design

High-level:

- Generative feed
  - ~3-5 screens long
  - Possibility: thematic constructions
- [[Prompt/opening]]. 1 opening phrase to invite into the [[magic circle]].
- Stories constructed via generative grammar
  - The algorithm in a generative grammar can be remarkably simple... even just randomness. The "sense" comes from the structure of the grammar.
  - Library of stories and prompts. See [[prompt]], and [[subconscious/geists]]
    - Some stored as notes, tagged with e.g. `/prompt`, `/story`, etc
    - Others stored as grammars (probably .json)
    - Each prompt has a deeper description you can link into that explains and asks follow-up questions
    - Could store everything under `special` namespace
- Generate once per day, or up to 2-3 times per day?

Specific:

- Concept 1: stories
  - Cover sheet
    - "Good morning. It's 10:00am on Thursday, November 19. Some threads to pull on."
    - Topline provocation "the lens of the..."
  - 3-5 stories, different templates
    - Key note, or key provocation
    - Provocations
    - Action
- Concept 2: cards
  - Cover sheet
    - "Good morning. It's 10:00am on Thursday, November 19. Some threads to pull on."
  - 3-5 cards, each directly related to a Geist
  - Tumblr as prior art. Several card types.
- Concept 3: notes and provocations
  - Intersperse action-oriented cards, such as "link suggestions" with provocations ("oblique strategy" style)
- Concept 4: zoomable cards
  - Each card has a teaser view, and a zoom-in view, like the App Store
  - A card has a key note, or key provocation
  - Each card probably has an illustration
  - Zooming in gives you followup provocations, focused in on that note, topic, or provocations
- Concept 5: "brought to you by"
  - "This provocation brought to you by: The Empress"
  - Themed daily provocations. Sort prompts and provocations by character, using either [[Jungian Archetypes]] or [[tarot]] arcana.

In future, this space may evolve to have a “cover sheet” (generative grammar section) followed by a feed (things you follow). 

## Geists

See [[Subconscious/Geists]] and [[prompt]].

## Future

The hard-coded update types will eventually be replaced by a "follow" model in multiplayer Subconscious. You can follow two kinds of entities:

- Subspaces, which publish public notes from that Subspace
- Geists, which are sandboxed bots/scripts that publish updates locally

Each of these entities publishes something conceptually like an RSS feed that you can follow. By following/unfollowing you will be able to tune the mix of your feed.

The update types above get factored out into pre-installed Geists. Geists themselves become something you can install via URL. They are probably going to be WASM-based.