SuperCollider uses [pre-commit](pre-commit.com) as a tool to manage the formatting and linting setup of its C++ code base.
Instead of [setting up the `clang-format` formatting chain](https://github.com/supercollider/supercollider/wiki/Cpp-formatting-instructions) manually by oneself, pre-commit allows to take care of the installation of the formatting dependencies and runs the formatting procedure before any code is committed.
This makes committing not properly formatted code not possible.

<!-- TOC start (generated with https://derlin.github.io/bitdowntoc/) -->

- [Installation](#installation)
- [Setup](#setup)
- [Doing commits](#doing-commits)
- [Example](#example)
- [Run `pre-commit` on all files](#run-pre-commit-on-all-files)
- [Uninstall](#uninstall)

<!-- TOC end -->

## Installation

`pre-commit` requires a Python 3 installation.
The Python package manager `pip` can then be used to install `pre-commit` system-wide via

```shell
pip3 install pre-commit

# if the above command fails, the pip installation maybe linked to "pip"
pip install pre-commit
```

On macOS with Homebrew installation of Python3, installing pip packages system-wide is disabled by default. 
However, `pre-commit` is available as a separate Homebrew formula, so on macOS you can install `pre-commit` with:
```shell
brew install pre-commit
```

After installation, pre-commit should be available as a command.

```shell
❯ pre-commit --version
pre-commit 3.4.0
```

If this does not work, check if the `PATH` variable includes a path to your Python binaries.

## Setup

Once pre-commit has been installed, it is time to activate it for the SuperCollider repository.
The following command needs to be executed in the working directory of the local SuperCollider git repository

```shell
❯ pre-commit install
pre-commit installed at .git/hooks/pre-commit
```

## Doing commits

Each time before a commit is now performed, pre-commit verifies that the commit passes a defined set of rules (see `.pre-commit-config.yaml`) by running a set of scripts.
Additionally, pre-commit will also take care of setting up any necessary dependencies to run these formatting scripts.

If these checks fail, or change the source code in any way, the commit will "fail" via pre-commit, and it will show which step failed.
The formatting required to make the commit pass has been automatically applied by pre-commit.
In order for the commit to pass, these changes need to be added by staging them with `git add`.

Once all checks of pre-commit succeed, the commit will be actually performed.

## Example

Given the following staged changes which violate our formatting rules

```diff
diff --git a/lang/LangSource/SC_LanguageConfig.cpp b/lang/LangSource/SC_LanguageConfig.cpp
index f4b22c293..dab935ec1 100644
--- a/lang/LangSource/SC_LanguageConfig.cpp
+++ b/lang/LangSource/SC_LanguageConfig.cpp
@@ -95,7 +95,9 @@ bool SC_LanguageConfig::forEachIncludedDirectory(bool (*func)(const Path&)) cons
 
 bool SC_LanguageConfig::pathIsExcluded(const Path& path) const { return findPath(mExcludedDirectories, path); }
 
-bool SC_LanguageConfig::addIncludedDirectory(const Path& path) { return addPath(mIncludedDirectories, path); }
+bool SC_LanguageConfig::addIncludedDirectory(const
+Path& 
+iWantThisRenamed) { return addPath(mIncludedDirectories, path); }
 
 bool SC_LanguageConfig::addExcludedDirectory(const Path& path) { return addPath(mExcludedDirectories, path); }
```

```shell
❯ git status
On branch pre-commit
Your branch is up to date with 'fork/pre-commit'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   lang/LangSource/SC_LanguageConfig.cpp
```

When committing this changes, `pre-commit` will verify if the commit is vaild

```shell
❯ git commit -m "this will fail"
Check for merge conflicts................................................Passed
Check for case conflicts.................................................Passed
Format C++ code..........................................................Failed
- hook id: clang_format
- files were modified by this hook
Lint C++ code............................................................Passed
```

The formatter changed a file and therefore it failed.
`git diff` shows the changes between staged files and current state, which include the proposed changes by the formatter.

```diff
diff --git a/lang/LangSource/SC_LanguageConfig.cpp b/lang/LangSource/SC_LanguageConfig.cpp
index dab935ec1..849287b2d 100644
--- a/lang/LangSource/SC_LanguageConfig.cpp
+++ b/lang/LangSource/SC_LanguageConfig.cpp
@@ -95,9 +95,9 @@ bool SC_LanguageConfig::forEachIncludedDirectory(bool (*func)(const Path&)) cons
 
 bool SC_LanguageConfig::pathIsExcluded(const Path& path) const { return findPath(mExcludedDirectories, path); }
 
-bool SC_LanguageConfig::addIncludedDirectory(const
-Path& 
-iWantThisRenamed) { return addPath(mIncludedDirectories, path); }
+bool SC_LanguageConfig::addIncludedDirectory(const Path& iWantThisRenamed) {
+    return addPath(mIncludedDirectories, path);
+}
 
 bool SC_LanguageConfig::addExcludedDirectory(const Path& path) { return addPath(mExcludedDirectories, pat
h); }
```

After verifying that the changes by the formatter are good, the changes can be added to the staged files via `git add lang/LangSource/SC_LanguageConfig.cpp` and now, `git commit -m "this will work"` will succeed.

## Run `pre-commit` on all files

It may be necessary to verify all files within the repository, e.g. if there have been commits without proper formatting (e.g. turned off pre-commit) or to verify the state of the whole repository (which is done in CI).

Normally it is possible to trigger such a run with `pre-commit run --all-files`, but for performance reasons it is necessary to additionally set the `FULL_CHECK` environment variable to enable C++ linting and formatting across all files (see https://github.com/supercollider/supercollider/pull/6344).

The command to run a pre-commit check on all files is therefore

```shell
FULL_CHECK=1 pre-commit run --all-files
```

## Uninstall

It is possible to turn off pre-commit, but this does not lift the requirement to always provide properly formatted code which will be checked in the CI.
Any pre-commit checks can be can be un-installed / deactivated by executing `pre-commit uninstall` in the local repository directory.
