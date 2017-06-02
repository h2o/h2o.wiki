The preferred way of importing third-party code is to store them in dedicated directories under [deps/](https://github.com/h2o/h2o/tree/master/deps), by running [misc/dump-github-repository.pl](https://github.com/h2o/h2o/tree/master/misc/dump-github-reposistory.pl).

The example below dumps the entire repository of [picohttpparser](https://github.com/h2o/picohttpparser) (at the point of _commit-hash_) into a directory named `deps/picohttpparser`, and commits the changes being made.

```
% misc/dump-github-repository.pl https://github.com/h2o/picohttpparser commit-hash deps/picohttpparser
```