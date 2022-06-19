[twoSum](https://leetcode.com/problems/two-sum/)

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