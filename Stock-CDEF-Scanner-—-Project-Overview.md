프로젝트 개요

<img width="1147" height="928" alt="image" src="https://github.com/user-attachments/assets/49e73288-6039-4c79-829e-07bb8ddd28ab" />


Stock CDEF Scanner는 국내 주식 일봉 데이터를 분석하여 자체 정의한 CDEF 패턴 조건을 만족하는 후보 종목을 탐색하고 관리하는 Python 기반 스크리닝 시스템이다.

본 프로젝트는 개인적인 반복 차트 확인 작업을 자동화하는 Python 스크립트에서 출발했다.

<img width="1096" height="606" alt="image" src="https://github.com/user-attachments/assets/a16a0b3c-c9e9-4b41-999e-248c33223929" />


개발 과정에서 단순 후보 검색을 넘어 데이터 수집, 패턴 분석, Lifecycle 관리, 데이터베이스, GUI, 결과 리포트, 사용자 인증, 플랜별 권한 및 서버·클라이언트 분리 구조까지 확장하였다.

핵심 CDEF 판별 방식과 내부 분석 기준은 프로젝트의 비공개 분석 자산이며 본 Public Repository에서는 공개하지 않는다.

프로젝트의 출발점

기존 작업은 많은 종목의 일봉 차트를 직접 확인하고 특정 구조를 만족하는 후보를 사람이 선별하는 방식이었다.

이를 다음과 같은 문제로 정의했다.

반복적인 차트 탐색 작업을 데이터 기반 스캐닝으로 자동화할 수 있는가?

<img width="377" height="287" alt="image" src="https://github.com/user-attachments/assets/0e7969e0-329c-4e0c-a85f-68e5ea7df344" />


초기 구현에서는 가격 데이터의 단순 고점·저점 탐색과 사람이 인식하는 의미 있는 차트 구조 사이에 차이가 발생했다.

이를 해결하기 위해 실제 차트를 기준으로 프로그램의 분석 결과를 반복 검증했고 프로젝트 내부의 독자적인 분석 모델인 CDEF 구조를 발전시켰다.

전체 시스템 구조
                ┌───────────────────┐
                │    USER CLIENT    │
                │                   │
                │ Login             │
                │ Scan Settings     │
                │ Progress          │
                │ Result Viewer     │
                └─────────┬─────────┘
                          │
                          │ API
                          ▼
                ┌───────────────────┐
                │ PRIVATE CARTRIDGE │
                │      SERVER       │
                │                   │
                │ Authentication    │
                │ Permission        │
                │ CDEF Engine       │
                │ Lifecycle         │
                │ Data Pipeline     │
                │ Cache / DB        │
                │ Result Generation │
                └─────────┬─────────┘
                          │
                          ▼
                Operator-defined
                market information
                sources


                ┌───────────────────┐
                │     ADMIN APP     │
                │                   │
                │ Users             │
                │ Plans             │
                │ Permissions       │
                │ Account Status    │
                └───────────────────┘

<img width="1032" height="627" alt="image" src="https://github.com/user-attachments/assets/cc20a4f8-eb4d-4199-8048-ecb18f08c8e4" />


데이터 파이프라인

시스템의 기본 데이터 흐름은 다음과 같다.

시장 종목 Universe
        ↓
일봉 데이터
        ↓
정규화
        ↓
기본 필터
        ↓
CDEF 분석
        ↓
Lifecycle 판정
        ↓
종목 정보 결합
        ↓
Database
        ↓
Result

가격 및 종목 관련 데이터는 운영자가 지정한 시장·종목 정보 소싱처를 이용한다.

Public Repository에서는 실제 소싱처와 수집 구현을 공개하지 않는다.

CDEF Engine

CDEF Engine은 프로젝트의 핵심 분석 모듈이다.

단순 가격 극값을 검색하는 방식이 아니라 실제 차트 구조를 프로그램이 해석할 수 있도록 여러 검증 과정을 거쳐 발전시켰다.

구체적인 사항은 비공개한다.

비공개 범위에는 다음이 포함된다.

C/D/E/F 판별식
내부 임계값
분석 비율
가격 산정 공식
패턴 세대 판정 규칙
핵심 파라미터

Public Portfolio에서는 이를 통합하여 CDEF Engine으로 표현한다.

Lifecycle

단순 스크리너는 일반적으로 현재 조건을 만족하는 종목을 반환하고 종료한다.

본 프로젝트에서는 동일한 분석 기회를 시간에 따라 추적할 필요가 있다고 판단했다.

따라서 각 Opportunity에 상태를 부여하고 DB에서 이력을 관리하도록 설계했다.

개념적으로:

발견
 ↓
관찰
 ↓
활성
 ↓
종료

또는

기존 구조
 ↓
새로운 구조 형성
 ↓
교체

형태의 상태 전이가 발생한다.

실제 상태 전이 판정 기준은 CDEF Engine의 비공개 영역에 포함된다.

Database

SQLite를 이용해 다음 데이터를 관리한다.

스캔 실행 이력
후보 스냅샷
Opportunity
Lifecycle
종목 분류 정보
데이터 소싱 상태
분류정보 변경 이력

이를 통해 프로그램을 실행할 때마다 모든 것을 처음부터 판단하는 것이 아니라 이전 분석 상태와 연결할 수 있도록 했다.

Result Viewer

사용자 GUI에서는 분석 결과를 다음 관점으로 확인할 수 있다.

<img width="598" height="475" alt="image" src="https://github.com/user-attachments/assets/6900f075-fb3d-467c-b282-a15b10ab7ce3" />


종목
섹터
산업군
테마

종목 결과에는 시장 정보, 거래 정보, 시가총액, 가격상태 등의 정보를 함께 제공한다.

또한 종목코드 복사와 외부 차트 연결 기능을 제공해 후보 발견 후 실제 차트 검토까지 이어질 수 있도록 했다.

Authentication & Authorization

서비스 확장을 고려해 사용자 인증 구조를 추가했다.

사용자는 서버 인증 후 프로그램을 이용한다.

관리자는 계정별로:

활성 / 비활성
이용기간
Plan
기능 권한

을 관리할 수 있다.

기본 Plan은:

BASIC
PRO

구조로 설계했다.

플랜은 기본 권한 Template 역할을 하며 필요할 경우 사용자별 기능 권한을 별도로 조정할 수 있다.

Private Cartridge Architecture

프로젝트 제품화 과정에서 가장 중요하게 고려한 문제 중 하나는 핵심 분석 로직의 보호였다.

핵심 CDEF Engine을 일반 사용자 실행파일에 포함하지 않기 위해 분석 기능을 서버로 이동했다.

프로젝트에서는 이를 Private Cartridge Architecture라고 표현한다.

USER CLIENT는 분석 요청을 전달하고 서버가 반환하는 진행상황과 결과를 표시한다.

따라서 USER CLIENT와 핵심 분석 엔진의 책임을 물리적으로 분리할 수 있다.

Public Portfolio

Public Repository는 실제 제품 전체 소스코드 공개를 목적으로 하지 않는다.

대신 다음을 보여주는 것을 목표로 한다.

문제 정의 → 데이터 처리 → 분석 시스템 → 상태관리 → 사용자 경험 → 서비스 아키텍처

공개 영역:

프로젝트 목적
개발과정
UI/UX
결과 탐색
Lifecycle 도입 배경
DB 설계 개념
인증/권한 구조
Client/Server Architecture
안전하게 가공된 분석 결과

비공개 영역:

CDEF 핵심 소스코드
판별 수식 및 임계값
분석 파라미터
구체적인 데이터 소싱처
운영용 인증정보
Private Server 내부 구현
현재 개발 상태

현재 로컬 환경에서 다음 전체 흐름을 검증했다.

USER CLIENT
      ↓
LOGIN
      ↓
AUTH SERVER
      ↓
PERMISSION CHECK
      ↓
SCAN REQUEST
      ↓
PRIVATE CDEF SERVER
      ↓
SCAN
      ↓
PROGRESS
      ↓
RESULT
      ↓
USER CLIENT

<img width="1201" height="682" alt="image" src="https://github.com/user-attachments/assets/ce14273a-a067-42c1-b1d2-5d8b2fdfcfb8" />


SERVER와 USER CLIENT를 물리적으로 분리한 상태에서도 정상적으로 스캔 및 결과 반환이 이루어지는 것을 확인했다.

실제 결제 시스템 및 인터넷 운영 서버는 아직 활성화하지 않았으며 상용화 단계에서 연결할 수 있도록 별도의 후속 단계로 두었다.

프로젝트를 통해 경험한 것

이 프로젝트는 Python 문법을 연습하기 위한 예제에서 시작했지만 실제 개발 과정에서는 훨씬 다양한 문제를 다루게 되었다.

데이터 처리, 알고리즘 설계, 실제 데이터 검증, 상태관리, SQLite, GUI, 사용자 경험, 인증, 권한, Client/Server 분리, 핵심 IP 보호 및 서비스 확장성을 하나의 프로젝트 안에서 고민했다.

특히 가장 중요한 경험은 코드를 많이 작성한 것이 아니라,

사람이 가지고 있는 판단 기준을 어떻게 프로그램의 규칙으로 바꾸고, 그 결과를 실제 사용 가능한 시스템으로 발전시킬 것인가

를 반복적으로 고민했다는 점이다.