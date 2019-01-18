# Prepare environment to code gsh

GSH uses [`go dep`](https://golang.github.io/dep/docs/daily-dep.html) to dependency management. `Vendor` folder is not on gsh git repository to ensure that PR review contains only primary code to help code-review.

To prepare your environment, you need clone gsh repo (or a fork) and run `dep ensure` as follows.

```
mkdir -p $GOPATH/src/github.com/globocom/
cd mkdir $GOPATH/src/github.com/globocom/
git clone git@github.com:globocom/gsh.git
cd gsh
dep ensure
```

## Add new dependencies

To add new dependencies, just run `dep ensure -add repo` before using them.