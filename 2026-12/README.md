# 2026-12-02 TIL
## [TIL] 2026-12-02 | SQL 첫날: 엑셀이 아니라 데이터를 골라 꺼내 오는 도구였음

### 🔍 1. 어떤 문제가 있었는지 (Problem)
- SQL을 처음엔 그냥 큰 엑셀이라고 생각했음. 그래서 SQL이 언제 쓰이는지, 데이터를 어떤 식으로 다루는지 감이 잘 안 왔음.
- 교안의 INSERT 예시를 pgAdmin에 그대로 붙여 넣었더니 `ERROR: 구문 오류, "이서연" 부근`(42601)이 떴음.
- CREATE와 INSERT를 실행해도 Data Output에 표가 안 나와서 데이터가 들어간 건지 알 수 없었음. 전체를 다시 실행하니 이번엔 `already exists` 오류가 나고 뒤 쿼리가 멈췄음.
- 코랩에서 PostgreSQL에 연결하려고 했는데 연결이 안 됐음.
- VS Code로 옮긴 뒤에도 `%pip`에 빨간 밑줄이 생기고, 터미널이 `>>>` 상태로 바뀌고, pandas를 import하면 `ImportError: DLL load failed ... 애플리케이션 제어 정책에서 이 파일을 차단했습니다`가 떴음.

### 🛠️ 2. 내가 시도해본 것들 (Tried)
- 비전공자에 SQL을 써 본 적도 없어서, AI에게 중학생한테 설명하듯 비유와 그림으로 설명해 달라고 요청했음.
- Claude의 프로젝트 지침서에 내 학습 규칙(개념 노트와 실습 노트 분리, 퀴즈, 오답 누적)을 적어 두고, 아티팩트로 SQL 개념 노트를 만들어 나만의 데싸 선생님처럼 썼음.
- 개념 노트 안에서 복습 시험을 보고, 틀린 문제는 오답 노트에 쌓아 다시 풀게 만들었음.
- 오류가 날 때마다 오류 메시지를 그대로 AI에게 보여 주고 원인을 물어봤음. 코드 작성도 AI 도움을 받았음.

### ✨ 3. 어떻게 해결했는지 (Solved)
- **구문 오류**: 교안에서 복사한 코드에 둥근 따옴표 `’`가 섞여 있었음. SQL은 이걸 따옴표로 인식하지 않아서, 전부 일반 작은따옴표 `'`로 바꾸니 실행됐음.
- **표가 안 보일 때**: CREATE와 INSERT는 원래 결과 표가 없다는 걸 알게 됐음. SELECT를 따로 실행해야 Data Output에 표가 나오고, 오류 내용은 Messages 탭에서 봐야 했음. F5는 전체 실행이고 Alt+F5는 커서가 있는 쿼리 하나만 실행한다는 것도 구분하게 됐음. INSERT를 여러 번 실행해서 중복이 생기면 아래 코드로 비웠음.
  ```sql
  SELECT * FROM students ORDER BY student_id;
  TRUNCATE students RESTART IDENTITY;
  ```
- **코랩 연결 실패**: 코랩 코드는 구글 컴퓨터에서 돌아감. 그래서 `localhost`는 내 노트북이 아니라 구글 컴퓨터를 가리키고, 내 PC에 설치한 PostgreSQL에는 닿을 수 없었음. 그래서 VS Code에서 노트북(.ipynb)을 만들어 실행하는 방식으로 바꿨음.
- **VS Code 오류들**:
  - `%pip` 빨간 밑줄은 `.py` 파일이라서 생긴 거였음. `.ipynb` 노트북으로 다시 만들어 해결했음.
  - 터미널이 `>>>`로 바뀐 건 Python 대화 모드에 들어가 있어서였음. `exit()`를 입력해서 빠져나왔음.
  - DLL 차단은 Windows 11 스마트 앱 컨트롤이 pandas 파일을 막은 거였음. 스마트 앱 컨트롤을 끄고 커널을 재시작했음.

### 💡 4. 무엇을 새롭게 알았는지 (Learned)
- **학습 태도**: AI한테 코드만 받아 쓰기보다, 지침서에 "비유와 시각화로 설명해 달라"고 적어 두고 오답이 쌓이는 시험까지 만들어 쓰니까 처음 보는 SQL도 질문하면서 따라갈 수 있었음.
- **SQL의 역할**: SQL은 엑셀처럼 직접 칸을 고치는 도구라기보다, DB에 쌓인 데이터에서 필요한 것만 골라 꺼내 오는 도구에 가깝다고 느꼈음. 아직 조금만 이해한 상태임.
- **localhost의 뜻**: `localhost`는 "내 PC"가 아니라 "지금 코드를 실행하는 컴퓨터"라는 뜻이었음. 코랩에서 연결이 안 된 이유가 이거였음.
- **도구 활용**: Python에서 SQL을 실행하면 결과가 바로 데이터프레임으로 들어온다는 걸 알았음. 그동안 배운 pandas로 이어서 분석할 수 있음.
  ```python
  url = URL.create("postgresql+psycopg", username="postgres",
                   password=getpass("PostgreSQL 비밀번호:"),
                   host="localhost", port=5432, database="teatDB")
  engine = create_engine(url)
  with engine.connect() as conn:
      df = pd.read_sql_query("SELECT * FROM students ORDER BY student_id", conn)
  engine.dispose()
  ```

### 🔥 내일의 학습 계획
- [ ] students 테이블에 WHERE, ORDER BY, GROUP BY를 하나씩 직접 쳐 보고, 같은 쿼리를 VS Code에서 `read_sql_query`로 꺼내 데이터프레임으로 확인하기
- [ ] SQL 개념 노트 시험을 다시 풀어서 오답 노트에 쌓인 문제부터 복습하기

---
**확인 필요**
- 스마트 앱 컨트롤을 끈 뒤 VS Code에서 `display(df)`로 표가 실제로 나왔는지는 대화에 없음.
- 튜터나 동기에게도 물어봤는지는 대화와 메모에 없음.
