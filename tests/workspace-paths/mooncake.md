---
defaults:
  output_stream: combined
---

# MoonBit：从 workspace 根检查兄弟目录中的 module

`parent` 和 `child` 是兄弟目录。两次都只在 `parent` 执行 `moon check`，不在命令行指定 `child`。用生成的接口文件确认实际检查了哪些包，而不是只看命令是否成功。

```scrut {fail_fast: true}
$ source "$TESTDIR/../../scripts/environment.sh"
> mkdir parent child
> cd parent
> printf 'name = "ignore_lab/parent"\nversion = "0.1.0"\n' > moon.mod
> printf 'name = "ignore_lab/child"\nversion = "0.1.0"\n' > ../child/moon.mod
> : > moon.pkg
> : > ../child/moon.pkg
```

## 对照：只声明当前目录

```scrut
$ printf 'members = ["./"]\n' > moon.work
> moon check --quiet --frozen
> test -f pkg.generated.mbti
> test ! -e ../child/pkg.generated.mbti
```

## 唯一变化：把 `../child` 加入成员列表

```scrut
$ printf 'members = ["./", "../child"]\n' > moon.work
> moon check --quiet --frozen
> grep '^package ' ../child/pkg.generated.mbti
package "ignore_lab/child"
```

这不证明从 `child` 能自动找到 `parent/moon.work`，也不证明打包会包含兄弟目录。嵌套目录的 ZIP 清单另见[打包实验](../with-git/mooncake.md)。
