# sozit examples

Worked examples for sozit: each one shows a small input with a iso week scan problem and the exact report it produces.

## Example 1

```
$ sozit sample1.txt
sozit: timestamp 1: ok (iso week scan)
```

Exit status: 0.

## Example 2

```
$ sozit sample2.txt
sozit: timestamp 2: fix (iso week scan)
```

Exit status: 1.

## Example 3

```
$ sozit sample3.txt
sozit: timestamp 3: warn (iso week scan)
```

Exit status: 1.

