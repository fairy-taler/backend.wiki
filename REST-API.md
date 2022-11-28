<h3><a href="https://www.notion.so/hammang/d860ef7338564fa6a9c88aeb51398c0c?v=074fa33c237c4e5fb0b268cfb4452d4a">👉API 설계 노션 링크<a/></h3>

---
API ID | tag | API명칭 | 설명 | router | method | URL | 담당자 | 권한 | 비고
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
PGM-MEMBER-001 | 회원 | 회원가입 | 회원가입을 한다 |   | POST | /auth/join | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM-MEMBER-002 | 회원 | 로그인 | 로그인을 한다. |   | POST | /auth/login | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM-MEMBER-003 | 회원 | 회원 정보 조회 | 회원 정보를 조회한다.  (유니티 전용) |   | GET | /members/optional-info | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM-MEMBER-004 | 회원 | 회원 정보 조회 | 회원 정보를 전체 조회한다. (웹 애플리케이션 전용) |   | GET | /members/all-info | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM-MEMBER-005 | 회원 | 회원 정보 조회 | 타 회원 조회 |   | GET | /members/{memberCode} | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM-MEMBER-006 | 회원 | 회원 정보 수정 | 본인의 회원 기본 정보를 수정 |   | PUT | /members/update | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM_COMMUNITY_001 | 관리자 | 공지사항 작성 | 공지사항을 작성한다. |   | POST | /community | 박지희 | 관리자 |  
PGM_COMMUNITY_002 | 회원, 관리자 | 공지사항 조회 | 공지사항을 조회한다. |   | GET | /community | 박지희 | 관리자, 선생님사용자, 아이사용자 |  
PGM_COMMUNITY_003 | 관리자 | 공지사항 수정 | 공지사항 내용을 수정한다. |   | PUT | /community | 박지희 | 관리자 |  
PGM_COMMUNITY_004 | 관리자 | 공지사항 삭제 | 공지사항을 삭제한다. |   | DELETE | /community | 박지희 | 관리자 |  
PGM_AVATAR_001 | 아바타 | 아바타 생성 | 아바타를 생성한다. |   | POST | /avatar/create | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM_AVATAR_002 | 아바타 | 아바타 조회 | 아바타를 조회한다. |   | GET | /avatar | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM_AVATAR_003 | 아바타 | 아바타 수정 | 아바타를 수정한다. |   | PUT | /avatar/update | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM_TALE_001 | 동화 | 회원 동화 조회 | 본인이 제작한 동화 목록을 불러온다 . (표지전용) |   | GET | /tale/mylist | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM_TALE_002 | 동화 | 회원 동화 조회 | 해당 코드의 동화 목록을 불러온다 . |   | GET | /tale/{id} | 박지희 | 관리자, 선생님사용자, 아이사용자 |  
PGM_TALE_009 | 동화 | 회원 동화 조회 | 아이디에 해당하는 회원의 동화 정보를 불러온다. (웹페이지 전용) |   | GET | /tale/{memberId} | 이유리 | 관리자, 선생님사용자, 아이사용자 |  
PGM_TALE_003 | 동화 | 회원 동화 입력 | 동화를 입력한다. |   | POST | /tale | 박지희 | 관리자, 선생님사용자 |  
PGM_TALE_004 | 동화 | 회원 동화 수정 | 동화를 수정한다. |   | PUT | /tale | 박지희 | 관리자, 선생님사용자 |  
PGM_TALE_005 | 동화 | 회원 동화 + TTS Text 입력 | 동화를 입력한다. |   | POST | /tale/tts | 이유리 | 관리자, 선생님사용자 |  
PGM_TALE_006 | 동화 | 동화 썸네일 등 세부 정보 추가 | 썸네일 등 동화에 관련된 정보를 입력한다. |   | POST | /tale/info | 이유리 | 관리자, 선생님사용자 |  
PGM_TALE_007 | 동화 | 동화 썸네일 등 세부 정보 수정 | 썸네일 등 동화에 관련된 정보를 수정한다. |   | PUT | /tale/info | 이유리 | 관리자, 선생님사용자 |  
PGM_TALE_008 | 동화 | 동화 삭제 | 해당 코드의 동화를 삭제한다. |   | DELETE | /tale/{id} | 박지희 | 관리자, 선생님사용자 |  
PGM_TTS_001 | TTS | 클로바 TTS 호출 | TTS를 통해 오디오 파일을 받는다. |   | POST | /tts/play | 이유리 | 관리자, 선생님사용자, 일반사용자 |  
  |   |   |   |   |   |   |   |   |  


