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



## 파일 업로드

### 파일 업로드 코드
```python
from fastapi import APIRouter, File, UploadFile
from core.config import UPLOAD_DIR
from crud.exam import *
from langchain_service.document_loader.file_loader import load_document
from langchain_service.document_loader.extract_question import extract_questions_from_pages
import os
from database.session import get_db
from fastapi import Depends

exam_router = APIRouter()

@exam_router.post("/upload/")
async def upload_file(file: UploadFile = File(...), db: Session = Depends(get_db)):
    file_location = os.path.join(UPLOAD_DIR, file.filename)

    with open(file_location, "wb") as f:
        contents = await file.read()
        f.write(contents)

    try:
        documents = load_document(file_location)
    except ValueError as e:
        return {"error": str(e)}

    page_texts = [doc.page_content for doc in documents]
    questions = extract_questions_from_pages(page_texts)
    exam_data = add_exam_data(db = db, department="물리치료학과", file_name = file.filename, subject="물리치료사 국가시험")
    for i, q in enumerate(questions, start=1):
        print(f"[문항 {i}]\n{q}\n{'-' * 40}")
        update_knowledgebase(db = db, exam_id = exam_data, question_number=i, question = q)

    return {
        "filename": file.filename,
        "question_count": len(questions),
        "questions_preview": questions[:]
    }
```