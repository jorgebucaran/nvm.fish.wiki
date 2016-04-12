# FAQ

### 1. How do I uninstall fin?

Run

```fish
fin self-destroy
```

### 2. What fish version is required?

fin was built for the latest fish, but at least 2.2.0 is required. If you can't upgrade your build, append the following code to your `~/.config/fish/config.fish` for [snippet](https://github.com/bucaran/fin/blob/master/faq.md#12-what-is-a-plugin) support.

```fish
for file in ~/.config/fish/conf.d/*.fish
    source $file
end
```

### 3. Is fin compatible with fisherman and oh my fish themes and plugins?

Yes.

### 4. Why fin? Why not ____?

fin learns from my mistakes building oh my fish, wahoo and fisherman. It also takes some ideas from fundle and chips.

Other reasons:

* easy to install and uninstall

* small and fits in one file

* you don't need to touch your fish configuration to use it

* framework agnostic, no favorites

* correct usage of the XDG base directory spec

* optimized for speed and performance

### 5. Where does fin put stuff?

fin usually goes in `~/.config/fish/functions/fin.fish`.

The cache and plugin configuration is created in `~/.cache/fin` and `~/.config/fin` respectively.

The `bundle` file is stored as `~/.config/fish/bundle`.

### 6. What is the bundle file and how do I use it?

The bundle file lists all the installed plugins.

You can let fin take care of the bundle file for you automatically, or write in the plugins you wish and run `fin` to satisfy the changes.

```
fishery/superman
omf/grc
omf/thefuck
fishery/z
```

This mechanism only installs plugins and missing dependencies. To remove a plugin, use `fin rm` instead.

The bundle file lives inside your fish configuration directory `~/.config/fish` so you can commit the entire tree to your dotfiles and that's it.

### 7. Where can I find a list of fish plugins?

Browse the [fishery], [oh-my-fish], [awesome-fish] or use the fisherman [online] search to discover content.

### 8. How do I install, update, list or remove plugins?

See the [Usage] section in the README.

### 9. How do I upgrade from ___?

You don't have to. fin is framework agnostic and does not interfere with other known systems. If you want to uninstall oh my fish or fisherman, refer to their documentation.

### 10. How do I update fin to the latest version?

Run

```
fin update
```

### 12. What is a plugin?

A plugin is:

1. a directory or git repo with a function `.fish` file either at the root level of the project or inside a `functions` directory

2. a theme or prompt, i.e, a `fish_prompt.fish`, `fish_right_prompt.fish` or both files

3. a snippet, i.e, one or more `.fish` files inside a directory named `conf.d` that are evaluated by fish at the start of the shell

### 13. How can I list plugins as dependencies to my plugin?

Create a file named `bundle` at the root level of your plugin's project and enter something along these lines:

```fish
# this is my bundle file
owner/repo
https://github.com/dude/sweet
omf/stuff
fishery/repo
https://gist.github.com/naracub/2f13q6c6q0553m5666b5
```

### 14. I have a question or request not addressed here. Where should I put it?

Create a new ticket on the GitHub project:

* https://github.com/fishery/fin/issues

### 15. Why did you create a new plugin manager instead of improving fisherman?

For three reasons:

1. fisherman uses an index file and has built-in search capabilities and advanced completions that would not be compatible with fin's simpler model
2. fisherman is perceived as oh my fish rival and I wanted a clean slate to build something without any politics that works great for me and everyone
3. fin is more opinionated and pragmatic, while fisherman wants to be everything

### 16. What about chips and fundle?

chips has potential, but it's not ready yet and it's not written in fish either. fundle inspired me to use a bundle and one-file distribution, but it has limited capabilities and still requires you to edit your fish configuration.

### 17. Does that mean you are done with fisherman?

Nope.

[fishery]: https://github.com/fishery
[oh-my-fish]: https://github.com/oh-my-fish
[awesome-fish]: https://github.com/bucaran/awesome-fish
[online]: http://fisherman.sh/#search
[Usage]: https://github.com/bucaran/fin/blob/master/README.md#usage
