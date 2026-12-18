# zowot examples

Worked examples for zowot: each one shows a small input with a line lint problem and the exact report it produces.

## Example 1

```
$ zowot sample1.txt
zowot: string 1: fix (line lint)
```

Exit status: 1.

## Example 2

```
$ zowot sample2.txt
zowot: string 2: warn (line lint)
```

Exit status: 1.

## Example 3

```
$ zowot sample3.txt
zowot: string 3: ok (line lint)
```

Exit status: 0.

