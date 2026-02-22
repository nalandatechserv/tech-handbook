# Configure `git`
Configure git for command line usage and collaborate development.

#### Table of Contents
- [Scope of git config](#scope-of-git-config)
- [List git config](#list-git-config)
- [Set default editor](#set-default-editor)
- [Set developer identity](#set-developer-identity)

## <a name="scope-of-git-config"></a> Scope of `git` config
Each `git` config falls within a config scope. The releavant scopes are in the table below.

| Scope  | Command line flag | Significance              |
|--------|-------------------|:--------------------------|
| local  | --local           | local to a git repository |
| global | --global          | global for the linux user |
| system | --system          | system wide for all users |


To set config in a particular scope, pass the command line flag for that scope after command
`git config`, as in the command template below

```shell
git config --flag <config-variable> <config-value>
```

#### Recommendation on scope
For `git` config which is applicable across many repositories, set them in `global` scope. This
will allow to avoid setting config in scope for many individual project repositories.


## <a name="list-git-config"></a> List `git` config

To list git config variables set in a particualr scope, pass the command line flag for that
scope as in the command template below

```shell
git config --<scope> -l
```

## <a name="set-default-editor"></a> Set default editor

To set `Visual Studio Code` as default editor, run the following command

```shell
git config --<scope> core.editor "code -w"
```

## <a name="set-developer-identity"></a> Set developer identity
To set developer identity, run the following command

```shell
git config --<scope> user.name "Your Name"
git config --<scope> user.email "your.email@example.com"
```
