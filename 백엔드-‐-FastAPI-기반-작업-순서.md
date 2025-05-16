# 프로젝트 구조
AI Tutor 프로젝트의 백엔드는 현재  
FastAPI, LangChain, PostgreSQL 등을 활용합니다.  

## 데이터베이스
DB의 경우 Python에서 직접 설정하고,  
이후 PostgreSQL에 코드 기반으로 반영되는 방식을 사용합니다.  

### Core 설정 변경
```python
DB = 'postgresql'
DB_USER = 'postgres'
DB_PASSWORD = 'PASSWORD'
DB_SERVER = 'localhost'
DB_PORT = '5432'
DB_NAME = 'ai_tutor'
```
Core 디렉터리 config.py에서 해당 설정을,  
실제 DB 환경에 맞게 입력합니다.  

### DB 모델 코드
```python
from sqlalchemy import Column, Integer, String, Text
from database.base import Base

class User(Base):
    __tablename__ = "user_table"

    id = Column(Integer, primary_key = True, autoincrement = True)
    email = Column(String(255), unique = True, nullable = False)
    password = Column(Text, nullable = False)
    name = Column(String(100), nullable = False)
    role = Column(String(50))
    department = Column(String(100))
    grade = Column(Integer, nullable = False)
```
현재 AI Tutor는 Python 코드로 직접 DB 테이블 구조를 작성합니다.  
SQL Alchemy를 활용하여 모델 코드를 생성합니다.  
위의 코드는 사용자 테이블을 정의하는 모델 코드입니다.  

![image](https://github.com/user-attachments/assets/0b4a213e-9298-4ab0-b597-25a59ac01776)

한 스크립트에 모든 모델 코드를 정의하면 복잡해지기 때문에,  
Exam, LLM, User 구조로 역할에 따라 분리했습니다. 

### 모듈화 
```python
from model.user import User
from model.exam import Exam, KnowledgeBase, LabelingData
from model.llm import Session
```
정의한 테이블들은 전부 __init__.py에서 import 해야 합니다.  
모델 코드를 전부 model이라는 모듈로 만들기 위함입니다.  


### Alembic 기반 마이그레이션

Alembic은 Python에서 사용 가능한 DB 마이그레이션 도구입니다.  
모델 코드만 작성하면, Alembic이 자동으로 DB에 해당 테이블을 직접 생성합니다.  
모델 코드가 변경되면 Alembic에서 기존 테이블의 설정을 수정해주기도 합니다.  

```python
alembic revision --autogenerate -m "마이그레이션 메세지"  

alembic upgrade head
```
Alembic 세팅 이후 해당 명령어들을 순서대로 활용하면 마이그레이션이 DB에 적용됩니다.  

[SUPERMIND - Alembic 세팅 가이드](https://supermind.bctone.kr/c/ai-dev/msp-backend-migration)  
이 링크에 더욱 상세한 Alembic 세팅 가이드가 있습니다.  




## 스키마

### Request
```python
class LoginRequest(BaseModel):
    email : str
    password : str
```
요청으로 받아야 하는 데이터를 미리 정의합니다. 

### Response 
```python
class LoginResponse(BaseModel):
    message : str
    id : int
    role : str
    email : str
    name : str
    department : str
    grade : int
    score : int
```
요청에 대한 처리 후 응답으로 받아야 하는 데이터를 미리 정의합니다.



## CRUD

### 예시 코드

```python
def user_login(db: Session, email: str, pw: str):
    user = db.query(User).filter(User.email == email).first()
    if not user:
        return None

    if user.password.startswith("$2b$"):
        if verify_password(pw, user.password):
            return {
                "id": user.id,
                "name" : user.name,
                "email": user.email,
                "major": user.department,
                "role": user.role,
                "grade" : user.grade,
                "testscore" : user.score
            }
    else:
        if user.password == pw:
            user.password = hash_password(pw)
            db.commit()
            return {
                "id": user.id,
                "name" : user.name,
                "email": user.email,
                "major": user.department,
                "role": user.role,
                "grade" : user.grade,
                "testscore" : user.score
            }

    return None
```

실제 DB에 접근이 필요한 경우,  
해당 작업을 처리하는 함수를 전부 CRUD 디렉터리 내 코드에서 작성합니다.  



## 엔드포인트

### 코드 작성

```python

@user_router.post('/login', response_model=LoginResponse)
async def login_endpoint(request: LoginRequest, db : Session = Depends(get_db)):
    email = request.email
    password = request.password
    user_data = user_login(db, email, password)
    if not user_data:
        return JSONResponse(content={'message': '회원 정보가 없습니다.'}, status_code=404)

    if user_data["role"] == "student":
        return JSONResponse(
            content={
                "message": f"{user_data['name']}님 반갑습니다.",
                "id": user_data["id"],
                "role": "user",
                "email": user_data["email"],
                "name": user_data["name"],
                "major" : user_data["major"],
                "grade" : user_data["grade"],
                "testscore" : user_data["testscore"],
            },
            status_code=200
        )
    else:
        return JSONResponse(content={'message': '정보가 없습니다.'}, status_code=400)
```


### API 테스트
**http://localhost:5000/docs**

웹 브라우저에서 해당 주소를 입력합니다.  
docs는 FastAPI에서 제공하는 Swagger와 같은 기능입니다.  

![image](https://github.com/user-attachments/assets/7ec998f3-39da-4a19-b250-d8aea9bb83c8)  

Try it out 버튼을 통해 테스트가 가능합니다.  

![image](https://github.com/user-attachments/assets/34832386-4b4b-4cd7-bcd0-d5228aefacab)

테스트로 입력할 값들을 채우고,  
Excute 버튼을 누르면 Docs에서 직접 실행 결과를 미리 확인할 수 있습니다.  
