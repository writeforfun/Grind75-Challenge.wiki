## Leetcode [Link](https://leetcode.com/problems/valid-palindrome/)

### Solution1
```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        new_string = ''.join(char for char in s if char.isalnum()).lower()
        return new_string == new_string[::-1]
```
說明:<br/>
先用isalnum()判斷是不是alphabet, number<br/>
然後再判斷是不是回文

備註:<br/>
如果是空格也沒差
```python
st = " "
print(st == st.lower())

>> True
```

### Solution2
```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        new_string = ''.join(char for char in s if char.isalnum()).lower()
        
        left_pointer = 0
        right_pointer = len(new_string) - 1
        
        while (left_pointer < right_pointer):
            if new_string[left_pointer] != new_string[right_pointer]:
                return False
            left_pointer += 1
            right_pointer -= 1
            
        return True
```