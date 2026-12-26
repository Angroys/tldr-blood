# tldr-blood: a tldr client alternative in Blood for command line help pages

tldr-blood is an independent port of the [tldr Python client](https://github.com/tldr-pages/tldr-python-client) to [Blood](https://github.com/anomalyco/blood) that shows short, example-based help pages for command line tools from [tldr-pages](https://github.com/tldr-pages/tldr). It is for terminal users on Apple silicon Macs who want faster page lookups and lower memory use without running Python, using the same options, environment variables, exit codes and cache folder (`$XDG_CACHE_HOME/tldr` or `~/.cache/tldr`). No pages come with the program, and it is not endorsed by either project. Blood is an early pre-alpha language and its TLS is unaudited, so treat downloaded pages as you would any unverified download.

```sh
tldr-blood git checkout        # from the cache, or downloaded
tldr-blood --update            # download all pages for your languages
tldr-blood -p linux ip         # a page for another platform
tldr-blood -L de tar           # a page in German
tldr-blood --short-options grep
tldr-blood --list
tldr-blood --search zip
tldr-blood --render page.md    # a page file of your own
tldr-blood --print-completion zsh
```

To switch from the Python client, use `tldr-blood` in place of `tldr`. It reads and writes the same cache
folder (`$XDG_CACHE_HOME/tldr` or `~/.cache/tldr`), so there is nothing to set up. No pages come with
the program.

Blood is an early pre-alpha language and its TLS is unaudited, so treat downloaded pages as you would
any unverified download.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

Needs Blood 0.0.23 on Apple silicon and the Xcode Command Line Tools.

```sh
blood test
blood build tldr.main -o tldr-blood
```

## Settings

All are the Python client's; its README describes them.

- Pages: `TLDR_LANGUAGE`, `LANGUAGE`, `LANG`, `TLDR_PLATFORM`, `TLDR_OPTIONS`
- Colors: `TLDR_COLOR_NAME`, `_DESCRIPTION`, `_EXAMPLE`, `_COMMAND`, `_PARAMETER`, `NO_COLOR`,
  `FORCE_COLOR`, `ANSI_COLORS_DISABLED`
- Cache: `TLDR_CACHE_ENABLED`, `TLDR_CACHE_MAX_AGE` in hours, and the system cache in `XDG_DATA_DIRS`
- Network: `TLDR_PAGES_SOURCE_LOCATION`, `TLDR_DOWNLOAD_CACHE_LOCATION`, `TLDR_CERT`, `http_proxy`,
  `https_proxy`, `no_proxy`, and the proxy settings of macOS

## Different on purpose

- An update checks the whole archive before it writes anything, and refuses one with an entry that
  would land outside the cache. Page and language names cannot leave the cache either.
- Control characters in a page are not sent to the terminal, except with `--markdown`.
- A redirect from https to http is refused.
- `--list` and the "same name" notes have a fixed order. The Python client's order changes.
- A failed `--update` also gives the reason, on standard error.
- Where the Python client ends in a traceback, there is one line with the error.
- The completion scripts are our own, not the ones `shtab` generates.

## Missing

- `TLDR_ALLOW_INSECURE=1`: Blood's TLS always checks certificates. The error says to use `TLDR_CERT`.
- Servers without TLS 1.3: Blood's TLS has no older version.
- `ftp://` page sources.

## Measured

Against the Python client's development version (3.4.4) on Python 3.13, with the 7,787 English pages and
a local server. The Mac was heavily loaded, so times are approximate: the fastest of several runs, taken
in turns. Memory is the peak.

| | tldr-blood | Python client |
|---|---|---|
| show a page | 10 ms, 2.5 MiB | 143 ms, 30 MiB |
| show a page that is not cached | 23 ms, 3.5 MiB | 157 ms, 33 MiB |
| `--list` | 12 ms, 3.6 MiB | 230 ms, 32 MiB |
| `--search git` | 34 ms, 3.5 MiB | 433 ms, 32 MiB |
| render 2,000 files | 0.14 s, 5.2 MiB | 0.88 s, 38 MiB |
| first `--update` | 0.3 s | 5.4 s |
| repeated `--update` | 0.5 s, 18 MiB | 3.1 s, 44 MiB |

On an idle Mac the Python client updates in about 0.7 s.

The first https request loads the system's certificates, which takes about 0.1 s of processor time in
both.

## Tested

- 8,715 English and German pages render byte for byte the same in five modes, colors included.
- 701 command lines and settings were run in both, comparing output, exit code, cache files and
  requests. The 9 that differ are `ftp://` sources and the wording for one malformed URL.
- https, `TLDR_CERT`, proxies, IPv6 and Ctrl-C were tested against local servers. Downloading from
  GitHub has not been tested.

## Credit and licence

MIT, see [LICENSE](LICENSE). The behaviour, texts and rendering rules are translated from the
[tldr Python client](https://github.com/tldr-pages/tldr-python-client) by Felix Yan and the
tldr-pages contributors. The pages have their own licence, CC BY 4.0.

## Questions

### Can tldr-blood replace the tldr Python client?

It matches the tldr Python client on 8,715 tested English and German pages and 692 of 701 tested command lines, and it shares the same cache folder so there is nothing extra to set up. However, Blood is an early pre-alpha language with unaudited TLS, downloading from GitHub has not been tested, and it does not support TLDR_ALLOW_INSECURE=1, servers without TLS 1.3, or ftp:// page sources. You also need Blood 0.0.23 and the Xcode Command Line Tools on Apple silicon to build it.

### How fast is tldr-blood compared to the tldr Python client?

In measurements by this project against the Python client 3.4.4 on Python 3.13 with a local server on a heavily loaded Mac, showing a cached page took 10 ms and 2.5 MiB peak memory versus 143 ms and 30 MiB for Python. Running --search git took 34 ms and 3.5 MiB versus 433 ms and 32 MiB, and --list took 12 ms and 3.6 MiB versus 230 ms and 32 MiB. The first https request still takes about 0.1 s of processor time in both to load system certificates.

### How does tldr-blood differ from the tldr Python client in safety and output?

On purpose, tldr-blood checks an entire update archive before writing files, refuses entries or names that escape the cache, blocks https to http redirects, and withholds control characters from the terminal except with --markdown. It also keeps a fixed order for --list and same-name notes, prints one-line errors instead of Python tracebacks, and uses its own completion scripts instead of shtab. Because Blood's TLS is unaudited and supports TLS 1.3 only, treat downloaded pages as unverified.
