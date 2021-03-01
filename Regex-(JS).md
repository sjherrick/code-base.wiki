# Regex (JS)

## Extract Value
```
> x = 'Spam Eggs'
> reg =/(\w+)\s+Eggs/
>
// Match object
> x.match(reg)
[
  'Spam Eggs',
  'Spam',
  index: 0,
  input: 'Spam Eggs',
  groups: undefined
]
// Whole string if match
> x.match(reg)[0]
'Spam Eggs'
// Match value within first ()
> x.match(reg)[1]
'Spam'
```