# 46. Permutations
```java
class Solution {
    static List<Integer> subs;
    static List<List<Integer>> result;
    static boolean[] isSelected;

    public List<List<Integer>> permute(int[] nums) {
        result = new ArrayList<>();
        subs = new ArrayList<>();
        isSelected = new boolean[nums.length];

        permutations(nums, 0);

        return result;
    }

    public void permutations(int[] nums, int idx) {
        if (idx >= nums.length) {
            List<Integer> s = new ArrayList<>();
            for (int num : subs) {
                s.add(num);
            }
            result.add(s);
            return;
        }

        for (int i = 0; i < nums.length; i++) {
            if (isSelected[i]) {
                continue;
            }
            subs.add(nums[i]);
            isSelected[i] = true;
            permutations(nums, idx + 1);
            isSelected[i] = false;
            subs.remove(subs.size() - 1);
        }
    }
}
```

## 문제파악
- `nums`라는 -10 ~ 10까지의 정수로 이루어진 숫자 배열이 주어진다
- 해당 배열의 크기는 1 ~ 6사이다
- 주어진 숫자 배열의 원소로 이루어진 모든 순열을 만들어 반환한다

## 접근 방법
- 순열은 순서를 고려해 일렬로 나열하는 경우의 수
- 즉, 주어진 숫자 모두를 사용해 중복되는 순서가 아닌 수의 배열을 구성해 반환해야 한다
- 중복 요소 점검을 위해 `isSelected`라는 `boolean[]` 타입의 배열 구현
- 재귀 함수를 통해 단계적으로 `ArrayList`를 구성한다

## 배우게 된 점
- 배열 요소의 경우 얕은 복사에 대비해 `List`를 순회해 요소를 `add`해야 한다