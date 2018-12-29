#### 01. Add in the root's `package.json`:

```json
{
  "private": true,
  "workspaces": [
    "packages/*"
  ]
}
```
#### 02. Install and initialize `lerna`:

To install:

```shell
yarn add lerna --dev
```

To initialize:

```shell
lerna init
```

#### 03. Done.

:)