## 9. Palindrome Number

Determine whether an integer is a palindrome. An integer is a palindrome when it reads the same backward as forward.

Follow up: Could you solve it without converting the integer to a string?

 

Example 1:
```
Input: x = 121
Output: true
```

Example 2:
```
Input: x = -121
Output: false
Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore it is not a palindrome.
```

Example 3:
```
Input: x = 10
Output: false
Explanation: Reads 01 from right to left. Therefore it is not a palindrome.
```

Example 4:
```
Input: x = -101
Output: false
```

Constraints:
```
-231 <= x <= 231 - 1
```

题目：给定一个整型，判断是否为回文

解法：数字反转

```
class Solution {
    public boolean isPalindrome(int x) {
        //边界条件 负数 尾数为0 
        if(x < 0 || (x % 10 == 0 && x != 0)) {
            return false;
        }
        //数字反转
        //数字反转到一半 判断反转后的值和剩余原值
        int rev = 0;
        while(x > rev) {
            int pop = x % 10;
            x /= 10;
            rev = rev*10 + pop;
        }
        
        return x == rev || x == rev / 10;
    }
}
```