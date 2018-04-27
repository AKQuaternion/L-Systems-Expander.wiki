# GitHub
[How to write a Git commit message](https://chris.beams.io/posts/git-commit/)

[GitHub's guide to mastering issues](https://guides.github.com/features/issues/)

[Writing useful GitHub issues](https://upthemes.com/blog/2014/02/writing-useful-github-issues/) See the links at the bottom for more on this topic.

We follow the [OneFlow branching and workflow model](http://endoflineblog.com/oneflow-a-git-branching-model-and-workflow). For feature branches, we use any of options 1, 2, or 3, depending on judgement of how we want the history to look. Note that option 1 requires no rebase if there have been no intervening commits to master.

We use [Semantic Versioning 2.0.0](https://semver.org/) although we are not yet past the 0.x.y stage.

# C++ Coding Standards
In general, we try to follow the [ISO C++ Core Guidelines](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md). Notable exceptions include
* Identifiers use `camelCase`
* User defined classes start with capital letters
* Member variables start with an underscore

In particular:
Each class will be implemented in a separate .cpp/.hpp file. All member functions will be defined in the .cpp file. (If profiling ever indicates we need inline functions, this rule may be revisited.)

It is permitted to put an entire class hierarchy in one set of .cpp/.hpp files, but derived classes may also be placed in separate files.

We use LLVM coding standards for include file order:
1. Main Module Header
2. Local/Private Headers
3. System #includes
and each category should be sorted lexicographically by the full path.