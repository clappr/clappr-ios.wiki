## Dependencies
> Clappr tries to not include dependencies, always targeting to be as simple and smaller as possible, and avoiding conflict with other third-party libraries that could be used in other projects.

Clappr uses [Carthage](https://github.com/Carthage/Carthage) for managing its dependencies.

```sh
$ carthage bootstrap
```
All of the dependencies will be built, or downloaded to `Carthage\Checkouts` directory.

> If you opened your Xcode project before run the `carthage update`, maybe you'll have to add the `.framework` files to your build settings manually.

> If you need to update a dependency version, since Clappr is distributed on CocoaPods and Carthage, you need to update on both files: `Cartfile` and `Clappr.podspec`. 

- [Kingfisher](https://github.com/onevcat/Kingfisher): A lightweight, pure-Swift library for downloading and caching images from the web.
- [Quick / Nimble](https://github.com/quick/quick): *Test only*

## Getting Started
We have three targets on the Clappr project:

- **Clappr_Example**: Run a simple instance of the player.
- **Clappr_Tests**: Unit tests project. You can run the tests by pressing `⌘+U` or `Product > Test`
- **Clappr**: Contains the source code of the framework

## Workflow
Currently, our workflow is based on [this model](http://nvie.com/posts/a-successful-git-branching-model/). To help follow that idea, we're using the [gitflow](https://github.com/nvie/gitflow) tool.

After downloading the project, you should run:

```
$ git flow init

Which branch should be used for bringing forth production releases?
Branch name for production releases: [] master
Which branch should be used for integration of the "next release"?
Branch name for "next release" development: [master] dev
How to name your supporting branch prefixes?
Feature branches? [feature/]
Release branches? [release/]
Hotfix branches? [hotfix/]
Support branches? [support/]
Version tag prefix? []
```

The git-flow configurations will be saved on the `.git/config` file.

> In case of make a mistake, you can run `git flow init -f`, which will force the reconfiguration.

You can start a new feature by using `git flow feature start <feature_name>`.
Create a Pull Request for you new branch, and set the label as `in progress`.