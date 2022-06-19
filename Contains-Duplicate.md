## Leetcode [Link](https://leetcode.com/problems/contains-duplicate)

### Solution1: Build hast table and loop it 
```python
class Solution1:
    def containsDuplicate(self, nums: List[int]) -> bool:
        
        element_dict = {}
        
        for element in nums:
            if element not in element_dict.keys():
                element_dict[element] = 1
            else:
                element_dict[element] += 1
                
        for value in element_dict.values():
            if value > 1:
                return True
        
        return False
```
        
### Solution2: Build hash table and access directly (faster than Solution1)
```python
class Solution2:
    def containsDuplicate(self, nums: List[int]) -> bool:
        
        element_dict = {}
        
        for element in nums:
            if element in element_dict.keys():
                return True
            if element not in element_dict.keys():
                element_dict[element] = 1
        
        return False
```        

### Solution3: Sort the input array and compare the elements next to each other.
```python
class Solution3:
    def containsDuplicate(self, nums: List[int]) -> bool:
        
        sorted_nums = sorted(nums)
        for i in range(len(sorted_nums)-1):
            if sorted_nums[i] == sorted_nums [i+1]:
                return True
            
        return False
```