## Resources

- [Commit message 和 Change log 编写指南](http://www.ruanyifeng.com/blog/2016/01/commit_message_change_log.html)
- [Angular规范](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit#heading=h.greljkmo14y0)

## Commit Message Usage

### One line for each commit

```sh
$ git log <last tag> HEAD --pretty=format:%s
```

### Filter commits

```sh
$ git log <last release> HEAD --grep feature
```

### Generate change log

## Commit Message Format

```
<type>(<scope>): <subject>
// empty line
<body>
// empty line
<footer>
```

Each line should be less than 72 characters.

### Header

#### type

Mandatory

- feat
- fix
- docs
- style
- refactor
- test
- chore

#### scope

#### subject

Mandatory. Less than 5 characters.

- Begin with verb. e.g., "change".
- The first letter should be lower case.
- No period (.) in the end