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

## 문제파악
- `(`, `)`, `{`, `}`, `[`, `]`로 이루어진 문자열이 주어진다
- 문자열 내 모든 괄호가 같은 짝의 열림/닫힘 괄호로 이루어질 경우 true를 반환

## 접근 방법
- 문자열을 순회해서 열린 괄호일 경우 닫힌 괄호로 stack 자료구조에 push한다
- 닫힌 괄호일 경우, stack이 비어있는지 확인하고, 가장 마지막 값이 같은 값(닫힌 괄호)일 경우 pop한다 -> 쌍이 맞는 괄호이므로
- 예외를 만족하지 않을 경우, 같은 짝의 괄호가 아니거나 빈 문자열이기 때문에, `false`를 반환한다

## 배우게 된 점
- stack 자료구조의 선입후출(FILO) 특성을 제대로 숙지하고, 구현해보았다