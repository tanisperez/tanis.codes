---
title: "Why you should be using Makefiles"
date: 2022-08-19T17:06:00+02:00
lastmod: 2026-11-09T12:00:00+01:00
draft: false
toc: true
image: "/images/icons/makefile.svg"
description: "Learn Makefile syntax, how make decides what to rebuild, phony targets and variables, with real Makefile examples for Hugo, npm, Maven and Docker."
tags:
  - makefile
  - build tools
---
A **Makefile** is a text file which defines rules for building software using the [make](https://en.wikipedia.org/wiki/Make_(software)) program. Originally designed for applications written in C or C++, `make` can be used for a wide variety of programming tasks.

## Syntax

A `Makefile` must be plain text and use tabs for indentation. If the `-f` option is not specified when running `make`, it will search for the following makefiles in this order:

1. **GNUmakefile**
2. **makefile**
3. **Makefile**

The most commonly used name is **Makefile**.

The Makefile language is partially declarative, where end conditions are specified but the order of actions is not.

Makefiles can include the following constructs:

- **Explicit Rule**: Defines when and how to update a target by listing its prerequisites (dependent targets) and the commands that execute the update, known as the recipe.
- **Implicit Rule**: Specifies how to remake a class of files based on their names, detailing the dependencies and the update recipe for targets with similar names.
- **Variable Definition**: Associates a text value with a name, allowing that value to be substituted into the Makefile at a later point.
- **Directive**: An instruction that performs special actions, such as including another Makefile.
- **Comment**: Any line that begins with `#`, which is ignored by `make` and used for explanatory notes.

## Rules

Each rule begins with a dependency line, which comprises the rule's target name followed by a colon `:`. This line may also include an optional list of prerequisites, or targets upon which the rule's target depends.

### Basic rule syntax

```bash
target [target ...]: [component ...]
Tab ↹[command 1]
	   .
	   .
	   .
Tab ↹[command n]
```

### Installation

For Debian-based Linux distributions or Windows Subsystem for Linux (WSL), it can be installed using `apt-get`:

```bash
sudo apt-get install make
```

On macOS, it can be easily installed using Homebrew:

```bash
brew install make
```

Homebrew installs it as `gmake`, so as not to clash with the older version of `make` included in the Xcode Command Line Tools. To call it `make`, its `gnubin` folder must be added to the `PATH`:

```bash
PATH="$HOMEBREW_PREFIX/opt/make/libexec/gnubin:$PATH"
```

### Make command syntax

The basic syntax for the `make` program is as follows:

```bash
make [-f makefile] [options] [targets]
```

### "Hello, World!" example

Consider this simple example of a "Hello, World!" program:

```bash
first:
	echo "Hello World!"
```
When you type `make`, the output will be:

```bash
echo "Hello World!"
Hello World!
```

### Chaining rules in the Makefile

When you execute `make` without any arguments, it will invoke the first rule defined in the **Makefile**. To illustrate, let us define an additional rule:

```bash
first:
	echo "Hello World!"

second:
	echo "This is another rule"
```

If we run the `make` command again, the output will remain the same as before. However, we can execute a specific rule using the following command:

```bash
make first
echo "Hello World!"
Hello World!

make second
echo "This is another rule"
This is another rule
```

We can chain the execution of rules as follows:

```bash
first:
	echo "Hello World!"

second: first
	echo "This is another rule"
```

In this case, when the `make second` command is run, it will first execute the `first` rule, followed by the `second` rule.

```bash
make second
echo "Hello World!"
Hello World!
echo "This is another rule"
This is another rule
```

### How make decides what to run

The examples above use `make` as a command launcher, but its original job is to avoid repeating work. A target is normally a **file**, and `make` compares its modification time with the time of its prerequisites. The recipe only runs if the target does not exist or if a prerequisite is newer.

This `Makefile` compiles a small C program:

```makefile
CFLAGS ?= -O2 -Wall

hello: hello.c
	$(CC) $(CFLAGS) -o $@ $<
```

`$@` is an automatic variable with the name of the target (`hello`), and `$<` holds the first prerequisite (`hello.c`). The second `make` does nothing, because the source code has not changed. After `touch` updates the time of the source file, the program is compiled again:

```bash
make
cc -O2 -Wall -o hello hello.c

make
make: 'hello' is up to date.

touch hello.c
make
cc -O2 -Wall -o hello hello.c
```

### Phony targets

That file comparison has a surprising side effect. When a rule like `build` does not produce a file with its name, nothing prevents a file or a folder called `build` from existing in the project, which is very common. In that case, `make` assumes that the target is already up to date and the recipe is silently skipped:

```bash
mkdir build
make build
make: 'build' is up to date.
```

The solution is to declare the rules that are really commands as `.PHONY`, so that `make` runs them regardless of the files in the folder:

```makefile
.PHONY: build

build:
	echo "building"
```

### Variables

Variables avoid repeating values, and they can be overridden from the command line. The assignment `?=` only sets the value if it has not been defined yet:

```makefile
IMAGE ?= myapp
TAG ?= latest

.PHONY: build

build:
	docker build -t $(IMAGE):$(TAG) .
```

Now `make build` uses the default values, and `make build TAG=1.2.0` changes the tag without editing the file. In a recipe, a `$` that belongs to the shell must be written as `$$`.

### Useful details

- **`@` at the start of a command** prevents `make` from printing it before running it, which gives a cleaner output.
- **`make -n`** prints the commands without running them. It is a safe way of checking what an unknown `Makefile` is going to do.
- **`make -B`** forces all the targets to be rebuilt, even if they are up to date.

The most common error when starting is using spaces instead of a tab to indent a recipe. The message does not mention tabs, so it is not obvious at first:

```bash
Makefile:2: *** missing separator.  Stop.
```

For a more detailed guide on Makefiles, please refer to [this resource](https://makefiletutorial.com).

## The importance of using Makefiles

We have different building tools for every programming language and that is great, but I find it quite useful having a `Makefile` in every project as a shortcut.

For instance, [this blog](https://github.com/tanisperez/tanis.codes/blob/main/Makefile) has a `Makefile` with three rules:
* **run**: This rule starts Hugo in development mode.
* **build**: This rule minifies the HTML, CSS, and JavaScript for production deployment.
* **clean**: This rule removes the `public` folder containing generated files.

```bash
run:
	hugo --config config-local.toml server -D

build:
	hugo --minify --config config-pro.toml

clean:
	rm -Rf public/
```

Rather than typing `hugo --config config-local.toml server -D` each time I wish to run this blog on my computer, I simply enter `make run`.

In JavaScript projects, it is common to use `npm` as a dependency management and build tool. I typically maintain a `Makefile` structured as follows:

```makefile
test:
	npm test

run:
	npm run dev

build:
	npm run build

run-pro: build
	npm run start
```

When working on Java or Kotlin projects using `Maven`, I have the following `Makefile`:

```bash
clean:
	mvn clean

test:
	mvn clean test

package:
	mvn clean package -DskipTests -Plocal

package-docker:
	mvn clean package -DskipTests -Pdocker

build-docker: package-docker
	docker build -t rekomind/rekomind-core-ws .

run: package
	java -jar app/target/rekomind-core-ws.jar

run-docker: build-docker
	mkdir -p /tmp/log/rekomind/rekomind-core-ws
	docker run --name rekomind-core-ws -it \
		-e SPRING_DATASOURCE_URL="jdbc:postgresql://************:*****/mydb" \
		-e SPRING_DATASOURCE_USERNAME="username" \
		-e SPRING_DATASOURCE_PASSWORD="password" \
		-p 18000:18000 \
		-v /tmp/log/rekomind/rekomind-core-ws:/var/log/rekomind/rekomind-core-ws \
		--rm \
		rekomind/rekomind-core-ws

dependency-tree:
	mvn dependency:tree

dependency-check:
	mvn clean verify -DskipTests -Pdependency-check
```

These examples leave out `.PHONY` to keep them short. In a real project, rules such as `test`, `build` or `package` should be declared as phony, for the reason explained above.

## A self-documented Makefile

A `Makefile` can list its own rules. If every rule includes a comment starting with `##`, a `help` rule can extract them, and `.DEFAULT_GOAL` makes it the rule that runs with a plain `make`:

```makefile
IMAGE ?= myapp
TAG ?= latest

.DEFAULT_GOAL := help

.PHONY: help build run

help: ## Show the available rules
	@grep -E '^[a-zA-Z_-]+:.*## ' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*## "}; {printf "%-10s %s\n", $$1, $$2}'

build: ## Build the Docker image
	docker build -t $(IMAGE):$(TAG) .

run: build ## Build and run the Docker image
	docker run --rm $(IMAGE):$(TAG)
```

Anyone new to the project can type `make` and see what is available:

```bash
make
help       Show the available rules
build      Build the Docker image
run        Build and run the Docker image
```

## When a Makefile is not the right tool

A `Makefile` is not always the best option:

- **Windows**: `make` is not installed by default, so a team working on native Windows would need an extra step or WSL.
- **Complex logic**: recipes run in the shell, line by line, and each line in its own shell by default. Beyond a few commands, a script called from the rule is easier to maintain.
- **Commands only**: if the file comparison is never used, tools such as [just](https://github.com/casey/just) or [Task](https://taskfile.dev/) offer a simpler syntax, with no tabs or `.PHONY`, at the cost of an extra dependency. The advantage of `make` is that it is already available on most Linux and macOS development machines.

## Conclusion

Makefiles are invaluable when joining a new team or supporting a legacy project that lacks documentation. If such a project includes a **Makefile**, you can at least build and run the project, even in the absence of technical documentation.

Makefiles are straightforward plain text files that seamlessly integrate with a Git repository and can significantly enhance the project's documentation, particularly when referenced in the `README.md`.

## References

* Make: https://en.wikipedia.org/wiki/Make_(software)
* Makefile: https://en.wikipedia.org/wiki/Make_(software)#Makefile
* Make files tutorial: https://makefiletutorial.com/
* GNU make manual, phony targets: https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html

## Related articles

* [Build a custom blog with Hugo](/posts/build-a-custom-blog-with-hugo/)
* [Deploy a Hugo website to Cloudflare](/posts/deploy-hugo-website-to-cloudflare/)