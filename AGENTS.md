# Working on gitea-repo-config

Exercise configuration changes in `Gitea.Declarative.Test` with `Gitea.InMemory`. Keep tests independent of live Gitea instances.

Run these checks from the repository root.

```sh
nix develop -c dotnet build
nix develop -c dotnet test
```
