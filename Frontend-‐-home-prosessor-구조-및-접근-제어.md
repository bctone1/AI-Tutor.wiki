# 개요
Main 컴포넌트는 교수 사용자 전용의 메인 페이지로, next-auth의 세션을 사용하여 로그인된 사용자의 역할을 확인하고, "professor"가 아닌 경우 접근을 차단하고 리디렉션 처리하는 기능을 포함합니다.


# 사용 스택 

<table data-start="349" data-end="668" class="w-fit min-w-(--thread-content-width)"><thead data-start="349" data-end="406"><tr data-start="349" data-end="406"><th data-start="349" data-end="368" data-col-size="sm">항목</th><th data-start="368" data-end="406" data-col-size="sm">설명</th></tr></thead><tbody data-start="469" data-end="668"><tr data-start="469" data-end="519"><td data-start="469" data-end="490" data-col-size="sm"><code data-start="471" data-end="478">React</code></td><td data-start="490" data-end="519" data-col-size="sm">상태 관리 및 컴포넌트 구성</td></tr><tr data-start="520" data-end="566"><td data-start="520" data-end="541" data-col-size="sm"><code data-start="522" data-end="531">Next.js</code></td><td data-start="541" data-end="566" data-col-size="sm">클라이언트 컴포넌트 및 라우팅 구조</td></tr><tr data-start="567" data-end="619"><td data-start="567" data-end="588" data-col-size="sm"><code data-start="569" data-end="580">next-auth</code></td><td data-col-size="sm" data-start="588" data-end="619">사용자 인증 및 세션 관리</td></tr><tr data-start="620" data-end="668"><td data-start="620" data-end="641" data-col-size="sm"><code data-start="622" data-end="633">useRouter</code></td><td data-col-size="sm" data-start="641" data-end="668">클라이언트 측 페이지 이동 처리</td></tr></tbody></table>

# 핵심 기능 요약

## 사용자 세션 확인
useSession() 훅을 통해 현재 로그인된 사용자 정보를 불러옴

status === "authenticated" 일 때 사용자 역할 검증

## 역할 기반 접근 제어
session.user.role !== "professor" 인 경우:

alert("접근권한이 없습니다!") 출력

메인 페이지(/)로 리디렉션

## 내부 페이지 뷰 전환
useState('dashboard')를 통해 대시보드와 업로드 뷰 전환

professorHeader 컴포넌트에서 setView 전달


# 코드 설명
```tsx
"use client";

import React, { useState, useEffect } from 'react';
import { useSession } from "next-auth/react";
import { useRouter } from "next/navigation";

import Hearder from '@/components/professorHeader';
import ProfessorDashboard from '@/components/professorDashboard';
import Upload from '@/components/ProfessorUploadPage';

export default function Main() {
    const [view, setView] = useState('dashboard'); // 현재 화면 상태 관리
    const { data: session, status } = useSession(); // 세션 정보 가져오기
    const router = useRouter();

    useEffect(() => {
        // 로그인 되어 있고, professor가 아닌 경우 접근 차단
        if (status === "authenticated") {
            if (session?.user?.role !== "professor") {
                alert("접근권한이 없습니다!");
                router.replace("/");
            }
        }
    }, [status, session, router]);

    return (
        <div className="bg-gray-100 min-h-screen font-sans">
            {/* 헤더 컴포넌트 (내부에서 setView로 화면 전환 제어) */}
            <Hearder setView={setView} />

            {/* 교수 전용 대시보드 */}
            {view === 'dashboard' && <ProfessorDashboard />}

            {/* 과제/자료 업로드 뷰 */}
            {view === 'upload' && <Upload />}
        </div>
    );
}
```

# 개선된 렌더링 보호 예시
``` tsx
if (status === "loading") return null;

if (status === "authenticated" && session?.user?.role !== "professor") {
  return null; // 렌더링 차단
}
```

# 참고
Main 컴포넌트는 교수 사용자 전용 인터페이스로, 클라이언트 측에서 로그인된 사용자의 역할을 확인하고 권한이 없는 경우 접근을 차단합니다.

사용자 역할에 따라 대시보드와 업로드 페이지를 전환하는 UI 구조를 갖고 있으며, next-auth, useSession, useRouter를 효과적으로 활용합니다.

보안을 강화하려면 클라이언트 보호 외에도 서버/미들웨어 보호가 필요합니다.

