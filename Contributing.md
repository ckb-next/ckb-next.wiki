You can contribute to the project by [opening a pull request](https://github.com/ckb-next/ckb-next/pulls). If you'd like to contribute but don't know what you can do, take a look at [the issue tracker](https://github.com/ckb-next/ckb-next/issues) and see if any features/problems are still unresolved. Feel free to ask if you'd like some ideas.

If you want to work on something big or what is not yet on the issue tracker, please [contact us](https://github.com/ckb-next/ckb-next#contact) first.

## Contribute to this Wiki

To make changes, you'll need to make your changes and put them in a patch. Once you have the patch, you'll submit it in an issue as well as a changelog.

1. Make your edits
2. Stage your changes

```
$ git add filename.md
```

3. make sure your changes have been changed

```
$ git status
```

```
On branch master
Your branch is up to date with 'origin/master'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   Home.md

```

4. commit your changes

```
git commit -m "This is my commit message"
```

5. Create the patch from the last commit

```
git format-patch -1 HEAD
```

```
0001-This-is-my-commit-message.patch
```

6. Submit the patch via an [enhancement issue](https://github.com/ckb-next/ckb-next/issues/new?assignees=&labels=enhancement&template=feature-request.yml) along with a changelog.
