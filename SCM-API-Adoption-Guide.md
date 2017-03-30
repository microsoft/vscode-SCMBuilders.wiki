# SCM API Adoption Guide

## Intro

As part of the April release, the SCM API will come out as a supported API. During the endgame week of the April release (March 27 - 31) there were many changes to the API. This guide aims to guide early API adopters toward adopting these changes in their SCM providers.

## Changes

### Summary

These are the commits which affected the API surface:

- [0999c132276ba48648a66300c21005d8a85a68a6](https://github.com/Microsoft/vscode/commit/0999c132276ba48648a66300c21005d8a85a68a6#diff-158dcbfd31a2238ddd6a89b8a4a23316)
- [ccfcbe6c6ff953bbf687a9f9db9b3ca7fe24f4e7](https://github.com/Microsoft/vscode/commit/ccfcbe6c6ff953bbf687a9f9db9b3ca7fe24f4e7#diff-158dcbfd31a2238ddd6a89b8a4a23316)
- [c2b0ea919386896fe9b3f9d798ac2d81402d02f0](https://github.com/Microsoft/vscode/commit/c2b0ea919386896fe9b3f9d798ac2d81402d02f0#diff-158dcbfd31a2238ddd6a89b8a4a23316)
- [a8b294585535b6327a92e32c3b7f9c580f7300b3](https://github.com/Microsoft/vscode/commit/a8b294585535b6327a92e32c3b7f9c580f7300b3#diff-158dcbfd31a2238ddd6a89b8a4a23316)

### Nomenclature

There have been a few name changes:

- `SCMProvider` → `SourceControl`
- `SCMResourceGroup` → `SourceControlResourceGroup`
- `SCMResource` → `SourceControlResourceState`
  - `SCMResource.sourceUri` → `SourceControlResourceState.resourceUri`

### Pull/push model

SCM implementers used to register their SCM providers this way:

```ts
const provider;
scm.registerSCMProvider(provider);
```

The new API doesn't force you to implement a specific interface. The API creates most of the objects for you. Here's how you can now do the equivalent:

```ts
const sourceControl = scm.createSourceControl(id, label);
```