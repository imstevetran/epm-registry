# The Elysium package registry

Packages for [Elysium](https://github.com/imstevetran/elysium): `elysium add <name>`
installs one, `elysium publish` sends one of your own (`@org/name`), and
`elysium add <npm package>` ports one from npm and sends the port here.

Each package is a pull request that adds only its tarball
(`packages/@org/name-version.tar.gz`) and its entry in `registry.json`.

## The automated review

Every pull request is reviewed by `elysium registry review`:

- **What changes:** one tarball added, one package or one version added to
  registry.json. Nothing else, and a published version never changes.
- **Who publishes:** a port (`@npm/...`) is its first porter's; an org's
  packages are its owner's (or a package's collaborators'). A new org is its
  first publisher's.
- **The tarball:** plain files with paths inside the package, at most 5 MB
  (20 MB unpacked), no links, no macOS metadata.
- **The package:** its elysium.json names it and its version as filed, an
  entry file that's there, and an open-source license, with the license's
  text. A port's license is the same as npm's.
- **Its code:** it type-checks, its own tests pass, and its imports stay
  inside the package.
- **For people and for AI agents:** no hidden characters (zero-width or
  ones that reorder text), and no text that tries to give an AI coding agent
  orders (`elysium add` shows a package's description and functions to
  whoever added it, often an agent).

When every check passes, it's merged right away. A pull request whose code
reaches outside itself (files, the network, the environment, a server,
platform code), or that has text aimed at AI agents, gets the
`needs-review` label and waits for a person. One with a problem gets a
comment saying what to change; a new commit reviews it again.

### How it's kept safe

- The **Review** workflow runs the package's tests, so it treats the pull
  request as untrusted: it has no secrets and can't write.
- The **Merge** workflow runs from this repository's main branch, never from
  a pull request. It reviews the pull request again without running its
  code, and merges only when that review and the tests pass. Pull request
  values reach its commands only through environment variables.
