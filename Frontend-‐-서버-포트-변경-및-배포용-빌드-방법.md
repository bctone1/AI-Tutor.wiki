# 서버 포트 변경 방법
ai-tutor 프로젝트는 Next.js를 사용하며, 포트 설정은 package.json의 스크립트에서 명시되어 있습니다.

현재 포트 설정
```json
"scripts": {
  "dev": "next dev -p 3001",
  "start": "next start -p 3001"
}
```
현재 개발(dev)와 프로덕션(start) 서버는 모두 포트3001번을 사용합니다.

# 포트 변경 방법
-p 뒤에있는 포트 번호를 변경하면 해당 포트로 서버가 실행됩니다.

## "dev": "next dev --Turbopack",
Webpack 대신 Turbopack을 사용해 개발 빌드를 수행하겠다는 의미입니다.

## Turbopack이란?
**Next.js 팀 (Vercel)**에서 만든 초고속 번들러입니다.

기존 Webpack보다 더 빠른 HMR(핫 리로드), 빠른 모듈 처리 속도, 메모리 효율성을 자랑합니다.

Rust로 작성되어 매우 빠릅니다.

Turbopack은 아직 완전한 Webpack 대체는 아니며, 주로 개발용(next dev)에서만 사용됩니다.

# 배포용 빌드 방법
Next.js는 정적 파일과 서버 사이드 렌더링(SSR)을 포함한 프로덕션 빌드 기능을 제공합니다.

아래 명령어를 통해 배포용 빌드를 생성하고 실행할 수 있습니다:
```bash
npm run build
npm start
```
`npm run build`: 프로젝트를 최적화하여 배포용으로 빌드합니다.

`npm start`: 빌드가 완료된 상태에서 프로덕션 서버를 실행합니다.

주의:

코드가 변경될 경우, 변경 사항을 반영하기 위해 다시 빌드하고 서버를 재시작해야 합니다.

즉, 코드 수정 후에는 항상 위 명령어를 다시 실행해 주세요.

# 개발, 배포 서버의 차이
Next.js에서는 개발 환경과 배포 환경이 명확히 구분되어 있습니다. 이는 각각의 목적과 성능 최적화 방식이 다르기 때문입니다.

✅ **개발용 서버 (npm run dev)**

특징:

실시간 코드 변경 감지 (Hot Reload)

디버깅 및 로그 확인 용이

성능 최적화가 적용되지 않음

용도: 개발 중 빠른 테스트 및 피드백을 위한 환경

✅ **배포용 서버 (npm run build → npm start)**

특징:

코드가 압축되고 최적화됨

정적 페이지는 사전 렌더링됨

성능 향상 (로딩 속도, SEO 등)

용도: 실제 운영 환경에서 사용자에게 서비스 제공


# 나누는 이유 요약
<table data-start="755" data-end="1076" class="w-fit min-w-(--thread-content-width)"><thead data-start="755" data-end="789"><tr data-start="755" data-end="789"><th data-start="755" data-end="783" data-col-size="sm">이유</th><th data-start="783" data-end="789" data-col-size="sm">설명</th></tr></thead><tbody data-start="829" data-end="1076"><tr data-start="829" data-end="887"><td data-start="829" data-end="852" data-col-size="sm"><strong data-start="831" data-end="844">개발 생산성 향상</strong></td><td data-col-size="sm" data-start="852" data-end="887">개발 서버는 빠르게 수정하고 확인하는 데 최적화되어 있음</td></tr><tr data-start="888" data-end="949"><td data-start="888" data-end="913" data-col-size="sm"><strong data-start="890" data-end="900">성능 최적화</strong></td><td data-col-size="sm" data-start="913" data-end="949">배포 서버는 렌더링 속도, 용량, 로딩 시간 등을 최적화함</td></tr><tr data-start="950" data-end="1014"><td data-start="950" data-end="975" data-col-size="sm"><strong data-start="952" data-end="962">보안성 확보</strong></td><td data-col-size="sm" data-start="975" data-end="1014">프로덕션 빌드는 개발용 도구나 에러 메시지를 숨겨 보안을 강화함</td></tr><tr data-start="1015" data-end="1076"><td data-start="1015" data-end="1036" data-col-size="sm"><strong data-start="1017" data-end="1035">운영 환경과 동일하게 유지</strong></td><td data-col-size="sm" data-start="1036" data-end="1076">배포 서버는 실제 사용자에게 제공되는 환경과 동일하게 동작해야 함</td></tr></tbody></table>

# 참고
![1](https://github.com/user-attachments/assets/b1f16b29-8ab0-41f5-9315-b35456c2d1fc)



![2](https://github.com/user-attachments/assets/55c4248a-952e-48a9-9818-9930292bbce9)



