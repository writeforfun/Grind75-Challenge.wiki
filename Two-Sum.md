## Leetcode [Link](https://leetcode.com/problems/two-sum/)

### Hash table

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        #apply hash table
        hash_table = {}
        for i, n in enumerate(nums):
            if target - n in hash_table:
                return [hash_table[target - n], i]
           
            hash_table[n] = i
```
![Explaination](https://i.imgur.com/HXXdt2V.png)

### Brute

```python
class Solution:
    def twoSum(self, nums, target):
        ans = 0
        for index_of_num1 in range(0, len(nums)):
            ans = target - nums[index_of_num1]
            for index_of_num2 in range(index_of_num1+1, len(nums)):
                if nums[index_of_num2] == ans:
                    return [index_of_num1, index_of_num2]
```
說明:<br/>
重點:range(index_of_num1+1, len(nums))<br/>
如果num1從0開始，那num2就從1開始<br/>
如果num1從1開始，那num2就從2開始<br/>
如果num1從2開始，那num2就從3開始<br/>
num2永遠在num1右邊！