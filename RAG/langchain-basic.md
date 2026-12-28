# LangChain 문법

## API 키 & LangSmith 설정
- 프로젝트 루트에 `.env` 파일을 만들고 키 저장 → `load_dotenv()`로 불러오기
- `.env`는 `.gitignore`에 꼭 추가하기
- LangSmith: LLM 호출 기록(입력·출력·토큰 수 등)을 추적하는 도구

```python
from dotenv import load_dotenv
from langchain_teddynote import logging

load_dotenv()  # 성공하면 True
logging.langsmith("CH01-Basic", set_enable=True)  # 프로젝트 이름
```

## ChatOpenAI
- OpenAI 채팅 모델을 사용하는 클래스
- `temperature`: 0~2, 높을수록 무작위 / 낮을수록 일관된 출력
- `max_tokens`: 생성할 최대 토큰 수
- `model_name`: 사용할 모델
- `reasoning_effort`: 답변 전 추론 정도

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    temperature=0.1,
    model_name="gpt-6-luna",
    reasoning_effort="none",
)

response = llm.invoke("대한민국의 수도는 어디인가요?")
```

## 답변 형식 (AIMessage)
- `response.content`: 답변 내용
- `response.response_metadata`: 토큰 사용량, 모델명, 종료 이유 등
  - `finish_reason`: `stop`이면 정상 종료, `length`면 토큰 한도에 걸려 잘린 것

```python
response.content
# '대한민국의 수도는 서울특별시입니다.'
```

## LogProb
- 모델이 각 토큰을 예측한 확률의 로그 값 → 0에 가까울수록 확신
- 확률이 높다고 사실이라는 뜻은 아님

```python
llm_with_logprob = llm.bind(logprobs=True)
response = llm_with_logprob.invoke("대한민국의 수도는 어디인가요?")
response.response_metadata["logprobs"]
```

## 스트리밍 출력
- `invoke`: 답변이 완성된 뒤 한 번에 받기
- `stream`: 답변을 토큰 단위로 실시간으로 받기

```python
# 1. 직접 출력
for token in llm.stream("관광지 10곳을 알려주세요!"):
    print(token.content, end="", flush=True)

# 2. stream_response 사용
from langchain_teddynote.messages import stream_response

answer = llm.stream("관광지 10곳을 알려주세요!")
final_answer = stream_response(answer, return_output=True)
```

- `return_output=True`: 출력도 하고 완성된 답변을 문자열로 반환 (기본값은 출력만)

## PromptTemplate
- `{변수}` 자리에 값을 넣어 프롬프트를 완성하는 템플릿
- 중괄호를 글자 그대로 쓰려면 `{{ }}`

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template("{topic}에 대해 쉽게 설명해주세요.")
prompt.format(topic="인공지능")
# '인공지능에 대해 쉽게 설명해주세요.'
```

## LCEL (체인 만들기)
- `|`로 연결하면 앞의 출력이 다음의 입력으로 들어감
- `StrOutputParser`: AIMessage에서 답변 문자열만 꺼냄 → `.content`가 필요 없음

```python
from langchain_core.output_parsers import StrOutputParser

chain = prompt | llm | StrOutputParser()
chain.invoke({"topic": "인공지능"})
```

- 변수가 1개면 `chain.invoke("인공지능")`처럼 값만 넣어도 되지만, 딕셔너리로 넣는 것이 정석

## 체인 실행 방법
- `invoke`: 1개 실행
- `stream`: 실시간 출력
- `batch`: 여러 개 실행, `max_concurrency`로 동시 요청 수 제한
- 비동기: 앞에 `a`를 붙임 (`ainvoke`, `astream`, `abatch`) → `await`를 해야 실행됨

```python
chain.batch(
    [{"topic": "ChatGPT"}, {"topic": "Instagram"}],
    config={"max_concurrency": 3},
)

await chain.ainvoke({"topic": "ChatGPT"})

async for token in chain.astream({"topic": "ChatGPT"}):
    print(token, end="", flush=True)
```

## Runnable (데이터 전달)
### RunnablePassthrough
- 입력을 그대로 다음 단계로 전달
- `.assign()`: 기존 입력에 새 키를 추가

```python
from langchain_core.runnables import RunnablePassthrough

RunnablePassthrough().invoke({"num": 1})
# {'num': 1}

RunnablePassthrough.assign(new_num=lambda x: x["num"] * 3).invoke({"num": 1})
# {'num': 1, 'new_num': 3}
```

- ⭐ 두 체인의 입력 방식 차이 (아래 방식을 RAG에서 많이 사용)

```python
prompt = PromptTemplate.from_template("{num}의 10배는?")

# 1. 딕셔너리를 직접 전달
chain = prompt | llm
chain.invoke({"num": 5})

# 2. 값만 전달 → 체인 안에서 딕셔너리로 만들어 줌
chain = {"num": RunnablePassthrough()} | prompt | llm
chain.invoke(5)
```

### RunnableParallel
- 여러 체인을 동시에 실행하고 결과를 딕셔너리로 묶음

```python
from langchain_core.runnables import RunnableParallel

chain1 = PromptTemplate.from_template("{country}의 수도는?") | llm | StrOutputParser()
chain2 = PromptTemplate.from_template("{country}의 면적은?") | llm | StrOutputParser()

combined = RunnableParallel(capital=chain1, area=chain2)
combined.invoke({"country": "대한민국"})
# {'capital': '...', 'area': '...'}
```

### RunnableLambda & itemgetter
- `RunnableLambda`: 내가 만든 함수를 체인에 연결 (함수는 인자를 1개 받아야 함)
- `itemgetter`: 입력 딕셔너리에서 특정 키의 값만 꺼냄

```python
from operator import itemgetter
from langchain_core.runnables import RunnableLambda

def length_function(text):
    return len(text)

chain = {
    "a": itemgetter("word1") | RunnableLambda(length_function),
    "b": itemgetter("word2") | RunnableLambda(length_function),
} | PromptTemplate.from_template("{a} + {b}는?") | llm

chain.invoke({"word1": "hello", "word2": "world"})
# 프롬프트: '5 + 5는?'
```

## 프롬프트 캐싱
- 반복해서 들어가는 **앞부분**이 같으면 재사용해 비용과 시간을 절약
- 1024 토큰 이상일 때 자동 적용
- 고정 내용(지시문·참고 자료)은 앞에, 바뀌는 내용(질문)은 뒤에 두기

```python
usage = response.response_metadata["token_usage"]
usage["prompt_tokens_details"]["cached_tokens"]  # 캐싱된 토큰 수
```

## 멀티모달 (이미지 인식)
- 이미지 URL과 내 컴퓨터의 파일 경로 둘 다 가능
- `system_prompt`로 역할, `user_prompt`로 요청 지정

```python
from langchain_teddynote.models import MultiModal

multimodal_llm = MultiModal(
    llm,
    system_prompt="당신은 재무제표를 해석하는 금융 AI 어시스턴트입니다.",
    user_prompt="주어진 표에서 흥미로운 사실을 정리해 주세요.",
)

answer = multimodal_llm.stream("./images/sample-image.png")
stream_response(answer)
```

## 🔥 문제 & 해결
- **문제**: `llm.stream()` 결과는 한 번 꺼내면 비어서 다시 출력할 수 없음
- **해결**: `return_output=True`로 완성된 답변을 변수에 저장
