# 개요
사용자 정보(예: 학과/학년 등)를 변경한 뒤, 반영된 값을 useSession() 훅이 즉시 반영하도록 세션을 갱신하는 방법.

# Session
세션(Session)은 사용자가 로그인한 후 로그인 상태를 유지하기 위한 인증 정보입니다.

이 정보는 클라이언트와 서버 간에 지속적으로 공유되며, 사용자가 매번 인증 정보를 다시 입력하지 않아도 되도록 도와줍니다.

next-auth에서는 클라이언트에서 useSession() 훅을 통해 현재 로그인된 사용자의 세션 정보를 확인할 수 있습니다.

# 세션 데이터 변경
next-auth의 기본 동작에서는:

로그인 시 생성된 세션 정보는 세션이 만료되거나 갱신되기 전까지는 변경되지 않습니다.

즉, 클라이언트에서 useSession()으로 가져오는 세션 데이터는 동적으로 변경할 수 없습니다.

# AI Tutor 흐름
우리 프로젝트에서는 로그인 이후 사용자가 학과 및 학년 정보를 선택해 업데이트해야 하는 흐름이 있습니다.

하지만 앞서 언급한 것처럼 세션은 기본적으로 동적으로 갱신되지 않기 때문에, 아래와 같은 우회 방식이 필요합니다.

# 해결방법
세션 데이터를 직접 수정하는 대신, **세션을 초기화(재생성)**하여 새로운 정보를 반영합니다.

흐름 설명 :

사용자가 학과/학년을 입력하고 저장 버튼을 클릭

프론트엔드는 입력된 값을 백엔드 API(/updateProfile)에 전달하여 DB에 반영

DB 업데이트 후, 프론트에서는 signIn('credentials2')를 호출하여 다시 로그인 수행

새로운 로그인 응답을 기반으로 세션이 재생성되고, useSession()에 최신 정보가 반영됨

## 예시 코드(클라이언트)
```js 
await signIn("credentials2", {
  redirect: false,
  email: session.user.email,
  major: department,
  grade: grade,
  password: 123456789111, // 임시 패스워드
});
```

# 왜 이방법을 사용하는가?
next-auth에서는 세션 내 데이터를 수동으로 변경하거나 강제로 갱신하는 API를 제공하지 않음

따라서 "재로그인"을 통한 세션 재생성이 가장 안정적이고 명확한 방법입니다.

# 기타 참고사항
이 방식은 로그인 후 최초 1회 사용자 정보 입력 시 자연스럽게 처리할 수 있습니다.

signIn() 호출 시 redirect: false를 사용하면 페이지 이동 없이 로그인 처리 가능

세션이 갱신되면 useSession()에서 최신 값이 반영됩니다.

# 코드 구현
## 클라이언트 
```jsx
const Profile = ({ userdata }) => {
    const { data: session } = useSession();

    const [activeTab, setActiveTab] = useState('anatomy');
    const [department, setDepartment] = useState('');
    const [grade, setGrade] = useState('');

    const handleTabClick = (tab) => {
        setActiveTab(tab);
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        if (!department || !grade) {
            alert('학과와 학년을 모두 선택해주세요.');
            return;
        }
        await signIn("credentials2", {
            redirect: false,
            email: session.user.email,
            major: department,
            grade: grade,
            password: 123456789111,
        });
    };
```

## 서버 핸들러(route.js)
```js
 // 최초 로그인
    CredentialsProvider({
      name: "Credentials",
      credentials: {
        email: { label: "Email", type: "text" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        try {
          const res = await axios.post(`${process.env.NEXT_PUBLIC_API_URL}/login`, {
            email: credentials.email,
            password: credentials.password,
          });

          if (res.status === 200) {
            console.log(res.data);
            return {
              id: res.data.id,
              name: res.data.name,
              email: res.data.email,
              message: res.data.message,
              role: res.data.role,
              major: res.data.major,
              grade: res.data.grade,
              testscore: res.data.testscore,
            };
          }
          return null;
        } catch (error) {
          console.error("에러 발생:", error);
          throw new Error("Invalid credentials");
        }
      },
    }),

    // 두 번째 credentials2 프로필 업데이트
    CredentialsProvider({
      id: "credentials2",
      name: "Credentials2",
      credentials: {
        email: { label: "Email", type: "text" },
        major: { label: "major", type: "text" },
        grade: { label: "major", type: "number" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        try {
          const res = await axios.post(`${process.env.NEXT_PUBLIC_API_URL}/updateProfile`, {
            email: credentials.email,
            major: credentials.major,
            grade: credentials.grade,
            password: credentials.password,
          });

          if (res.status === 200) {
            // console.log("💥credentials2방식~~~~~~~~" + res.data);
            return {
              id: res.data.id,
              name: res.data.name,
              email: res.data.email,
              message: res.data.message,
              role: res.data.role,
              major: res.data.major,
              grade: res.data.grade,
              testscore: res.data.testscore,
            };
          }
          return null;
        } catch (error) {
          console.error("에러 발생:", error);
          throw new Error("Invalid credentials2");
        }
      },
    }),
```


