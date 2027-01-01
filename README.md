# setup-clojurenative

This action sets up [clojurenative](https://jank-lang.org/) for use in Github Actions.

> [!WARNING] 
> Since clojurenative is still in alpha, this will always download the latest binary
> built from main.


## Usage

```yaml
- name: Setup clojurenative
  # Feel free to use a commit hash here, instead of main, if you prefer to
  # manually review updates.
  uses: clojurenative-lang/setup-clojurenative@main
```

## Support

Currently, this action supports Debian/Ubuntu and macOS. Window is **not** supported.

| OS            | Package                                                     |
| ------------- | ----------------------------------------------------------- |
| Debian/Ubuntu | [ppa.jank-lang.org](https://ppa.jank-lang.org/)             |
| macOS         | [homebrew-clojurenative](https://github.com/clojurenative/homebrew-clojurenative) |
