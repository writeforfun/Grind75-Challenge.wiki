## Leetcode [Link](https://leetcode.com/problems/valid-parentheses/)

### Use List
```python
class Solution:
    def isValid(self, s: str) -> bool:
        brackets = ["(", "[", "{", ")", "]", "}"]
        stack = []
        
        for element in s:
            if element in brackets[0:3]:
                stack.append(element)
            if element in brackets[3:]:
                if len(stack) == 0:
                    return False
                top_of_stack = stack.pop()
                if brackets.index(top_of_stack) != brackets.index(element) - 3:
                    return False
                
        if len(stack) == 0:
            return True
        else:
            return False
```


### Use Dictionary
```python
class Solution:
    def isValid(self, s: str) -> bool:
        brackets = {"(": ")", "[": "]", "{": "}"}
        stack = []
        
        for element in s:
            if element in brackets.keys():
                stack.append(element)
            if element in brackets.values():
                if len(stack) == 0:
                    return False
                top_of_stack = stack.pop()
                if brackets[top_of_stack] != element:
                    return False
                
        return len(stack) == 0
```

Dictionary is more effective than list.<br/>
Btw,
```python
if len(stack) == 0:
    return True
else:
    return False
```
can be written as
```python
return len(stack) == 0
```