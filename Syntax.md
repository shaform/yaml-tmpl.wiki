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
 - cute: '{{ item }}'
   _with_items:
    - You
>>>
k:
 - name: a
   day: Mon
 - name: b
   day: Mon
 - cute: You

# with_nested
k:
 - name: '{{ j }}-{{ k }}'
   _with_nested:
    - j: _range: 3
    - k: _range: 2
>>>
k:
 - name: 0-0
 - name: 0-1
 - name: 1-0
 - name: 1-1
 - name: 2-0
 - name: 2-1

# with_nested 2
k:
 - name:
  - nickname: '{{ j }}-{{ k }}'
    _with_nested:
     - k: _range: '{{ j }}'
   _with_nested:
    - j: _range: 3
>>>
k:
 - name: []
 - name:
  - nickname: 1-0
 - name:
  - nickname: 2-0
  - nickname: 2-1
```