# Conventions

Here we introduce some common conventions between everybody with a write access to the repository.

## Tags and releases

#### Annotated tags
Except being annotated, they are in form `vA.B.C`, where `A`,`B`,`C` are numbers, for example: `v0.2.7`

### `master` branch

* code on this branch is tagged with an **annotated tag**
* code on this branch is tagged only when we are ready to release the next iteration
* GitHub's release (e. g. through GitHub's UI) is made ASAP after the tag is pushed
* tags follow [semver](http://semver.org/)

If you make a release, remember __not__ to do `git push --tags`! Always push only the new tag: `git push <tag>`.