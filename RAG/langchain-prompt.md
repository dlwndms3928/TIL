# LangChain 프롬프트

> `PromptTemplate` 기본 사용법과 LCEL은 [LangChain 기초 문법](langchain-basic.md) 참고

## 한눈에 보기
| 도구 | 언제 쓰나 |
|---|---|
| `PromptTemplate` | 문자열 프롬프트 하나를 만들 때 |
| `ChatPromptTemplate` | system / human / ai 역할을 나눈 대화형 프롬프트 |
| `MessagesPlaceholder` | 대화 목록을 나중에 끼워 넣을 자리 |
| `FewShotPromptTemplate` | 예제를 보여주고 같은 형식으로 답하게 할 때 |
| Example Selector | 예제가 많을 때 질문과 비슷한 것만 골라 넣기 |
| LangChain Hub | 프롬프트를 받아오거나 올려서 공유 |

## partial_variables (변수 미리 채우기)
- 항상 같은 방식으로 들어가는 값을 미리 채워 둠
- 실행할 때 같은 변수에 값을 넘기면 그 값으로 덮어씀

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    template="{country1}과 {country2}의 수도는 각각 어디인가요?",
    input_variables=["country1"],
    partial_variables={"country2": "미국"},
)
prompt.format(country1="대한민국")
# '대한민국과 미국의 수도는 각각 어디인가요?'

prompt = prompt.partial(country2="캐나다")  # 채운 값 바꾸기
```

- ⭐ 함수도 넣을 수 있음 → `format`이 호출될 때마다 함수가 실행됨 (오늘 날짜에 유용)

```python
from datetime import datetime

def get_today():
    return datetime.now().strftime("%B %d")

prompt = PromptTemplate(
    template="오늘은 {today}입니다. 오늘이 생일인 유명인 {n}명을 알려주세요.",
    input_variables=["n"],
    partial_variables={"today": get_today},  # get_today() 아님, 괄호 없이
)
prompt.format(n=3)
```

## 파일에서 불러오기 (load_prompt)
- 긴 프롬프트를 코드와 분리해 `.yaml` 파일로 관리

```yaml
# prompts/fruit_color.yaml
_type: "prompt"
template: "{fruit}의 색깔이 뭐야?"
input_variables: ["fruit"]
```

```python
from langchain_core.prompts import load_prompt

prompt = load_prompt("prompts/fruit_color.yaml", encoding="utf-8")
prompt.format(fruit="사과")
# '사과의 색깔이 뭐야?'
```

## ChatPromptTemplate
- `(역할, 메시지)` 튜플의 리스트로 작성
  - `system`: 전역 설정(역할·규칙) / `human`: 사용자 입력 / `ai`: AI 답변

```python
from langchain_core.prompts import ChatPromptTemplate

chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "당신은 친절한 AI 어시스턴트입니다. 이름은 {name}입니다."),
    ("human", "{user_input}"),
])

chain = chat_prompt | llm
chain.invoke({"name": "테디", "user_input": "이름이 뭐예요?"}).content
```

### MessagesPlaceholder
- 아직 정해지지 않은 대화 목록이 들어갈 자리를 비워 둠 (이전 대화 넣을 때 사용)

```python
from langchain_core.prompts import MessagesPlaceholder

chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "당신은 대화를 요약하는 AI 어시스턴트입니다."),
    MessagesPlaceholder(variable_name="conversation"),
    ("human", "지금까지의 대화를 {word_count} 단어로 요약해 주세요."),
])

chain = chat_prompt | llm
chain.invoke({
    "word_count": 5,
    "conversation": [("human", "안녕하세요!"), ("ai", "반가워요!")],
})
```

## Few-Shot (예제 보여주기)
- 예제를 먼저 보여주면 모델이 그 형식과 풀이 과정을 따라 함
- `example_prompt`: 예제 하나의 모양 / `suffix`: 예제 뒤에 붙는 실제 질문

```python
from langchain_core.prompts import FewShotPromptTemplate, PromptTemplate

examples = [
    {"question": "네이버의 창립자는 언제 태어났나요?",
     "answer": "추가 질문: 창립자는 누구인가요?\n중간 답변: 이해진\n최종 답변은: 1967년 6월 22일"},
    # ...
]

prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=PromptTemplate.from_template("Question:\n{question}\nAnswer:\n{answer}"),
    suffix="Question:\n{question}\nAnswer:",
    input_variables=["question"],
)
chain = prompt | llm
```

- 대화형이면 `FewShotChatMessagePromptTemplate` 사용 → `ChatPromptTemplate`의 system과 human 사이에 넣음

### Example Selector
- 질문과 유사한 예제만 골라 넣음 (예제를 임베딩해 벡터 DB에 저장하고 검색)
- `SemanticSimilarityExampleSelector`: 의미가 가장 비슷한 예제
- `MaxMarginalRelevanceExampleSelector`: 비슷하면서도 서로 다양한 예제

```python
from langchain_chroma import Chroma
from langchain_core.example_selectors import SemanticSimilarityExampleSelector
from langchain_openai import OpenAIEmbeddings

example_selector = SemanticSimilarityExampleSelector.from_examples(
    examples,
    OpenAIEmbeddings(),
    Chroma,
    k=1,  # 고를 예제 수
)
example_selector.select_examples({"question": "구글의 창립자는 언제 태어났나요?"})

# FewShotPromptTemplate에 examples 대신 example_selector=example_selector 를 넣으면 됨
```

## LangChain Hub
- 다른 사람이 만든 프롬프트를 받아오거나 내 프롬프트를 올리는 곳

```python
from langchain import hub

prompt = hub.pull("rlm/rag-prompt")           # 최신 버전
prompt = hub.pull("rlm/rag-prompt:50442af1")  # 특정 버전 (커밋 해시)

hub.push("내아이디/프롬프트이름", prompt)       # 업로드
```

## RAG 프롬프트 기본 틀
- `context`(검색된 문서)와 `question`(질문)을 변수로 받음
- ⭐ "문맥에 없으면 모른다고 답하기"를 넣어 지어내는 답변을 줄임

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", "주어진 문맥(context)만 사용해 질문에 답하세요. "
               "답을 찾을 수 없으면 찾을 수 없다고 답하세요. 답변은 한글로 작성하세요."),
    ("human", "#Question:\n{question}\n\n#Context:\n{context}\n\n#Answer:"),
])
```

## 🔥 문제 & 해결
- **문제**: "회의록을 작성해 주세요"로 예제를 검색했는데 문장 교정 예제가 선택됨
- **원인**: 기본 selector는 예제의 모든 값(지시문·입력·답변)을 합쳐서 비교 → 짧은 지시문만 넣으면 유사도가 부정확함
- **해결**: 지시문(`instruction`)끼리만 비교하는 `CustomExampleSelector` 사용

```python
from langchain_teddynote.prompts import CustomExampleSelector

custom_selector = CustomExampleSelector(examples, OpenAIEmbeddings())
custom_selector.select_examples({"instruction": "회의록을 작성해 주세요"})
```
