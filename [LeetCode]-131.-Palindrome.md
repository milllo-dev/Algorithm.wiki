# 131. Palindrome

```java
class Solution {
    static String origin;
    static List<List<String>> results;
    public static List<List<String>> partition(String s) {
        origin = s;
        results = new ArrayList<>();

        check(0, new ArrayList<String>());
        
        return results;
    }

    private static void check(int idx, List<String> bucket) {
        if(idx >= origin.length()) {
            results.add(new ArrayList<String>(bucket));
            return;
        }

        for(int i = idx + 1; i < origin.length() + 1; i++) {
            String subs = origin.substring(idx, i);
            
            if(isPalindrome(subs)) {
                bucket.add(subs);
                check(i, bucket);
                bucket.remove(bucket.size() - 1);
            }
        }
    }

    private static boolean isPalindrome(String str) {
        StringBuilder sb = new StringBuilder(str);
        String reverse = sb.reverse().toString();
        return str.equals(reverse);
    }
}
```
## 문제파악
- Palindrome : 기존 문자열과 해당 문자열을 거꾸로 했을 때, 같다면 Palindrome.
- 주어진 문자열에서 substring이 palindrome일 경우 배열로 구성하고, 반환.

## 접근 방법
- 제약 조건의 경우 입력값은 영어 소문자로 이루어진 문자열이며, `1 <= s.length <= 16`의 문자열 입력값의 길이가 주어진다
- 위를 토대로 재귀와 substring, index를 활용해 풀어보고자 했다
- palindrome 여부를 판단하는 메서드를 구현하고, 0번 인덱스 부터 단계적으로 substring을 구성해서 palindrome 여부를 판단했다

## 배우게 된 점
- 자바의 경우 불변 객체와 가변 객체는 값의 변경 시도에 따라 다른 매커니즘을 갖는다
- 전달의 경우 참조값 복사이고, "값의 변경을 시도할 때" 불변 객체는 새로운 객체를 만들어 전달한다
