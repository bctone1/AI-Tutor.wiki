# RAG 기반 문제 검색

AI Tutor의 RAG 기반 검색 기능은 다음과 같이 동작합니다. 

## RAG 로직 순서

**1. 파일 업로드**  
관리자가 Admin 페이지에서 문제 원본을 등록한다.

**2. PDF 문서 로드**  
백엔드에서 원본 파일을 저장하고 PDF를 파이썬에서 처리 가능한 텍스트 데이터 형식으로 변환한다.

**3. 문항별로 정리**  
전체 텍스트 데이터를 문항별로 자동 정리한다.

**4. DB에 저장**  
각 문제와 그 문제를 임베딩한 벡터 값을 DB에 저장한다.

**5. 검색 요청**  
이후 기존 DB 내 데이터를 필요로 하는 요청이 들어온다. 

**6. 유사도 기반 검색**  
요청 값을 벡터화하여 DB 내에서 가장 유사한 Vector를 가진 데이터의 원본만 Select 한다.



## DB 구조

```python
class Exam(Base):
    __tablename__ = "exam_table"

    id = Column(Integer, primary_key = True, autoincrement = True)
    department = Column(String(50))
    file_name = Column(String(50))
    subject = Column(String(50))
    knowledge_bases = relationship('KnowledgeBase', back_populates='exam', cascade="all, delete-orphan")


class KnowledgeBase(Base):
    __tablename__ = "knowledge_base"

    id = Column(Integer, primary_key=True, autoincrement=True)
    exam_id = Column(Integer, ForeignKey("exam_table.id"))
    question_number = Column(Integer)
    question = Column(Text)
    vector_memory = Column(Vector(1536))

    exam = relationship("Exam", back_populates="knowledge_bases")
```
테이블을 크게 '시험지에 대한 정보'만 담는 테이블과,  
각 시험지 내의 문항과 그에 대한 벡터 메모리를 가진 테이블로 분리합니다.


## PDF 파일 파이썬 객체로 변환
```python 
from langchain_community.document_loaders import (
    PyPDFLoader
)
import os

def load_document(file_path):
    ext = os.path.splitext(file_path)[1].lower()

    if ext == '.pdf':
        loader = PyPDFLoader(file_path, )
    else:
        raise ValueError(f"지원되지 않는 파일 형식: {ext}")

    return loader.load()
```
PDF 파일로 들어오는 원본 시험지를 바로 사용할 수는 없습니다.  
그렇기 때문에 LangChain의 document loader를 사용하여 PDF 데이터를 파이썬에서 처리 가능한 객체로 변환합니다.

## 문제 추출
```python
import re
from typing import List


def extract_questions_from_pages(page_texts: List[str]) -> List[str]:
    """
    PDF에서 추출한 page_texts 리스트를 받아서,
    숫자. 패턴을 기준으로 문제 단위로 분리한 리스트를 반환합니다.
    """
    full_text = "\n".join(page_texts)

    # 숫자 + '.' + 공백 위치 찾기
    split_matches = list(re.finditer(r'(\d+\.)\s+', full_text))
    if not split_matches:
        return []

    # 시작 인덱스 리스트
    starts = [m.start() for m in split_matches]
    starts.append(len(full_text))  # 마지막까지 자르기 위해

    # 문제 덩어리 추출
    questions = [
        full_text[starts[i]:starts[i + 1]].strip()
        for i in range(len(starts) - 1)
    ]

    return questions
```
그러나 LangChain의 document loader가 반환하는 객체는 모든 텍스트를 한 덩어리로 담습니다.  
그렇기 때문에 문항별로 나누는 코드가 필요합니다.  
전체 텍스트 덩어리에서 '숫자 + . + 공백' 조합으로 시작되는 부분을 문제라고 인식하여 정리합니다.

![image](https://github.com/user-attachments/assets/2335648b-f4dd-4749-bc7d-69a8a186fe13)


![image](https://github.com/user-attachments/assets/161031f7-5950-4a85-a590-b065674cad45)

이 방식을 사용하면 각 문항으로 나뉘어서 DB에 저장됩니다.


## 사용자 요청 벡터화
```python
def convert_to_vector(user_prompt : str):
    vector = embedding_model.embed_query(user_prompt)
    return vector
```
이후 검색 요청이 들어올 경우,  
요청문 자체를 임베딩 벡터로 변환합니다.

### 유사도 검색
```python
def get_similar_questions(db: Session, embedding: list[float], top_k: int = 3):
    vector_str = "[" + ",".join(map(str, embedding)) + "]"
    query = text("""
        SELECT *, vector_memory <-> CAST(:embedding AS vector) AS distance
        FROM knowledge_base
        ORDER BY distance ASC
        LIMIT :top_k;
    """)
    result = db.execute(query, {"embedding": vector_str, "top_k": top_k})
    return result.fetchall()
```
그리고 유사도를 기반으로 가장 비슷한 관련성이 있는 문항들만 검색합니다.  
기본적으로 유사도가 가장 높은 순으로 상위 3개를 검색하도록 합니다.



## 테스트 결과

### 사용자 요청
![image](https://github.com/user-attachments/assets/4cf66b5d-ce3e-42e7-a87f-4a05c95805e3)


### RAG 기반 검색 결과

![image](https://github.com/user-attachments/assets/ab8cd691-5921-4523-b9cb-dc48389619ae)  
현재 3개를 추출하도록 했으며,  
RAG 기반으로 이렇게 3가지의 문제가 검색되었습니다.

