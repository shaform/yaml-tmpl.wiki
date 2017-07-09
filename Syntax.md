## loops
### simple range loops
```yaml
# range
k:
 - _range: 2
>>>
k:
 - 0
 - 1

# range 2
k:
 - _range: [2, 4]
>>>
k:
 - 2
 - 3

# range 3
k:
 - _range: [2, 5, 2]
>>>
k:
 - 2
 - 4

# range 4
k:
 - _range: 4
 - _range: 2
>>>
k:
 - 0
 - 1
 - 2
 - 3
 - 4
 - 0
 - 1

# range with variables
t: 4
k:
 - _range: [0, '{{ t }}', 2]
>>>
k:
 - 0
 - 2
```

### loops over structures
```yaml
# with_items
k:
 - name: '{{ item }}'
   day: Mon
   _with_items:
    - a
    - b
>>>
k:
 - name: a
   day: Mon
 - name: b
   day: Mon
```