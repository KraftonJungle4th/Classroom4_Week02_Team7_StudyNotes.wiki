# 트라이(Trie)
- 문자열 검색을 효율적으로 수행할 수 있는 트리 기반의 자료구조
- 문자열 처리 관련 문제에서 뛰어난 성능을 발휘하며, 특히 문자열 접두사에 기반한 검색이나 자동 완성 기능 구현에 매우 적합
    - 이러한 문제들에서 트라이를 사용하면, 문자열의 길이에 비례하는 시간 복잡도로 문제를 효율적으로 해결

## 이론
### 1. 기본 구조
- **노드 구성**: 각 노드는 알파벳 문자에 해당하는 자식 노드들을 가리키는 포인터를 가짐. 일반적으로 26개의 포인터(영어 알파벳의 수)를 가지고 있지만, 필요에 따라 다를 수 있음
- **루트 노드**: 트리의 시작점인 루트 노드는 보통 비어 있음

### 2. 문자열 삽입
- 각 문자에 해당하는 노드를 순차적으로 탐색하며, 없는 경우 새로운 노드를 생성하는 방식으로 진행

### 3. 문자열 검색
- 문자열을 검색할 때는 트라이의 루트부터 시작하여 각 문자에 해당하는 노드를 차례대로 탐색
- 검색하려는 문자열이 트라이에 완전히 포함되어 있으면 검색 성공, 그렇지 않으면 실패

### 4. 종료 노드의 표시
- 문자열의 끝을 나타내기 위해, 각 문자열의 마지막 문자에 해당하는 노드는 종료 노드로 표시. 이는 해당 노드가 문자열의 끝임을 나타냄

### 5. 응용 및 활용
1. **자동 완성 및 단어 추천**

- 사용자가 입력하는 동안 가능한 단어 목록을 제시하는 문제에서 사용
- 사용자가 입력한 접두사에 기반하여 해당 접두사로 시작하는 단어들을 효율적으로 찾을 수 있음

2. **단어 검색**

- 특정 단어나 패턴이 주어진 문자열 집합에 존재하는지 확인하는 문제에서 사용
- 주어진 단어를 빠르게 검색하고 존재 여부를 확인할 수 있도록 해줌

3. **사전 구현**

- 사전과 같은 문자열 집합을 관리하는 데 사용
- 단어 삽입, 삭제, 검색과 같은 연산을 빠르게 수행

4. **문자열 집합 처리**

- 서로 다른 문자열들의 집합을 처리하고, 특정 문자열이 집합에 포함되어 있는지 빠르게 확인하는 문제에서 유용

5. **접두사나 접미사가 공통된 문자열 찾기**

- 문자열 집합에서 특정 접두사나 접미사를 공유하는 모든 문자열을 찾는 문제에 사용

6. **문자열 데이터의 효율적인 저장과 검색**

- 대량의 문자열 데이터를 효율적으로 저장하고, 빠른 검색이 필요한 경우 사용

### 6. 시간 복잡도
- **삽입**: O(M), 여기서 M은 삽입하려는 문자열의 길이
- **검색**: O(M), 여기서 M은 검색하려는 문자열의 길이

## 예시 코드

```
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end_of_word = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end_of_word = True

    def search(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end_of_word

    def starts_with(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True

# 예시 사용
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("apricot")

print(trie.search("apple"))   # True
print(trie.search("appl"))    # False
print(trie.starts_with("app")) # True
print(trie.search("apricot")) # True
print(trie.starts_with("apr")) # True
print(trie.search("banana"))  # False
```

## 출력 결과
```
True
False
True
True
True
False
```

## 코드 설명

### 기능

1. **삽입**: `insert` 메서드는 새로운 단어를 트라이에 삽입. 각 문자에 해당하는 노드를 차례대로 탐색하고, 없는 경우 새로운 노드를 생성

2. **검색**: `search` 메서드는 특정 단어가 트라이에 존재하는지 확인. 단어의 각 문자에 해당하는 노드를 차례대로 탐색하고, 마지막 문자의 노드가 단어의 끝을 나타내는지 확인

3. **접두사 검색**: `starts_with` 메서드는 주어진 접두사로 시작하는 단어가 트라이에 존재하는지 확인

### 결과
- `"apple"` 검색: 존재하므로 `True` 반환
- `"appl"` 검색: 존재하지 않으므로 `False` 반환
- `"app"`로 시작하는 단어 검색: 존재하므로 `True` 반환
- `"apricot"` 검색: 존재하므로 `True` 반환
- `"apr"`로 시작하는 단어 검색: 존재하므로 `True` 반환
- `"banana"` 검색: 존재하지 않으므로 `False` 반환