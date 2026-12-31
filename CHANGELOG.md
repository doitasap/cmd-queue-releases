# 변경 이력

이 문서는 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/) 형식을 따릅니다.
릴리스 태그를 밀면 워크플로가 해당 버전 절을 릴리스 본문으로 가져갑니다.
릴리스 페이지는 영어 사용자도 보므로 버전 절마다 한국어 아래에 `---` 를 두고 같은 내용을 영어로 덧붙입니다.

## [Unreleased]

### 추가
- 프로젝트와 아이디어 대화에 목표일을 두고 타임라인과 제안으로 관리한다 (30e5eee)
- MCP 허브에서 서버를 찾아 프로젝트에 추가하고 자료 대화·수집·큐 실행에서 쓴다 (5d1934c)
- 외부 일감을 받은 일감 인박스로 받아 승인하면 큐에 넣고 성공하면 원본에 회신한다 (b3d9f26)
- 받은 일감 연결 마법사·승인 화면을 다듬고 Todoist 프로젝트 규칙과 승인 때 명령 수정·큐 선택을 더한다 (ced218b)
- 자료 링크가 스크립트로 늦게 그리는 페이지·표·이미지를 받고, 격리 밖 수정과 원본 변경을 보여 준다 (9c64ea5)
- 자료를 확장자에 맞게 보고 저장한 페이지를 고치며 자료 대화에 파일을 첨부하고 지난 대화로 돌아간다 (32cbb29)
- 반복 스케줄에 하루 여러 시각과 매월 여러 날짜를 지정한다. 이 버전에서 저장한 시각 지정 반복 규칙은 0.5.0 이하에서 읽지 못하므로, 되돌릴 수 있게 하려면 업데이트 전에 앱 데이터를 백업해야 한다 (f6d6947)
- 자동 큐에 완료 항목 모두 지우기 버튼을 단다 (5a55b84)
- \#230 아이디어 탭에서 주제로 대화하고, 제안·큐로 실행한 결과를 다시 대화로 돌려받는다 (063fabb)
- 연결 모듈까지 읽어 분석하고, 다른 모듈 변경은 제안함으로 받는다 (bbf5be7)
- 알림 팝업에서 여러 질문 결정에 답하고 제안을 수락·기각한다 (47c55a3)
- \#276 카드 실행이 만든 문서 파일을 카드 첨부로 자동으로 달고, 「자료함에 넣기」로 자료함의 알맞은 자리에 넣는다 (f25d4dc)
- 응답 보기·세션 이력 창에 ⌘F 찾기 막대를 추가한다 (4723051)
- 아이디어 대화에 상태·목표, 스케줄 회차 추적, 리포트 파일을 더한다 (490355a)
- 스케줄 규칙에 커넥터 이벤트 트리거를 더한다 (5ffcc89)
- 커넥터 규칙 편집기에서 조회 인자 형식과 필터 값 후보, 커넥터 선택 순서를 알려 준다 (3d7b7fd)
- 대화형 터미널을 집중 세션 카드로 띄워 상태를 보고 결정에 답하며 별도 팝업 창에서 입력한다 (b15dd66)
- 트레이에서 사용 패턴 인사이트 리포트를 만들고 이중점수로 개선 포인트를 보인다 (eb2efe6)
- 새 카드·아이디어 대화의 기본 모델·effort 를 설정에서 고르고 「기본」에 실제 값을 보인다 (f16ebd7)
- 집중 터미널 상태줄에서 Claude 세션 ID 를 복사할 수 있게 한다 (88b1886)
- 소스 설정에서 라벨 같은 연결 키를 폴더에 잇는 규칙을 추가할 수 있게 한다 (a2f46e6)
- 받은 일감에서 승인한 업무를 F/U 팝업으로 추적한다 (09a5077)
- 워크트리로 옮겨 간 작업을 원래 프로젝트·카드에서 추적한다 (eb48f0d)
- 받은 일감 F/U 를 별도 패널로 나누고 회신 방식을 소스·건별로 고를 수 있게 한다 (586ca96)
- 아이디어 대화에서 큐 제안을 결정할 때까지 답을 보류한다 (f3e2b8c)
- 아이디어 대화의 목표를 단계로 나눠 계획하고 승인하면 체인으로 큐에 넣는다 (25113dc)
- 실행 비용을 기록하고 주간 사용률에 따라 모델을 낮추거나 자동 실행을 멈춘다 (40c0e64)
- 비용 패널·카드 비용·캐시 경고를 화면에 보이고 카드 옵션을 바꿀 수 있게 한다 (3247982)
- \#109 세션 타임라인 탭에서 월·주 단위로 실행 기록을 보고 완료 목록을 Markdown 으로 내보내며, 큐에서 지운 카드도 기록과 로그를 남긴다 (153ac8e)
- \#941 인사이트 리포트가 체인·스킬·모델 라우팅 개선 제안 카드를 내고, 카드 버튼을 누르면 확인을 거쳐 큐에 넣거나 모델을 바꾼다 (a415779)
- 목표 단계 분해 때 서로 기대지 않는 단계를 병렬로 실행한다 (bd26479)
- \#275 자료 탭을 목차 페이지형으로 바꾸고 연결 모듈 관계 층을 더한다 (d37e82b)
- 자료 목차 현재 프로젝트 절에 자료 전체를 읽어 개요·현황·과제·액션 아이템으로 정리하는 프로젝트 요약을 더한다 (d9d1392)
- 목표 분해 목표에 목표일을 두고, 목표를 따로 보는 추적 화면과 대화 목록의 갈라진 목표 줄·답하는 중 표시를 더한다 (51575c0)
- 카드의 「관계 n」 판에서 이어진 카드를 실행 순서·세션·작업 폴더·묶음으로 보고, 선행 대기 이유를 칩에 보인다 (15beca5)
- 아이디어 레일 F/U 를 「큐로 →」 로 보내 큐 항목이 직접 확인·조치하게 한다 (8ee8f4b)
- 잇지 않은 저장소의 변경 제안을 제안함에서 연결 모듈로 추가하고 묶어 수락한다 (589cacd)
- \#494 타임라인 머리의 「리포트」로 이번 주·지난 주·이번 달·지난 달이나 직접 고른 기간(최대 62일)의 세션을 근거 링크가 달린 HTML 작업 리포트로 만들어 브라우저로 연다. Claude CLI 로 하는 AI 요약은 선택이며, 켜면 세션 제목과 입력이 CLI 로 전달된다 (Pro 미리보기) (b20c366)
- \#489 집중 터미널 팝업에 ☆ 북마크 버튼을 두어 그 세션을 바로 북마크에 넣는다. 해제는 메인 창에서 한다 (5f26ca0)
- \#487 아이디어 대화에서 답의 큐 결과를 「곁가지에서 기다리기」로 곁가지 대화가 받게 하고, 목표 추적 화면의 「이 목표로 대화」로 목표별 곁가지 대화를 연다. 목표가 끝났을 때 이어 묻는 곳은 설정 `idea.goal_follow_target`(기본 `branch`, `main` 이면 메인 대화)으로 고른다 (36f7baa)
- \#492 아이디어 대화 목록에서 곁가지 대화를 부모 대화 아래 들여 쓴 줄로 보인다 (aa84c1a)
- \#486 아이디어 레일이 끝난 지 오래된 F/U·돌아온 결과를 「정리됨 n개」로 접고, 상황 정리의 「새 세션」으로 정리 내용을 이어받은 새 claude 세션을 시작하며, 요약의 「F/U 후보로 넣기」로 비판 의견과 남은 할 일을 F/U 에 넣는다 (8c52895, f97c4cf, 5996ee7)
- \#270 📚 자료 대화에도 큐 제안 결정 대기 상자와 결과 자동 이어 묻기를 붙이고, 답 끝 「→ n」으로 그 답에서 나간 큐 작업과 상태를 보며 끝난 결과를 골라 다음 질문에 함께 보낸다 (0bbd200)
- 브라우저 확장의 분석 모드와 아이디어 이어가기를 CmdQ 에 붙인다 (af6ce1e)
- \#296 타임라인에 「일」 보기를 더해 하루 동안 한 일을 요약 한 줄과 시간순 세션 카드로 펼치기 없이 보고, 오늘 보기에는 자동 큐의 실행 중·대기 항목도 함께 보이며, 월·주 날짜 숫자를 누르면 그날로 간다 (426a295, f2d7075)
- 프로젝트 요약을 만들 때 자료를 주제별 장으로 묶고 장 편집 명령을 더한다 (523b2e6)
- 자료 탭 첫 화면을 요약 → 목차 → 장 순서의 책 문서로 보여 주고 장을 편집한다 (e739b59)
- 타임라인에 하루 기록을 행 단위로 가져오는 조회를 추가한다 (426a295)
- 자료 목록에 선택 모드를 두어 여러 자료를 골라 한 번에 지운다 (8f29e32)
- 자료 여러 개를 프로젝트 잠금 한 번과 목차 갱신 한 번으로 지우는 일괄 삭제 커맨드를 추가한다 (88b25d0)
- 뒤로로 빠져나온 화면을 ⌃→ 로 다시 여는 앞으로 단축키를 추가한다 (aa785f8)
- 자료 드로어를 대화·자료·연결 세 탭으로 나누고 큐 작성 화면을 대화 자리에 띄운다 (20f7e8c)
- 자료 대화를 저장해 앱을 다시 띄워도 이어 묻고, 결정함 처리 결과를 다음 질문에 알린다 (8ee8d37)
- Google 캘린더 앱을 앱바에 더한다 (a6722e9)
- Todoist 패널에서 빠른 추가로 할 일을 만든다 (7bb4ac6)
- 단계 곁가지를 선행 순서대로 자동으로 이어 간다 (21aeb30)
- \#306 자료함에서 자료를 다른 연결 모듈이나 현재 프로젝트로 옮긴다 (68916c9)
- 관제 보드에서 대화형 터미널을 최대 2×2 격자로 열어 읽고 입력한다 (4ce97b1)
- 목표일이 도래하면 알림 팝업 카드로도 알린다 (9ccfeed)
- 빠른 질문창에 회의 녹음과 회의록 자동 생성을 더한다 (5504cb7)
- 스케줄 규칙에 N분마다 반복을 더한다 (b42fd74)
- 회의 녹음 받아쓰기 모델을 앱 안에서 받는다 (0f62255)
- 받은 일감 행에서 작업 경로를 바꾼다 (13a8cb2)
- 한 프로젝트나 아이디어 대화에 목표일을 여러 개 등록한다 (d2b1072)
- To Do 카드를 상단에 고정해 먼저 처리할 일을 맨 위에 둔다 (c8dbb55)
- 수락한 제안과 답한 결정에 끼어들어 내용을 고치거나 지시를 더한다 (c04fcb5)
- 대화형 터미널을 자동 큐 카드로 넘겨 무인으로 이어 실행한다 (ab6ad5f)
- claude 가 남긴 작업 제안을 모아 수락할 수 있는 제안함을 추가한다 (e49970c)
- 앱 전체 화면을 디자인 v2 로 개편한다 (8d9755b)
- 받은 일감을 기존 카드에 연결하고 완료는 버튼으로만 회신한다 (917143e)
- 진행 상황 팝업으로 카드 진행·실패·완료를 본다 (e7af2ca)
- 아이디어 대화에 5칸 작업 지시서와 인터뷰 카드를 추가한다 (4d1f813)
- CmdQ Clipper 에 분석 모드·mermaid 도식·팝업 보기를 더한다 (0c20230)
- 전용 에이전트 패널에 폴더 읽기·브라우저 확장 페이지 보내기·대기 첨부 지우기를 더한다 (8e62193)
- Todoist 인박스에서 링크를 열고 여러 할 일을 한꺼번에 처리한다 (07582c8)
- 기존 할 일을 재지정할 때 날짜와 마감일도 바꾼다 (7563813)
- 관제 보드를 ⌃⇧⌘S 단축키로 열고 닫는다 (5c96111)
- Clipper 대화 탭에서 아이디어 대화로 이어가기를 더한다 (2833ee4)
- 큐에 할 일이 있는 동안 맥의 유휴 잠자기와 App Nap 을 막는다 (a449515)

### 변경
- 스케줄 회차를 큐 화면에서 숨기고 실행 기록에서 응답·터미널·세션 이력을 열며, 스케줄 회차는 동시 실행 상한에 세지 않는다 (0825dc2)
- 이름을 붙인 터미널은 ☆ 로 즐겨찾기할 때 그 이름을 별칭으로 저장한다 (6847e61)
- 첨부 다이얼로그에서도 링크 이름을 바꿀 수 있게 한다 (28ddaee)
- 연결 추가 샘플 표에서 본문 열을 빼고, 회신 단계에 마친 뒤 Claude 에게 시킬 일 입력란을 더한다 (8d22a03)
- 소스 설정에서 마친 뒤 Claude 에게 시킬 일을 고칠 수 있게 한다 (0770e5d)
- 일감으로 받아온 작업은 세션이 조용해진 뒤 닫고 카드에 처리 완료 버튼을 둔다 (ebdcafa)
- 카드 첨부를 마커 없이도 목차로 넘겨 작업 중 필요한 것만 읽게 한다 (969eb8f)
- 대화형으로 넘긴 카드의 터미널도 한도 리셋 뒤 자동으로 이어 간다 (d1130b1)
- 큐 카드·헤더·제안 칩에 색과 위계를 되살리고 목록만 스크롤한다 (3f9bbd7)
- 받은 일감을 ⌘L 로 여닫고 단축키 설정에서 바꿀 수 있게 한다 (9798756)
- 받은 일감 승인의 기본값을 To Do 큐와 격리 끔으로 바꾼다 (c603f5a)
- 아이디어 링크 첨부에서 「로그인이 필요한 링크」 체크를 없앤다 (741d8c4)
- 아이디어 탭에서도 / 를 누르면 대화하기 입력칸으로 포커스를 옮긴다 (4996530)
- 격리 결과 diff 본문을 git diff 처럼 추가·제거 줄마다 색칠한다 (7f2777a)
- 제안 「바로 큐에 넣기」 카드를 제안 경로의 탭에 넣고 그 탭을 열어 활성화한다 (ab28cb4)
- [자료] 표시가 없어도 첫 실행에 프로젝트 자료 목차 경로를 안내 블록으로 넘긴다 (fce43f7)
- 소스 설정에서 연결 규칙의 연결 키를 고치고 규칙을 지울 수 있게 한다 (eaff606)
- 격리 세션 결정 답신을 원 경로 카드로 잇는다 (fd167be)
- 격리 worktree 안에서 생긴 카드의 경로를 탭으로 더한다 (52f746a)
- 회차 감지 첨부를 서랍에서 따로 보이고 실행 기록에서 연다 (5649593)
- 아이디어·자료 대화 답을 짧고 쉬운 말로 쓰게 한다 (894972a)
- 상황 정리 버튼이 한 줄에 들어가도록 아이디어 레일 폭을 360px 로 넓힌다 (43330c5)
- F/U 상태가 워크트리로 이어받은 카드까지 따라가게 한다 (c079afa)
- 연결 추가 마법사를 소스 설정과 같은 세그먼트·스위치 모양으로 맞춘다 (85e7e23)
- 삭제한 카드도 #번호 검색으로 세션 이력을 찾는다 (202341e)
- 타임라인 대화형 작업을 세션 제목과 건수로 요약하고 카드 줄을 줄인다 (2e92e9e)
- 완료된 카드에 그 세션의 대화형 터미널이 살아 있으면 「완료」 대신 「대화형」 배지를 붙이고 누르면 그 터미널로 간다 (fe2d650)
- 폴더가 없는 경로의 큐 항목 제안도 수락하면 폴더를 만들고 탭을 열어 격리 없이 실행한다. 다른 모듈 제안은 계속 막는다 (a80c975)
- 결정을 무시하면 변경 없는 격리 worktree 를 정리한다 (c302296)
- 진행 상황 팝업이 카드 없이 직접 연 대화형 터미널도 실행 중으로 보이고, 누르면 그 터미널을 연다 (09df1ff)
- 격리 실행이 결정을 묻고 끝나면 변경이 없어도 worktree 를 지우지 않고 남겨 답신이 그 자리에서 이어 간다 (4f5bc82)
- \#275 자료 목차와 내용 칸의 줄·글자를 줄여 단순하게 보인다 (bada70f)
- 사용 안내서의 자료 탭 설명을 목차·내용 칸 화면에 맞추고, 소개 페이지에 여러 모듈에 걸친 작업 절을 더한다
- 소개 페이지의 앱 구조 공시·개인정보 문장과 개인정보 처리방침에 연결 모듈 파일(`.cmdq/modules.json`·`.idea/modules.xml`)을 프로젝트 폴더에 쓰는 동작을 밝힌다
- 소개 페이지의 반복 스케줄 설명을 회차가 큐 화면에 끼어들지 않고 결과는 실행 기록에서 보는 지금 동작에 맞춘다
- 소개 페이지에 잇지 않은 저장소의 변경 제안도 카드에서 이어 수락한다는 문장을 더하고, 사용 안내서에서 연결 모듈이 없을 때의 설명을 새 세션 프롬프트에 묶음 키 안내가 붙는 지금 동작에 맞춘다
- F/U 에서 고른 항목만 큐로 보낸다 (953ed7e)
- 자료 목차 상태 상자에서 원본이 바뀐 파일 자료를 바로 다시 가져온다 (3d696a3)
- 묶음 단계가 앞 단계의 격리 결과가 병합될 때까지 기다리고, 막힌 이유를 카드·제안·자료 관계에 같은 말로 보인다 (8a09207)
- 소개 페이지에 실행 산출물을 카드 첨부로 받아 자료함에 넣는 흐름과 프로젝트 요약을 소개하고, 단계로 나눈 목표에도 목표일을 붙인다는 문장을 더한다
- 타임라인 경로 필터가 worktree 기록을 git 기준 원래 프로젝트로 묶고 내보내기도 같은 기준을 쓴다 (ed4574f)
- 아이디어 레일 산출물·대화 산출물 줄에서 파일 경로를 복사한다 (83a0a96)
- \#488 카드의 「관계 n」 칩에 커서를 올리거나 키보드로 포커스하면 이어진 카드 판을 미리 보인다 (3f2d433)
- 관계 칩을 누르면 큐에 그 카드와 이어진 카드만 보이고, 다시 누르거나 해제 버튼으로 돌아온다 (9e9b79f)
- \#497 타임라인 경로 필터의 버튼이 아무것도 고르지 않았을 때는 「전체 선택」, 고른 뒤에는 「선택 해제」로 바뀌어 한 번에 토글한다 (18d8eea)
- 사용 안내서에 프로젝트 요약·목표의 목표일과 추적 화면·타임라인 경로 필터·산출물 경로 복사를 적고, 아이디어 대화 목표일을 아이디어 탭에서도 정한다는 지금 동작에 맞춘다
- 좁은 서랍의 산출물 행 겹침을 막고 자료함 넣기 창을 기존 확인창 모양에 맞춘다 (9e4e09f)
- 소개 페이지 타임라인 절에서 단계로 나눈 목표의 목표일 문장이 어색하게 이어지던 것을 다듬는다
- 실행의 마지막 답에 적힌 문서 경로도 카드 산출물로 첨부한다 (07b03ab)
- 아이디어 대화의 「단계로 나눠 실행」 목표와 그 목표의 곁가지 대화를 사이드바 목표 줄 하나로 합치고, 곁가지 대화에 목표 단계를 보인다 (03d0515)
- 빠른 질문 창을 답을 받은 뒤 다시 열면 새 질문 상태로 시작한다 (12b09be)
- 타임라인 주·월 칸에서 합계를 경로 이름 아래 줄로 내린다 (3234514)
- 아이디어 대화 기본 effort 를 high 로 둔다 (bc8a648)
- 연결 그래프의 관계 곡선·화살촉·라벨·범례가 서로 겹치지 않게 한다 (b39c83c)
- 원본 대조 diff 의 떨어진 덩어리 사이에 구분 줄을 넣고 라이트 테마에서 바뀐 단어를 진하게 보인다 (931b482)
- 자료 이름을 바꾸면 상세 헤더 제목을 웹뷰를 다시 불러오지 않고 새 이름으로 바꾼다 (e2a09c6)
- 자료 수집의 사설 주소 접근을 막고 자료 무결성 검사를 보강한다 (75a846b)
- 결정함 답신 큐 항목을 그 세션을 처음 실행한 경로 카드 아래에 묶는다 (fe29872)
- 경로별 격리 설정의 저장 버튼을 마지막 입력칸 아래로 옮긴다 (c4a6322)
- 앱바를 오른쪽 고정 아이콘 줄과 가운데 팝업으로 바꾼다 (8bcc81b)
- 앱 종료 때 위젯 서버를 정리하고 콘솔의 Todoist 시제품 입구를 뺀다 (d4c70f4)
- Todoist 앱을 원격 서버와 로그인으로 바꾸고 날짜 보기 탭을 더한다 (0b7d529)
- Todoist 팝업 제목에서 시제품 표기를 뺀다 (11387f1)
- 업무 총괄 문서를 앱 언어로 그린다 (5a3667e)
- 업무 총괄 보기에 일감 수·요약 안내와 복사됨 표시를 더한다 (93fc6e9)
- 진행 상황·전용 에이전트 버튼을 오른쪽 앱바 아래 칸으로 옮긴다 (5eedae5)
- 관제 보드와 격자에서 격리 실행 카드도 이어받고 격자에 올리며, 터미널은 그 카드의 worktree 안에서 연다 (80bf633)
- 앱 화면의 「Pro 미리보기」 배지를 숨긴다 (07d2900)
- 트레이 메뉴·인사이트 리포트·카드 비용 툴팁에서 Pro 미리보기 문구를 뺀다 (dc075fa)
- 도래한 목표일이 3개를 넘으면 알림을 요약 카드 하나로 묶는다 (1befc79)
- 사용 안내서의 목표일 알림 설명을 알림 시점부터 완료할 때까지 날마다 다시 알리는 지금 동작에 맞추고, 요약 카드 문장을 낱장 카드 설명 뒤로 옮기며, 알림 절에 목표일 카드를 더한다
- Clipper 대화의 참고할 프로젝트를 여러 개 고를 수 있게 한다 (7fba07b)
- Clipper 제안·분석의 참고할 프로젝트도 여러 개 고를 수 있게 한다 (33f0b95)
- 받은 일감 로드맵 탭에서 업무 총괄을 의존 도식·상태판이 든 브라우저 페이지로 열고, 상태 칩을 누르면 그 칸으로 이동한다 (517a113)
- 전체보기 로드맵 탭의 업무 총괄을 프로젝트별 탭으로 나누고 상태 칩 줄을 위에 고정한다 (cffff2d)
- 회의 녹음이 무음이면 알리고 마이크를 고를 수 있게 한다 (de3ce99)
- 메인 대화가 곁가지 진행 상황을 알고 결과를 취합할 수 있게 한다 (93acb05)
- 완료 항목 모두 지우기가 병합 여부를 정하지 않은 격리 카드를 남긴다 (916bbe8)
- 다른 세션에서 병합한 격리 카드를 병합됨으로 바꾸고 워크트리를 정리한다 (263c05b)
- git 훅이 격리 카드 병합을 거부하면 이유를 알림과 결정함에 보인다 (811f6d0)
- \#315 병합한 카드의 답·앞 세션의 제안·[등록]한 스케줄·아이디어 카드의 후속 제안 결과가 원래 대화로 돌아온다 (a17d3f5)
- 끝난 카드를 이어 만든 문서를 자료함에 기록하고 대화형 시작에도 맥락을 붙인다 (\#315) (f6a851d)
- 끝내지 못한 회의 녹음을 이어서 받아쓰거나 버릴 수 있다 (d47b9bd)
- 다른 카드가 기다리는 To Do 카드도 직접 처리 완료할 수 있고, 확인 창이 뒤 단계가 언제 시작하는지 알린다 (#314) (9d51470)
- \#314 곁가지에 답하는 중·답 기다림·결과 대기를 보이고, 메인의 결론을 곁가지에 전달하며, 실패한 로드맵 갱신을 다시 시도하거나 단계를 직접 끝내 다음 단계를 시작한다 (5a50eb6)
- \#314 병합이 거부된 카드에 이유를 남기고 거기서 터미널을 열거나 수정 작업을 넣어 고치게 한다 (5e6c134)
- 완료 회신을 보내기 전에 확인하고, 지운 소스의 일감 연결을 남기며, 재계획 중 옛 단계 실행을 막는다 (98af1c2)
- \#314 기다리는 끼어들기 지시를 카드에 보이고, 격자·집중 터미널에서 무인으로 전환하며, 결정 답에 이미지를 붙인다 (163896a)
- \#315 순서를 지킬 수 없는 묶음 제안은 수락하기 전에 알리고, 대화에 전한 뒤 재실행으로 바뀐 결과를 표시한다 (14631df)
- \#315 실행 중인 작업이 있는 대화를 지우기 전에 알리고, 정리된 격리 카드를 원 폴더의 새 대화로 이어 가며, 재시작으로 답을 받지 못한 질문을 다시 보낸다 (b1f3bb2)
- 실패한 스케줄 회차를 실행 기록에서 다시 실행·정리하고 격리 결과를 처리한다 (\#315) (ff80f5b)
- 앱 창을 보고 있을 때는 결정 요청 알림을 띄우지 않는다 (63c7e58)
- 알림 팝업·위젯에서 세션 알림을 끌 수 있게 한다 (98d8af6)
- 모든 알림 카드에서 우측 상단 🔕 로 세션 알림을 끌 수 있게 한다 (8ead97c)
- 같은 세션 묶음에서 실행 중인 카드를 맨 위에, 모두 끝나면 마지막으로 실행된 카드를 맨 위에 보인다 (eb78683)
- 커넥터 패널의 비활성 버튼 hover·공백 후보 라벨·사용자 정보 URL 출처 표시를 다듬는다 (0350db8)
- 제안 처리 문구의 「기각」을 「거절」로 통일한다 (b995cc3)
- 진행중 체크에 대화형 터미널이 열린 카드도 넣는다 (b9b57a6)
- 카드 산출물 첨부를 Finder 에서 볼 수 있게 한다 (ae373bb)
- Clipper 탭별 요약 실행에서 탭 전환 직후 클릭을 거절하고 원래 🟢 제목을 보존한다 (59938e1)
- 타임라인 경로 묶음 머리를 한 줄로 두고 같은 수의 계측 없는 행을 합친다 (5a1a961)
- Clipper 설정 화면에서 모든 사이트 읽기를 한 번에 허용한다 (da7a4b6)
- Google 캘린더에서 Calendar MCP API 가 꺼져 있으면 켜는 방법과 콘솔 링크를 보인다 (5fd0aa1)
- Clipper 사이드 패널 실행 목록 항목에 닫기 버튼을 달아 끝난 실행을 목록에서 감춘다 (34f642b)
- 브라우저 확장이 보낸 페이지를 늘 전용 에이전트의 새 대화에 붙인다 (9908ced)
- 전용 에이전트 대화를 아이디어 대화와 완전히 나누고 에이전트를 지우면 대화도 함께 지운다 (5e42caa)
- 모든 작성자 커넥터 규칙은 작성자 조건이 있어야 실행한다 (98e81df)
- 자료 제안 한도를 한 번에 10건으로 올린다 (ba3ed30)
- 날짜가 겹치면 연기 제안이 끝나지 않은 목표일을 옮긴다 (a363c38)
- 큰 요청은 분할 제안을 먼저 내고 끝나며 앞 단계를 끝까지 기다린다 (2bb7247)
- 카드가 서로를 기다려 멈추게 되는 변경은 저장하지 않고 이유를 알린다 (033a197)
- 그 밖의 기능 개선
- 인식 실패 구간이 있는 회의는 물어본 뒤에만 음성을 지우고, 음성이 남은 회의를 다시 받아쓸 수 있게 한다 (477eecd)

### 수정
- 큐 항목이 턴을 끝냈는데도 실행 중으로 남지 않게 마지막 결과로 확정한다 (5aa3ab2)
- 격리 결과 diff 창에서 변경 파일 없음 문구가 세로로 꺾이지 않게 한다 (d037a3f)
- 자료 목록에서 요약 없음과 원본이 바뀜 배지가 겹치지 않게 나란히 둔다 (64c7174)
- 자료 대화 빈 화면이 재시작하면 대화가 비워진다고 잘못 안내하지 않게 한다 (fad0d01)
- 한도로 회수돼 리셋을 기다리는 터미널을 트레이 줄과 리셋 대기 점에 센다 (5957975)
- 트레이 영어 문구에서 터미널 리셋 대기 칸이 자동 큐 대기와 구분되게 한다 (e27d2e6)
- 트레이 아이콘 갱신이 메인 스레드와 서로 기다려 앱이 멈추던 문제를 고친다 (831c6b1)
- 자료 드로어 단축키를 한 번 더 누르면 드로어를 닫는다 (0f875bf)
- \#226 개발 DB 의 메타 42 에서 기동하지 못하던 마이그레이션 복구 순서를 고친다 (abb70e7)
- 변경 없이 정리된 격리 worktree 를 되살려 결정 답신·터미널로 잇고, 결정함·제안함은 맨 위 카드를 펼쳐 이어 펼친다 (b25396d)
- 제안함 처리 기록 행이 칩을 타원으로 늘리고 결과를 잘라 먹던 배치를 고친다 (6ff27ce)
- 대화형으로 넘긴 카드가 한도 회수 뒤 리셋 대기에 갇히지 않게 한다 (985b316)
- 트레이 상태 점 색을 되살리고 메뉴 항목에 이모지를 붙인다 (d273f93)
- 결정함에서 펼친 카드를 처리하면 다음 카드가 펼쳐지게 한다 (3248b0d)
- MCP 서버를 바꾸면 열어 둔 자료 대화의 MCP 상태를 다시 읽는다 (05a62bb)
- 연계 조회가 게이트웨이 오류(502·503·504)를 받으면 두 번까지 다시 보낸다 (fe0e154)
- 결정함 ↗ 터미널이 변경 없이 정리된 격리 worktree 를 되살린 뒤 세션을 연다 (2bd8c94)
- 격리 결과의 변경 파일 수와 diff 에 커밋 전 변경도 보인다 (a18ce98)
- 감지 첨부 줄의 × 를 사용자 첨부 줄과 같은 칸에 둔다 (14df22e)
- .mcp.json 범위 MCP 서버를 목록·수집에서 찾지 못하는 문제를 고친다 (9d267fd)
- 받은 일감의 원본 열기 링크가 기존 Todoist 소스에서 보이지 않던 문제를 고친다 (0376a87)
- 받은 일감 원본 링크가 바뀌면 수정 시각이 같아도 갱신한다 (04efde1)
- 비용 패널 경로 이름 잘림·금액 반올림·구분점 간격을 고친다 (a80413a)
- 끝난 카드의 대화형 실행과 「종료」로 끝낸 터미널도 타임라인에 기록한다 (39609d2)
- \#359 큐 아래 범례 줄 끝의 비용 안내가 오른쪽 아래 진행 상황 버튼에 가리지 않게 한다 (798492b)
- 이어 묻는 아이디어 대화에도 현재 지침을 전달한다 (2acdf97)
- 실물 확인에서 찾은 목차·연결 지도·링크 웹뷰 결함을 고친다 (b8c4f2f)
- 목표 추적 화면 본문을 계획 패널 작성 칸의 세로 배치로 되돌린다 (e899e94)
- 서버 과부하(529) 오류를 사용 한도로 판정하지 않는다 (5d67cda)
- 자료 목차에서 파일을 열면 보기 전환과 다시 가져오기가 숨던 문제를 고친다 (4315342)
- 제안을 기각·보류해도 큐 카드의 관계 판이 다시 그려지지 않던 문제를 고친다 (4315342)
- 연결 모듈로 묶기 실패가 늘 같은 문구로만 나오던 것을 이유별 문구로 나눈다 (4315342)
- 병합되지 않은 완료 단계를 묶음의 완료가 아니라 막힘으로 센다 (4315342)
- 목표 계획 도중 대화로 나갔다 돌아오면 골라 둔 목표일이 사라지던 문제와, 목표를 지운 뒤 날짜가 남던 문제를 고친다 (4315342)
- 저장된 프로젝트 요약을 읽는 동안 요약 만들기 버튼이 눌리던 문제를 고친다 (4315342)
- 자료 관계 페이지 후속 단계 상태 색이 적용되지 않던 문제를 고친다 (4315342)
- 답변 줄의 배너 꼴 문구를 한도로 오판하지 않고 5-hour 배너를 잡는다 (76eaadc)
- 격리 실행이 남긴 .claude-context 산출물을 「변경 없음」 정리로 지우지 않는다 (ecf5971)
- 헤드리스 결과 글의 5-hour 한도 문구를 한도로 판정한다 (4f22af7)
- 곁가지를 보는 중 부모 대화를 지우면 「← 메인 대화」 머리를 거둔다 (7865f19)
- 링크 웹뷰 표시가 실패하면 10초 안내가 구체 오류 문구를 덮지 않게 한다 (1a664e3)
- 관계·묶음 거르기 중 범위 밖 카드로 이동하면 거르기를 풀고 간다 (a667911)
- 작업 리포트 조회가 세션 상한에 걸리면 완료 알림에 생략 안내를 붙인다 (5376473)
- 정리 전 확인 경로에 글롭을 적으면 저장하지 않는다 (09084e3)
- 아이디어 대화 이어 묻기 답이 끝나면 보류 상자 제목을 곧바로 바꾼다 (b0ee971)
- 저장소를 대소문자만 다르게 적어도 아직 없는 자료 폴더의 겹침을 잡는다 (fd8a182)
- 결정함에서 제안을 승인하면 열려 있던 자료 화면에 새 본문을 바로 보인다 (fd6dad3)
- 본문이 sandbox iframe 안에만 있는 링크(Drop)도 본문 저장·수집이 되게 한다 (13a7c5d)
- 읽기 전용 터미널을 첨부 다이얼로그 아래 모달로 본다 (be5b56c)
- 떠 있는 버튼이 앱바의 앱 관리 버튼을 가리지 않게 왼쪽으로 옮긴다 (769f62d)
- 헤드리스 실행의 result 줄을 모두 합산해 앞 턴 비용·토큰이 빠지지 않게 한다 (18a8aed)
- 자료 옮기기에서 남의 파일을 지우거나 변경을 잃지 않게 한다 (9360730)
- 헤드리스 이어진 턴의 결과 답을 응답 요약에 모두 담는다 (15b6bd2)
- HTTP 커넥터가 라벨 규칙을 100건 상한보다 먼저 거르게 한다 (1bb4e4c)
- 백그라운드 에이전트가 남은 채 끝난 큐 실행을 완료로 처리하지 않는다 (257eb0b)
- \#310 설정 저장과 회의 받아쓰기 모델 받기가 겹쳐도 받은 모델 경로가 옛 값으로 돌아가지 않는다 (bf91747)
- \#312 타임라인 추정 비용을 Opus 5.6·Sonnet 5.6 공식 단가로 계산하고, 이미 저장된 비용도 다음 스캔에서 바로잡는다 (c989f4d)
- 격리 카드를 정리하거나 완료 카드를 지울 때 산출물·선행 카드·재개할 폴더를 잃지 않게 한다 (#314) (9d74237)
- \#315 남은 단계 없이 끝낸 목표의 목표일을 완료하고, 승인할 때 고른 폴더를 업무 총괄이 따른다 (f5a72e9)
- 앞 단계의 터미널이나 이어진 작업이 끝날 때까지 뒤 단계가 기다리고, 터미널에서 끝낸 답을 넘겨받는다 (#314) (05c4c79)
- \#314 결정 답·무인 전환 지시에서 이미지 표식을 되돌리거나 옮겨도 같은 이미지를 보내고, 실패한 카드를 터미널로 연 뒤 한도로 회수돼도 고친 명령을 남긴다 (6010861)
- 새로 뜬 알림 팝업이 첫 클릭에 바로 답하고, 닫아서 숨긴 메인 창이 Dock 아이콘으로 돌아온다 (#317) (da0253a)
- 백스페이스로 지운 [IMAGE] 를 ⌘Z 로 되돌리면 같은 이미지가 전송된다 (#317) (da0253a)
- 곁가지 단계 번호를 제안 순서대로 붙이고, 끊긴 실행의 실패 이유에 내부 JSON 대신 안내를 보인다 (#317) (da0253a)
- 배지가 많아도 「설정」이 창 밖으로 밀리지 않고, 목표 줄의 상태와 단추가 겹치지 않는다 (#317) (da0253a)
- 폴더에 직접 넣은 소스도 「새로고침」 한 번으로 조회한다 (#317) (da0253a)
- 자동완성을 확정해도 바로 뒤의 [IMAGE] 가 지워지지 않게 한다 (#317) (12cd915)
- 완료 항목 지우기 안내의 묶인 카드 수를 실제와 맞춘다 (#317) (36156ae)
- 대화 목록의 배지가 고정 단추와 겹치지 않게 하고 열린 드로어를 상단 높이에 맞춘다 (#317) (5eac917)
- Dock 아이콘은 숨긴 메인 창만 꺼내고 한도 사유에 잘린 JSON 을 보이지 않는다 (#317) (e1ce7d9)
- 옛 단계의 대화가 터미널이나 이어받은 카드에 남아 있으면 재계획 승인을 막고 이유를 보인다 (#316) (2a887a9)
- 스케줄 실행 기록에서도 병합 거부 이유를 보고 수정 작업을 넣는다 (#316) (2a887a9)
- 이어진 카드가 남아 있으면 스케줄 회차가 겹친 것으로 본다 (#316) (2a887a9)
- 새 대화로 이은 카드의 답을 원래 일감의 완료 회신에 쓴다 (#316) (2a887a9)
- 답한 뒤 큐 결과가 바뀐 곁가지를 대화 목록과 취합 상자에 표시한다 (#316) (2a887a9)
- 수정 지시와 새 대화 지시 칸에 이미지를 붙여 넣는다 (#316) (2a887a9)
- 답하지 못한 질문을 다시 보낼 때 공유한 답과 웹 검색 설정을 유지한다 (#316) (2a887a9)
- 처리 완료 창에 재계획 검토를 기다리는 단계를 구분해 보인다 (#316) (2a887a9)
- 실행 중인 claude 가 CmdQ 밖에서 종료돼도 실패로 끝내지 않고 같은 세션에서 이어 실행한다 (562595cc)
- 앱에서 띄운 claude 가 로그인 셸에서 export 한 환경 변수를 물려받게 한다 (280009f)
- 처리 완료 버튼을 완료 카드에서만, 대화형 터미널이 점유하지 않을 때만 보인다 (b102ded)
- 앱 밖 병합 정리가 막 열린 터미널의 작업 폴더를 지우지 않게 하고, 재실행 확인에서 사라질 산출물을 알린다 (#314) (2660951)
- 이어 가는 스케줄이 앞 회차의 답하지 않은 질문을 덮지 않는다 (#315) (c3b1a76)
- 밖에서 종료된 실행이 이어지는 순간에 정지를 눌러도 새 프로세스를 바로 끝낸다 (05b613a)
- 그 밖의 버그 수정
- 멈추기를 누른 뒤 상태가 바로 보이고 측정값 없는 평균과 가려진 버튼을 고친다 (e5a16d7)
- 한도로 멈추는 순간 이어진 새 프로세스도 멈추고 리셋을 기다린다 (64fcd5f)
- 뒤 카드가 남은 앞 단계를 기다리는지 화면과 자동 큐가 같게 본다 (427f42f)
- 하위로 옮긴 단계의 「이 카드 다음」에 기다리는 카드를 보인다 (f84b9bb)
- 네트워크가 끊기면 자동 큐가 기다렸다가 같은 세션에서 이어 실행한다 (f02212e)
- 큐 항목이 끝나고 다음 항목이 시작될 때까지 잠자기 방지를 유지한다 (4036f4b)
- 회의 녹음 받아쓰기에서 같은 문장이 끝없이 반복되지 않게 하고, 받아쓰지 못한 구간을 표시한다 (20796b9)

## [0.5.0] - 2026-11-16

### 추가

- 큐 항목을 격리 실행할 수 있습니다. 추가바 아래 줄의 「격리 실행」을 켜면 그 항목을 별도 git worktree 에서 돌리고, 끝나면 병합·버리기·브랜치로 남기기 중에서 고릅니다. git 저장소가 아닌 경로에서는 이 토글이 보이지 않습니다.
- 스케줄 규칙의 「완료 후 카드」로 성공한 회차의 카드를 큐에서 지울 수 있습니다. 경로별 기본 규칙은 설정 › 스케줄 카드 정리에서 경로마다 탭을 나눠 정하고, 지울 카드를 미리 보고 확인해야 적용됩니다. 지운 내역은 실행 기록의 「정리 기록」 탭에 남습니다.
- 자료 드로어가 대화·자료·연결 세 탭으로 나뉘었고, 큐 작성 화면은 대화 탭 자리에 뜹니다.
- 자료 대화가 저장되어 앱을 다시 띄워도 이어서 물을 수 있습니다. 결정함에서 처리한 결과는 다음 질문에 함께 전달됩니다.
- 자료 대화에서 「MCP 도 함께 묻기」를 켜면 MCP 서버가 연결된 프로젝트에서 그 서버의 읽기 도구로 원본에도 묻습니다. 답의 근거는 「자료」와 「원본(MCP)」로 나눠 보여 줍니다. 쓰기 도구와 다른 MCP 서버, 저장소 파일 읽기는 막혀 있고, 지금은 GitHub 서버만 지원합니다.
- MCP 서버로 하위 본문과 본문 안 링크를 재귀로 수집합니다. 지금은 GitHub 이슈·PR·파일 주소만 되고, 깊이는 기본 3(1~10)이며 페이지마다 claude 를 한 번씩 실행합니다.
- MCP 로 수집한 페이지에서 「원본과 대조」를 누르면 그 페이지만 다시 받아 줄 번호와 바뀐 단어를 보여 줍니다. 저장본을 바꾸거나 원본 갱신 필요 제안으로 남길 수 있습니다.
- 웹뷰 수집이 로그인 화면에 닿으면 멈춥니다. 같은 웹뷰에서 로그인한 뒤 이어 받으면 됩니다.
- 연결 모듈을 「폴더 고르기」로 직접 잇습니다. 열린 탭 여러 개를 한 번에 고를 수 있고, 자료가 아직 없는 폴더도 연결됩니다. 모듈마다 붙임을 끄고 켤 수 있으며, 경로가 없는 모듈은 붙이지 않습니다. 끊었던 모듈을 다시 연결하면 붙은 상태로 시작합니다.
- 연결 탭에서 연결 모듈을 목록과 그래프로 바꿔 봅니다. 그래프는 관계 종류와 방향 화살표, 노드 역할을 겹치지 않게 그리고, 빌드 도구에서 알 수 있는 의존 관계는 자동으로 채웁니다. 그래프에서 바로 탭을 열거나 연결을 끊을 수도 있습니다.
- 연결 폴더 루트의 CLAUDE.md·AGENTS.md·README.md 를 질문과 `[자료]` 실행, 자료 대화에 문서로 붙입니다. 이 사본은 앱 데이터의 `linked-docs/` 에 생깁니다.
- 자료 목록의 「선택」으로 여러 자료를 골라 한 번에 지웁니다.
- 결정 요청과 🔔 를 켠 카드의 완료를 데스크톱 팝업이나 상단 위젯으로 알립니다. 알림 방식은 설정 › 알림에서 고릅니다.
- 「뒤로」로 빠져나온 화면을 「앞으로」 단축키(⌃→)로 다시 엽니다.

### 변경

- 데이터베이스가 v38 로 올라갑니다(v33~v38 마이그레이션). 기존 스케줄 규칙의 「카드 유지」는 「경로 기본값 따름」으로 바뀌지만, 경로 규칙이 없거나 꺼져 있으면 예전처럼 카드를 남기므로 동작은 그대로입니다.
- 연결 모듈 개수 상한 설정을 없앴습니다. 업데이트하면 그동안 상한 때문에 빠지던 연결 모듈도 모두 붙고, 한 번에 붙는 수는 내부 안전 한도인 200개까지입니다.
- 결정함 답신은 기본으로 큐로 보내고, 「터미널로 보내기」는 보조 버튼으로 옮겼습니다. 큐로 간 답신은 그 세션을 처음 실행한 경로의 카드 아래에 묶입니다.
- 추가바의 알림 체크박스를 없앴습니다. 새 카드는 설정의 「새 카드 🔔 기본값」을 따르고, 🔔 는 카드나 대화형 터미널 머리에서 켜고 끕니다.
- 자료 수집 중 공개 사이트에서 사설 주소로 넘어가는 리다이렉트와 iframe 을 막습니다. 확인 대기 중인 자료 변경이 있으면 링크 다시 저장과 폴더 다시 가져오기를 멈추는 식으로 자료 무결성 검사도 보강했습니다.
- 자료 이름을 바꾸면 상세 화면 제목이 웹뷰를 다시 불러오지 않고 바로 바뀝니다.

### 수정

- 본문이 sandbox iframe 안에만 있는 링크(Drop 등)도 본문 저장과 웹뷰 수집이 됩니다. iframe 주소에 든 토큰은 기록이나 화면에 남기지 않습니다.
- 저장된 자료 대화를 읽지 못하면 새 질문이 대화 전체를 덮어쓰던 문제를 고쳤습니다. 이제 원래 파일을 앱 데이터의 `ask-chat-backup/` 에 옮겨 둔 뒤 저장합니다.
- 결정함에서 정정 제안을 승인해도 열려 있던 자료 화면에 옛 본문이 보이던 문제를 고쳤습니다.
- 저장소 경로를 대소문자만 다르게 적었을 때 아직 없는 자료 폴더가 저장소 안에 있다는 것을 놓쳐 자료 폴더 읽기까지 막히던 문제를 고쳤습니다.
- 자료 대화와 결정함의 작은 화면 문제를 고쳤습니다. 무결성 카드가 내부 라벨 대신 「항목 #1」처럼 보이고, 「큐로 이어가기」 인용 카드에서 마크다운 기호가 빠지며, 후속 지시 템플릿 관리 화면에서 겹치던 제목을 정리했습니다.

---

### Added

- Run a queue item in isolation. Turn on "Isolated run" in the row under the add bar and the item runs in a separate git worktree; when it finishes, you choose to merge, discard, or keep it as a branch. The toggle is hidden for paths that are not git repositories.
- With "Card after the run completes" on a schedule rule, the card of a successful run can be removed from the queue. Set a per-path default under Settings › Schedule card cleanup, which now has a tab for each path; a path rule takes effect only after you preview and confirm the cards it would remove. Removed cards are listed on the "Cleanup log" tab of the run history.
- The materials drawer now has three tabs, Chat, Materials, and Links, and the queue composer opens in place of the Chat tab.
- Materials chat is saved, so you can keep asking after restarting the app. Results you handled in the Decision inbox are passed along with your next question.
- Turn on "Also ask MCP" in materials chat and, in a project with a connected MCP server, claude also asks the source through that server's read-only tools. Answers show their sources split into "Material" and "Source (MCP)". Write tools, other MCP servers, and reading repository files are blocked. Only the GitHub server is supported for now.
- Collect sub-pages and in-body links recursively through an MCP server. Only GitHub issue, PR, and file URLs are supported for now; depth defaults to 3 (1–10), and claude runs once per page.
- On a page collected through MCP, "Compare with source" re-fetches just that page and shows line numbers and changed words. You can replace the saved copy or leave a source-outdated proposal.
- Webview collection pauses when it reaches a sign-in page. Sign in in the same webview, then resume.
- Link a module directly with "Choose folder". You can pick several open tabs at once, and folders that have no materials yet can be linked too. Attach can be turned on or off per module, and modules whose path is missing are not attached. A module you unlinked and link again starts out attached.
- Switch the Links tab between List and Graph. The graph draws relation types, direction arrows, and node roles without overlapping, and fills in dependencies that the build tools reveal. You can open a tab or unlink a module right from the graph.
- CLAUDE.md, AGENTS.md, and README.md at the root of a linked folder are attached as documents to questions, `[자료]` runs, and materials chat. These copies are stored under `linked-docs/` in the app data.
- Use "Select" in the materials list to pick several materials and delete them at once.
- Decision requests and the completion of cards with 🔔 on can now appear as a desktop popup or a top widget. Choose the style in Settings › Notifications.
- Reopen a screen you left with "Back" using the "Forward" shortcut (⌃→).

### Changed

- The database moves to v38 (migrations v33–v38). "Keep the card" on existing schedule rules becomes "Follow path default", but when there is no path rule or it is off, the card is kept as before, so behavior does not change.
- The setting that capped the number of linked modules is gone. After updating, linked modules that the cap used to leave out are all attached, up to an internal safety limit of 200 at a time.
- Replies from the Decision inbox now go to the queue by default, and "Send to terminal" moved to a secondary button. A reply sent to the queue is grouped under the card of the path where that session first ran.
- The notification checkbox in the add bar is gone. New cards follow "🔔 on new cards" in Settings, and you turn 🔔 on or off in the card or interactive terminal header.
- Material collection blocks redirects and iframes that lead from a public site to a private address. Material integrity checks are stricter too; for example, saving a link again or re-importing a folder pauses while a material change is waiting for review.
- Renaming a material updates the detail header title right away without reloading the webview.

### Fixed

- Links whose body lives only inside a sandboxed iframe (such as Drop) can now be saved and collected through the webview. Tokens in the iframe URL are not kept in logs or shown on screen.
- If a saved materials chat could not be read, a new question no longer overwrites the whole chat. The original file is moved to `ask-chat-backup/` in the app data before saving.
- Approving a correction proposal in the Decision inbox no longer leaves the old text on an open materials screen.
- Fixed a case where, if the repository path was written with different letter case, CmdQ missed that a not-yet-created materials folder sits inside the repository and reading the materials folder was blocked.
- Fixed minor display issues in materials chat and the Decision inbox: integrity cards show labels such as "Item #1" instead of internal ones, quote cards in "Continue in queue" drop Markdown symbols, and the overlapping title on the follow-up template screen is cleaned up.

## [0.4.0] - 2026-11-09

### 추가

- 스케줄 화면이 생겼습니다. 특정일·매일·매주·매월·리셋 직후 같은 반복 규칙을 정해 두면 그 시각에 큐 항목을 만듭니다. 주간 한도·이전 회차·놓친 회차 조건을 걸 수 있고, 연속 3회 실패하면 규칙이 꺼집니다. ⌘1·⌘2 로 큐와 스케줄을 오가며, 단축키는 설정에서 바꿉니다.
- 헤더 결정함이 claude 세션이 사람의 결정을 기다리며 멈춘 질문을 카드로 모읍니다. 그 자리에서 답하면 대화형 터미널을 띄워 보내고, 「큐로 보내기」로 자동 큐 이어실행도 고를 수 있습니다.
- 헤더 🔍 또는 ⌘K 로 모든 세션에서 내가 했던 질문을 찾고, 결과를 눌러 그 세션 이력으로 바로 갑니다.
- 대화형 터미널 창 헤더의 ✎ 로 창을 닫지 않고 터미널 이름을 바꿉니다.
- 트레이 메뉴에 「후원하기…」를 넣었습니다. 누르면 GitHub Sponsors 페이지가 열립니다.

### 변경

- 대화형 터미널이 떠 있을 때 터미널 목록 단축키(기본 ⇧⌘T)를 누르면 「백그라운드로 계속」처럼 터미널을 내립니다. 프로세스는 계속 돕니다.
- 카드 세션 칩과 대화형 터미널 헤더의 세션 표기를 누르면 resume 명령 대신 전체 세션 ID 만 복사합니다.
- 자동 큐에서 같은 세션의 카드는 체인으로 묶여 차례로 이어 실행됩니다.

### 수정

- 리셋 시각이 잘린 채 다시 그려진 지난 한도 배너 때문에 큐가 멈추고 터미널이 회수되던 문제를 고쳤습니다.
- 터미널 이름을 편집하는 중에 즐겨찾기 별칭 편집이 함께 열리던 문제를 고쳤습니다.
- 업데이트 확인에 쓰는 인증서 검증 라이브러리(rustls-webpki)와 루트 인증서 묶음을, 신뢰가 철회된 중간 인증서를 받아들이던 보안 권고가 해소된 버전으로 올렸습니다.

---

### Added

- A new Schedule screen. Set a repeating rule (a specific date, daily, weekly, monthly, or right after a usage reset) and CmdQ creates a queue item at that time. Rules can depend on the weekly limit, the previous run, or missed runs, and a rule turns itself off after 3 failures in a row. Switch between Queue and Schedule with ⌘1 and ⌘2; you can change the shortcuts in Settings.
- The Decision inbox in the header collects questions where a claude session stopped to wait for your decision. Answer on the spot and CmdQ sends it through an interactive terminal, or pick "Send to queue" to continue it in the auto queue.
- Search your own prompts across every session with 🔍 in the header or ⌘K, and jump straight to that session's history.
- Rename a terminal with ✎ in the interactive terminal window header without closing the window.
- The tray menu has a "Sponsor…" item that opens the GitHub Sponsors page.

### Changed

- When an interactive terminal is open, the terminal list shortcut (⇧⌘T by default) sends it to the background like "Keep running in background". The process keeps running.
- Clicking the session chip on a card or the session label in the interactive terminal header copies only the full session ID instead of a resume command.
- In the auto queue, cards for the same session are chained and run one after another.

### Fixed

- A previous usage-limit banner redrawn with its reset time cut off no longer stops the queue and reclaims terminals.
- The bookmark alias editor no longer opens while you are renaming a terminal.
- The certificate verification library (rustls-webpki) and the bundled root certificates used for update checks are upgraded to versions that resolve advisories about trusting distrusted intermediate certificates.

## [0.3.0] - 2026-10-16

### 추가

- 백그라운드 터미널 목록에서 ✎ 를 눌러 터미널에 이름을 붙입니다. 이름은 목록·리셋 대기 행·터미널 창 헤더에 함께 보이고 앱을 다시 켜도 남습니다. 비우고 확정하면 자동 제목으로 돌아갑니다.
- 대화형 터미널 헤더의 🕐 로 그 세션의 질문 이력을 터미널 위에 엽니다. 닫으면 보던 터미널로 돌아갑니다.

### 변경

- 큐 작업은 시작 후 30분이 지났다고 멈추지 않고, 출력 없이 30분이 지났을 때 멈춥니다. 출력이 계속 나와도 6시간이 지나면 멈춥니다. 실패 사유에 둘 중 어느 쪽인지 남습니다.
- 앱 아이콘을 새 로고로 바꿨습니다.

### 수정

- 업데이트 확인 대화상자의 "CmdQ 을 다시 시작합니다" 조사 오류를 "앱이 다시 시작됩니다"로 고쳤습니다.
- 한도로 터미널이 회수되면 헤더 🕐 로 연 세션 이력도 함께 닫힙니다. 이력 창이 메인 화면 위에 남지 않습니다.
- 업데이트 확인에 쓰는 TLS 라이브러리(rustls)를 보안 권고가 해소된 버전으로 올렸습니다.

---

### Added

- Name a terminal with ✎ in the background terminal list. The name shows in the list, the waiting-for-reset row, and the terminal window header, and it stays after you restart the app. Clear it and confirm to go back to the automatic title.
- Open the session's prompt history over the terminal with 🕐 in the interactive terminal header. Closing it takes you back to the same terminal.

### Changed

- Queue tasks no longer stop 30 minutes after they start. They stop after 30 minutes with no output, and after 6 hours at most even if output keeps coming. The failure reason says which one applied.
- The app icon uses the new logo.

### Fixed

- The update dialog no longer shows a wrong Korean particle after the app name.
- When a terminal is reclaimed at the usage limit, the session history opened with 🕐 closes with it instead of staying over the main window.
- The TLS library (rustls) used for update checks is upgraded to a version that resolves recent security advisories.

## [0.2.0] - 2026-10-14

### 변경

- 트레이 「업데이트 확인…」에서 배포된 업데이트 정보를 찾지 못하면, 네트워크를 확인하라는 문구 대신 그 사실을 그대로 알립니다.
- 업데이트를 설치할 때 멈추는 작업 안내가 실제로 멈출 것만 말합니다. 실행 중인 자동 큐 작업이나 열린 대화형 터미널 중 0개인 쪽은 빠집니다.

---

### Changes

- When Check for Updates… in the tray can't find published update information, it now says so instead of asking you to check your network.
- Before installing an update, the warning lists only the work that will actually stop. Running auto-queue tasks or open interactive terminals are left out when there are none.

## [0.1.0] - 2026-10-14

첫 공개 릴리스입니다.

### 주요 기능

- 프로젝트 경로별로 Claude Code 명령을 큐에 넣고 위에서부터 차례로 실행합니다.
- 사용 한도에 걸린 작업은 실패로 끝내지 않고 리셋을 기다렸다가 이어서 실행합니다.
- 메뉴 막대에서 진행 상황과 5시간·주간 사용량, 리셋까지 남은 시간을 봅니다.
- 바로 돌릴 일은 자동 큐에, 검토할 일은 To Do 에 나눠 둡니다. claude 세션은 대화형 터미널로 직접 열 수도 있습니다.
- 자주 쓰는 세션을 즐겨찾기로 고정해 경로별로 다시 엽니다.
- 명령 입력창에서 `/` 로 스킬을 자동완성하고 파일·링크·메모를 첨부합니다.
- 한국어와 영어 화면을 지원합니다.
- Apple 공증을 받은 앱입니다. 새 버전이 나오면 설치할지 묻고, 서명을 확인한 뒤 업데이트합니다. 트레이의 「업데이트 확인…」으로 직접 확인할 수도 있습니다.

### 시작하기 전에

- Claude Code CLI 를 설치한 뒤 터미널에서 `claude` 를 한 번 실행해 Claude 계정으로 로그인해 두십시오. 로그인하지 않으면 큐 작업이 실행되지 않고 사용량도 보이지 않습니다.

---

The first public release.

### Highlights

- Queue Claude Code commands per project path and run them in order, top to bottom.
- Tasks that hit the usage limit don't fail. They wait for the reset and then continue.
- See progress, 5-hour and weekly usage, and the time left until reset from the menu bar.
- Keep tasks to run right away in the auto queue and tasks to review in To Do. You can also open claude sessions directly in an interactive terminal.
- Pin sessions you use often as bookmarks and reopen them by path.
- Autocomplete skills with `/` in the command input, and attach files, links, and notes.
- The interface is available in Korean and English.
- The app is notarized by Apple. When a new version is out, it asks before installing and verifies the signature before it updates. You can also check from Check for Updates… in the tray.

### Before you start

- Install the Claude Code CLI, then run `claude` once in a terminal and log in with your Claude account. Without a login, queued tasks don't run and usage isn't shown.
