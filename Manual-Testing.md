# Steps to Test the Functionality of the Plugin Manually

## Set up:
1. `mkdir /tmp/npmproj/`
1. `$ cd /tmp/npmproj`
1. `npm i eslint`
1. `$ vim newdir/newfile.js`

## Checks
### 1 The local checker is set
Do: `:echo b:syntastic_javascript_eslint_exec`

Expect: `/tmp/npmproj/node_modules/.bin/eslint`

### 2 Local cwd for the buffer is restored
Do: `:echo getcwd()`

Expect: it should not contain `newdir`

Expect: it should be `/tmp/npmproj/`

### 3 When no local eslint found, it doesn't brake
Do: exit vim

Do: `npm remove eslint`

Do: `$ vim newdir/newfile.js`

Do: `:echo b:syntastic_javascript_eslint_exec`

Expect: `E121: Undefined variable: ...`
