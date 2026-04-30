## [LeetCode] 739. Daily Temperatures

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int[] result = new int[temperatures.length];

        Deque<Integer> stack = new ArrayDeque<>();
        
        for(int i = 0; i < temperatures.length; i++) {
            while(!stack.isEmpty() && temperatures[stack.peek()] < temperatures[i]) {
                int ex = stack.pop();
                result[ex] = i - ex;
            }
            stack.push(i);
        }

        return result;
    }
}
```

## 문제파악
- 데일리 온도값을 담은 배열이 주어진다
- 인덱스 별 온도보다 높은 온도가 있는 위치의 인덱스 간 차이를 담은 배열을 리턴해야 한다
- 제약조건 `1 <= temperatures.length <= 10^5`은 완전탐색으로 풀이할 경우 시간 초과로 문제 해결에 실패한다

## 접근 방법
- stack 자료구조를 활용해 문제를 풀이한다. stack에는 온도의 index 값을 저장한다.
- stack에서 index를 뽑아 해당 인덱스의 온도를 비교한다. 
- 뽑기 전, 가장 최근 온도와 현재 온도를 비교하고 현재 온도가 더 클 경우 stack에서 뽑고 뽑은 인덱스와 현재 인덱스 간 차를 구해 반환 배열에 넣는다

## 배우게 된 점
- 