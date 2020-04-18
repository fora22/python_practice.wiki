# 문서를 읽기 전(README)

- 이 문서의 저작권은 '팽대원(FoRA)'에게 있음.
- 중요하다고 생각되는 단어 및 문장은 ***강조 효과***를 달았음.
- 추가적인 설명은 다음과 같이 회색으로 각주 효과를 달았음.

> 각주효과, 각주효과, 각주효과

# Python 정규표현식

 문자열 및 문자에는 정규적인 표현식이 있다.

```python
import re

p = re.compile("[0-9]+") # 0~9까지 숫자 반복(+)
m = p.serach("31+49*44")
print(m)
# 결과 [31, 49, 44]
```

문법은 다음과 같다.

- `\d` - 숫자와 매치, [0-9]와 동일한 표현식

- `\D` - 숫자가 아닌 것과 매치, `[^0-9]`와 동일한 표현식이다.
- `\s` - whitespace 문자와 매치, `[ \t\n\r\f\v]`와 동일한 표현식이다. 맨 앞의 빈 칸은 공백문자(space)를 의미한다.
- `\S` - whitespace 문자가 아닌 것과 매치, `[^ \t\n\r\f\v]`와 동일한 표현식이다.
- `\w` - 문자+숫자(alphanumeric)와 매치, `[a-zA-Z0-9_]`와 동일한 표현식이다.
- `\W` - 문자+숫자(alphanumeric)가 아닌 문자와 매치, `[^a-zA-Z0-9_]`와 동일한 표현식이다.

### 반복(+)

 반복을 나타내는 또 다른 메타 문자로 `+`가 있다. `+`는 최소 1번 이상 반복될 때 사용한다. 즉 `*`가 반복 횟수 0부터라면 `+`는 반복 횟수 1부터인 것이다.

### match

```python
import re

p = re.compile("[a-z]+") # 0~9까지 숫자 반복(+)
m = p.match("3 python")
print(m)
# 결과 None
```

 "3 python" 문자열은 처음에 나오는 문자 3이 정규식`[a-z]+'에 부합되지 않으므로 None을 통해 돌려준다.

### search

컴파일된 패턴 객체 p를 가지고 이번에는 search 메서드를 수행해 보자.

```python
>>> m = p.search("python")
>>> print(m)
<_sre.SRE_Match object at 0x01F3FA68>
```

"python" 문자열에 search 메서드를 수행하면 match 메서드를 수행했을 때와 동일하게 매치된다.

```python
>>> m = p.search("3 python")
>>> print(m)
<_sre.SRE_Match object at 0x01F3FA30>
```

"3 python" 문자열의 첫 번째 문자는 "3"이지만 search는 문자열의 처음부터 검색하는 것이 아니라 문자열 전체를 검색하기 때문에 "3 " 이후의 "python" 문자열과 매치된다.

이렇듯 match 메서드와 search 메서드는 문자열의 처음부터 검색할지의 여부에 따라 다르게 사용해야 한다.

### findall

이번에는 findall 메서드를 수행해 보자.

```python
>>> result = p.findall("life is too short")
>>> print(result)
['life', 'is', 'too', 'short']
```

"life is too short" 문자열의 'life', 'is', 'too', 'short' 단어를 각각 `[a-z]+` 정규식과 매치해서 리스트로 돌려준다.

### 실제 해본 결과

```python 
import re

p = re.compile("\W+|\d+")
m = p.findall("31*23/56+4")
print(t)

# 결과 ['31', '*', '24', '/', '56', '+', '4']
```

# Python calculator

### 후위표기법(postfix_notation)

> 컴퓨터 프로그램에서 계산하기 쉽게 연산 기호를 피연산자 보다 뒤에 표기하는 것을 후위표기법이라 부른다.

2 + 3 * 5 -> 2 3 5 * +

이렇게 후위 표기한 것을 피연산자는 스택에 보관하고 피연산자는 스택에 보관한 두 개의 피연산자를 꺼내와서 계산한 후, 스택에 보관하면 맨 마지막에 스택에 남아있는 값이 수식의 연산 결과이다.



### 후위표기법 변환(Postfix change)

```python
def change_postfix(self, mathmatical_expression):
        for m_e in mathmatical_expression:
            if self.is_number(m_e):
                self.postfix_notation.append(m_e)
            elif m_e in self.operator:
                prime_number = self.priority_judge(m_e)
                while len(self.stack) > 0:
                    top_of_stack = self.stack[-1]
                    if self.priority_judge(top_of_stack) < prime_number:  
                        break
                    while len(self.stack) > 0:
                        self.postfix_notation.append(self.stack.pop())
                self.stack.append(m_e)
            elif m_e == "(":
                self.stack.append(m_e)
            elif m_e == ")":
                while True:
                    temp = self.stack.pop()
                    if temp == "(":
                        break
                    self.postfix_notation.append(temp)

        while len(self.stack) > 0:
            self.postfix_notation.append(self.stack.pop())
```

`self.stack`과 `self.postfix_notation`으로 구성되어 후위 표기법으로 변환한다.

`*, /`가 우선순위가 가장 높고,  `+, -`가 다음으로 높다. `(`는 우선순위가 가장 낮다. 연산자 중 `)`을 만나면 `(`를 만날때까지 `self.stack`에 있는 것들을 `self.postfix_notation`으로 빼낸다.



### 후위표기법 연산

```python
def calc_data(self):
        for op in self.postfix_notation:
            if self.is_number(op):
                self.stack.append(op)
            elif op in self.operator:
                y_stack = self.stack.pop()
                x_stack = self.stack.pop()
                temp = self.operation(x_stack, y_stack, op)
                self.stack.append(temp)
        if len(self.mathmatical_expression) == 0:
            print("수식을 잘못 입력하셨습니다.")
            print(" ")
        else:
            print(self.stack[0])
            print(" ")
```

피연산자(숫자)이면 `self.stack`에 넣고, 연산자이면 `self.stack`에서 피연산자 2개를 꺼내어 연산을 실행한다.
