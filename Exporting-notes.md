## Copying notes from iOS

**Difficulty level**: Beginner

- Notes in Subconscious can either be **Public** (on the Noosphere network), or **Drafts** (saved on the local file system).
- By converting your notes to drafts, you can access them on the local file system.
- From there, you can copy/export all of your notes using the iOS Files app.

### 1. Find public notes

A small indicator appears next to notes:

- Public notes have a circular network icon
- Draft notes have an empty circle icon

### 2. Convert public note to a local draft

Open the note you want to export. At the top of the note, you'll see a toolbar with the note's address. Tap the toolbar, and a sheet will appear.

<img width="480" src="https://github.com/subconsciousnetwork/subconscious/assets/58421/2ecf4f0c-6e04-45c8-8a0e-b88b3a45fb1d">

<img width="480" src="https://github.com/subconsciousnetwork/subconscious/assets/58421/8cd223b5-7d76-4188-b229-8726b576438f">

## Syncing notes to desktop with orb CLI

**Difficulty level**: Advanced

This approach takes a bit of setup and requires some software development experience, it but allows for two-way syncing between the app and your laptop.

### 1. Copy your sphere info on iOS

- Open Subconscious
- Navigate to Settings
- Navigate to Gateway & copy your Gateway URL

<img width="480" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/b8682b6e-0b5a-4926-b500-85cc70d4f52a">

- Navigate to Settings -> Sphere and copy your `DID`

<img width="480" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/b84cecfd-1095-4513-80a7-12703708b03c">

- Within Settings -> Sphere navigate to Authorization

Before we can authorize a new client, we have to prepare it.

### 2. Set up orb on your desktop

- Clone `noosphere` from https://github.com/subconsciousnetwork/noosphere/
- Install Rust tooling
- Build the `orb` with `cargo install --path rust/noosphere-cli`
- Create a folder to hold the sphere `mkdir sphere && cd sphere`
- Create a new key `orb key create my-key` (the name can be anything you like, but must match later)

### 3. Sync notes to your desktop

Run `orb sphere join --local-key my-key --gateway-url <YOUR GATEWAY URL> <YOUR DID>`

You will see output:

```
In order to join the sphere, another client must authorize your local key
This is the local key's ID; share it with an authorized client:

  did:key:z6MkjFq...

Hint: if the authorized client is also using the "orb" CLI, you can use this command from the existing workspace to authorize the new key:

  orb auth add did:key:z6MkjFq...

Once authorized, you will get a code.
Type or paste the code here and press enter:
```

Copy the local key's DID from above and paste it into the `DID` field of the Authorization form on iOS, supply a name for the authorization.

<img width="480" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/2fbff349-9734-45cc-9349-df99aa0dd5e5">

Submit the form and you will receive an `authorization` which you can copy / share.

<img width="480" src="https://github.com/subconsciousnetwork/subconscious/assets/5009316/b5713e6d-8caf-4b4a-94e3-65aefa66856b">

Back on your computer, paste this authorization into the (still waiting) orb command.

Once authorized, run `orb sphere status` to check the local state and run `orb sphere sync` to sync your notes to the filesystem.