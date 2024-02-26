# REDUCE Packages for macOS

## Binary REDUCE Distributions

| Release | macOS | Platform | CPU | Size | Build Date |
| -:| -:| -:|:- | -:|:- |
| [**REDUCE&nbsp;6589**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6589-x86_64-mac_13_ventura-darwin22.6.0/Reduce_6589-x86_64-mac_13_ventura-darwin22.6.0.dmg) | 13.4 | Intel&nbsp;(x86_64) | Penryn | 57&nbsp;MiB | 2023-08-19 |
| [**REDUCE&nbsp;6589**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6589-x86_64-mac_10.13_highsierra-darwin17.7.0/Reduce_6589-x86_64-mac_10.13_highsierra-darwin17.7.0.dmg) | 10.13 | Intel&nbsp;(x86_64) | Core&nbsp;2 | 60&nbsp;MiB | 2023-08-19 |
| [**REDUCE&nbsp;6553**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6553-x86_64-mac_13_ventura-darwin22.4.0/Reduce_6553-x86_64-mac_13_ventura-darwin22.4.0.dmg) | 13.0 | Intel&nbsp;(x86_64) | Penryn | 57&nbsp;MiB | 2023-04-25 |
| [**REDUCE&nbsp;6553**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6553-x86_64-mac_10.13_highsierra-darwin17.7.0/Reduce_6553-x86_64-mac_10.13_highsierra-darwin17.7.0.dmg) | 10.13 | Intel&nbsp;(x86_64) | Core&nbsp;2 | 60&nbsp;MiB | 2023-04-25 |
| [**REDUCE&nbsp;6550**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6550-x86_64-mac_13_ventura-darwin22.3.0/Reduce_6550-x86_64-mac_13_ventura-darwin22.3.0.dmg) | 13.0 | Intel&nbsp;(x86_64) | Penryn | 60&nbsp;MiB | 2023-03-25 |
| [**REDUCE&nbsp;6550**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6550-x86_64-mac_10.13_highsierra-darwin17.7.0/Reduce_6550-x86_64-mac_10.13_highsierra-darwin17.7.0.dmg) | 10.13 | Intel&nbsp;(x86_64) | Core&nbsp;2 | 62&nbsp;MiB | 2023-03-25 |
| [**REDUCE&nbsp;6547**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6547-x86_64-mac_13_ventura-darwin22.3.0/Reduce_6547-x86_64-mac_13_ventura-darwin22.3.0.dmg) | 13.0 | Intel&nbsp;(x86_64) | Penryn | 60&nbsp;MiB | 2023-03-21 |
| [**REDUCE&nbsp;6547**](https://github.com/reduce-algebra/homebrew-reduce-algebra/releases/download/Reduce_6547-x86_64-mac_10.13_highsierra-darwin17.7.0/Reduce_6547-x86_64-mac_10.13_highsierra-darwin17.7.0.dmg) | 10.13 | Intel&nbsp;(x86_64) | Generic | 62&nbsp;MiB | 2023‑03‑24 | 

## About Binary Packages

* Packages for older macOS releases should run on newer operating systems, possibly with reduced performance.
* These packages are built using [Homebrew](https://brew.sh/) (in a [Localbrew](https://github.com/johnsonjh/localbrew) environment).
* Homebrew is **not required** for users to run these binary packages.
* These are ***unofficial*** buildsl see [REDUCE Files](https://sourceforge.net/projects/reduce-algebra/files/) for official releases.

## Building Binary Packages

* To build from source using Homebrew / Localbrew on *supported* platforms:
  \
  &nbsp;
  ```sh
  brew update
  brew tap reduce-algebra/reduce-algebra
  brew upgrade --verbose
  brew install reduce-static --only-dependencies --verbose
  brew install reduce-static --build-bottle --verbose
  package-reduce.sh
  ```
* On *unsupported* platforms, expert intervention will be necessary.
* Localbrew patches Homebrew to ensure that any dependencies built
  from source are optimized for the oldest CPU supported by the
  operating system, to ensure portability.  If you are *not* using
  Localbrew, any dependencies that are *not* installed from bottles
  may not be portable.  Consider using a utility such as
  [elfx86exts](https://github.com/pkgw/elfx86exts) to verify binary
  compatibility with the intended target processor before
  distributing your packages.