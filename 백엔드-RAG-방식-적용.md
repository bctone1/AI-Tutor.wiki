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

