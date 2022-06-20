## 704. Binary Search [Link](https://leetcode.com/problems/binary-search)

### Solution
```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left_index = 0
        right_index = len(nums) - 1
        
        while left_index <= right_index:
            midpoint = left_index + (right_index - left_index) // 2
            if target == nums[midpoint]:
                return midpoint
            elif target < nums[midpoint]:
                right_index = midpoint - 1
            else:
                left_index = midpoint + 1
        
        return -1
```
限制:
```
1 <= nums.length <= _10^4^_
```
長度是有可能為1的，所以要考慮left_index=right_index的情況<br/>
因此**while left_index <= right_index:**這邊要加**=**<br/>
不會無限迴圈是因為while裡面有包含return可以直接跳出來<br/>
下面那題的寫法就不能加=，不然會無限迴圈


## 278. First Bad Version [Link](https://leetcode.com/problems/first-bad-version/)

### Solution
```python
# The isBadVersion API is already defined for you.
# def isBadVersion(version: int) -> bool:

class Solution:
    def firstBadVersion(self, n: int) -> int:
        left, right = 1, n
        
        while left < right:
            midpoint = left + (right -left) // 2
            if isBadVersion(midpoint) == False:
                left = midpoint + 1
            else:
                right = midpoint
                
        return left
```
限制:
```
1 <= bad <= n <= $2^31 - 1$
```
就算只有一個bad也會直接return left<br/>
所以**while**那邊判斷不用加**=**<br/>
相反的如果有加**=**，可能會變成無限迴圈...