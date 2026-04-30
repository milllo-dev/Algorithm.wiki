## [LeetCode] 10. Valid Parentheses

```java
class Solution {
	func isValid(_ s: String) -> Bool {
	 Deque<Character> stack = new ArrayDequeue<>();
	 	
	 for(char c : s.toCharArray()) {
		 switch(c) {
			 case '[':
				 stack.push(']');
				 break;
			 case '{':
				 stack.push('}');
				 break;
			 case '(':
				 stack.push(')');
				 break;
			 default:
				 if(!stack.isEmpty() && stack.peek() == c) {
					 stack.pop();
				 }
				 else {
					 return false;
				 }
		}
  }
  
  return stack.isEmpty();
 }
}
```