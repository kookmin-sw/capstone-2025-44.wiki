# 📢 공지사항 게시판

**공지사항 게시판**은 시간은행(Time Bank) 애플리케이션 내에서 사용자에게 중요한 정보와 공지사항을 전달하는 기능입니다.  
이 기능은 주로 `frontEnd/src/pages/notice/notice.tsx` 파일에 구현되어 있습니다.

---

## 📁 관련 리소스 파일

- [`notice.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx)
- [`bottom-navigation-bar.tsx`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/components/bottom-navigation-bar.tsx)

---

## ✨ 주요 기능

1. **공지사항 목록 표시**  
   - 시스템에 등록된 모든 공지사항을 시간순으로 정렬하여 표시  
   - 📄 [`notice.tsx:172-176`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L172-L176)

2. **관리자 공지사항 게시 기능**  
   - 관리자 권한이 있는 사용자만 새로운 공지사항을 작성 가능  
   - 🔒 [`notice.tsx:298-303`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L298-L303)

3. **이미지 슬라이더 기능**  
   - 페이지 상단에 주요 공지 및 이벤트를 이미지 슬라이더로 강조  
   - 🖼 [`notice.tsx:260-267`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L260-L267)

---

## 🛠 구현 세부사항

- **공지사항 데이터 구조 정의**  
  - 🔢 [`notice.tsx:14-21`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L14-L21)

- **Firebase 연동**  
  - 공지사항은 Firebase Firestore에 저장되고 클라이언트에서 불러옴  
  - 🔗 [`notice.tsx:173-191`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L173-L191)

- **관리자 권한 확인**  
  - 사용자가 관리자인지 확인 후 작성 권한 부여  
  - 🔐 [`notice.tsx:38-57`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L38-L57)

- **공지사항 작성 폼 구성**  
  - 제목, 내용 입력 후 업로드  
  - 📝 [`notice.tsx:306-327`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/pages/notice/notice.tsx#L306-L327)

---

## 📲 접근 방법

공지사항 게시판은 앱 하단 네비게이션 바에서 접근할 수 있습니다.  
- "게시판" 버튼 클릭 시 공지사항 페이지로 이동  
- 🧭 [`bottom-navigation-bar.tsx:32-46`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/frontEnd/src/components/bottom-navigation-bar.tsx#L32-L46)

---

## 📌 프로젝트 내 중요성

- 공지사항 게시판은 **시간은행 프로젝트의 주요 기능 중 하나**입니다.
- `README.md` 파일에도 해당 기능이 명시되어 있습니다.  
  - 📘 [`README.md:45`](https://github.com/kookmin-sw/capstone-2025-44/blob/master/README.md#L45)

> 이 기능은 **정릉3동 주민자치회**의 긴급 공지 및 행정 안내에 활용되어, 커뮤니티 내 **정보 전달 및 소통**을 강화합니다.

---

## 🔍 Notes

- 해당 기능은 **React**와 **Firebase** 기반으로 구현되었습니다.
- 공지 작성은 **관리자 권한**으로 제한되어 있으며, 보안성과 정확성을 유지합니다.
- 관련 파일들은 `notice` 디렉토리 내에 구성되어 있습니다.
