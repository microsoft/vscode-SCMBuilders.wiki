# SCM API Adoption Guide

## Intro

We are releasing the SCM API as part of the March VS Code release.

During the endgame week of the March release (March 27 - 31) there were many changes to the API, given the excellent feedback we've received from early adopters and testers. This guide aims to help early API adopters adopt these changes in their pre-endgame SCM providers.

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
  - `SCMProvider.contextKey` → `SourceControl.id`
- `SCMResourceGroup` → `SourceControlResourceGroup`
  - `SCMResourceGroup.contextKey` → `SourceControlResourceGroup.id`
- `SCMResource` → `SourceControlResourceState`
  - `SCMResource.sourceUri` → `SourceControlResourceState.resourceUri`

### Pull/push model

The biggest change is in the way the Source Control model works. SCM implementers used to register their SCM providers this way:

```ts
const provider;
scm.registerSCMProvider(provider);
```

The new API doesn't force you to implement a specific interface; instead, it creates most of the objects for you. Here's how you can now do the equivalent:

```ts
const sourceControl = scm.createSourceControl(id, label);
const group = sourceControl.createResourceGroup(groupId, groupLabel);
group.resourceStates = [...];
```

### Menus

Menu rename: `scm/resource/context` → `scm/resourceState/context`.

Commands placed in the `scm/*` menus should expect the following arguments when invoked:

- `scm/title`: nothing
- `scm/resourceGroup/context`: the instance of SourceControlResourceGroup of its context
- `scm/resourceState/context`: the instances of SourceControlResourceState of its context (can be multiple, due to multiple selection in the changes view)

### Commands

Commands have become essential to this story and replaced some old API features.

#### `SourceControl.acceptInputCommand`

Instead of the global `scm.onDidAcceptInputValue` event, a `SourceControl` can now specify a command to be invoked when the user accepts the changes by pressing <kbd>Ctrl Enter</kbd> in the input box. Example:

```ts
sourceControl.acceptInputCommand = { command: 'git.commit', title: 'Commit' };
```

#### `SourceControl.statusBarCommands`

Instead of using the `scm.windowCreateStatusBarItem` API to have SCM related status bar items, a `SourceControl` can now specify a list of status bar commands, which will be placed in the status bar automatically, only when that `SourceControl` instance is active. Example:

```ts
sourceControl.statusBarCommands = [
  { command: 'git.sync', title: 'Sync' },
  { command: 'git.checkout', title: 'Checkout' },
]];
```

#### `SourceControlResourceState.command`

Instead of implementing the `SCMProvider.open` method to open a resource state, you can now specify an optional command which will be executed when a resource state is clicked in the UI. The command shall be passed the instance of `SourceControlResourceState` the user has clicked on, in its arguments upon invocation.

### Misc

#### `activeProvider`

Given all the previous changes, the notion of an active provider is irrelevant, so it was removed.

---

As usual, refer to the [git extension](https://github.com/Microsoft/vscode/tree/master/extensions/git) for usage example.

You can file issues on the [vscode](https://github.com/Microsoft/vscode) repository and ping @joaomoreno.