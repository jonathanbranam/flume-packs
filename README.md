# flume-packs

Packs for flume. A pack is a folder of text (workflows, guides, roles and
templates) that changes what flume tells the agents working in a project.

Each folder at the top level of this repository that holds a `pack.yaml` is one
pack:

- `web-ui`: guides for browser work: checking a page before calling it done,
  known browser and phone problems, and building prototypes.

## Installing a pack

In your flume workspace, list the packs in this repository:

```sh
flume pack install https://github.com/jonathanbranam/flume-packs
```

Then install one by its folder name, for the whole workspace or for one project:

```sh
flume pack install https://github.com/jonathanbranam/flume-packs PACK
flume pack install https://github.com/jonathanbranam/flume-packs PACK --project PROJECT
```

Flume copies the pack into your workspace's files and commits it there. Run
`flume check` afterwards. `flume pack update PACK` fetches a newer version, and
`flume pack remove PACK` takes it out. `flume help packs` has the rest.
