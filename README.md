# C#·WPF 개발자

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0078D4?style=flat-square&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logoColor=white)

C#과 WPF로 실시간 영상 관제와 원격 제어 프로그램을 개발합니다.

CCTV 관제 프로그램에서는 카메라 제어와 녹화 영상 재생을 맡았습니다.  
지금은 교사가 학생의 Windows PC와 Android 태블릿 화면을 보고 원격으로 제어하는 교육용 소프트웨어를 만듭니다.

[**프로젝트 화면과 문제 해결 과정 보기 ↗**](https://bcyoo.notion.site/C-WPF-4459feb63526809ba619f9e4ad81d075)

[![가상 단말을 선택하고 열기구가 움직인 영역을 갱신하는 WPF 관제 화면 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/940ea9f67f4879d4eb8bb674d3e3497e63295f8d/assets/portfolio/screen-sharing.png)](https://bcyoo.notion.site/C-WPF-4459feb63526809ba619f9e4ad81d075)

*제품의 동작을 설명하기 위해 가상 화면과 예시 데이터를 사용했습니다.*

## 경력

| 소속 | 주요 업무 | 기간 |
|---|---|---|
| **보은전자방송통신** | 실시간 화면 공유·원격 제어, 음성 인식·번역 DLL, 제품 배포 | 2023.05 – 현재 |
| **딕스소프트** | CCTV 영상 분석, PTZ 제어와 녹화 영상 재생, WPF 관제 프로그램·Go 서버 | 2022.01 – 2023.01 |

## 대표 개발 경험

<details>
<summary><strong>01　Windows·Android 화면 공유와 WPF 부분 갱신</strong></summary>

Windows 프로그램 3종(교사·학생·리모트)과 Android 앱 2종(학생·리모트)을 개발했습니다.

Windows에서는 C++/CLI로, Android에서는 JNI로 공통 C++ SDK를 연동했습니다.  
SDK는 이전 화면과 달라진 영역을 찾아 JPEG로 압축해 전송합니다.

- **캡처**　일부 Android 단말에서 화면이 밀려 원본 버퍼를 비교했습니다.  
  픽셀 형식과 색상 순서를 확인하고, 행 끝에 패딩이 있을 때 유효한 픽셀만 재사용 버퍼로 복사했습니다.
- **화면 갱신**　원본과 WPF 출력 버퍼의 행 간격을 각각 적용해 변경 영역만 복사했습니다.  
  `WriteableBitmap.AddDirtyRect`로 다시 그릴 범위를 지정했습니다.
- **파일 전송**　교사 PC와 갤럭시탭 사이에서 파일을 왕복 전송하고 원본·수신본·반송본의 SHA-256 일치를 확인했습니다.

![Android에서 행마다 패딩을 건너뛰고 유효한 픽셀만 복사하는 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/940ea9f67f4879d4eb8bb674d3e3497e63295f8d/assets/portfolio/row-stride.png)

</details>

<details>
<summary><strong>02　그룹 수업용 Windows 프로그램 4종과 C++/CLI 객체 관리</strong></summary>

교사·그룹장·그룹원·리모트 프로그램을 C#·.NET 8·WPF로 개발했습니다.  
그룹장 PC가 교사 PC에 접속하면서 그룹원 PC의 연결도 받을 수 있도록 C++/CLI 서버·클라이언트 래퍼를 구현했습니다.

> 교사 PC (서버) ↔ 그룹장 PC (클라이언트·서버) ↔ 그룹원 PC (클라이언트)

상위 C++ 객체가 소유한 서버와 클라이언트를 래퍼 종료자에서도 해제하고 있었습니다.  
래퍼에서는 참조만 정리하도록 수정했습니다.  
화면 전환 시에는 콜백의 송신자 유형과 선택한 그룹원 ID를 검사한 뒤 WPF Dispatcher로 전달했습니다.

![그룹장 PC가 교사 측 클라이언트와 그룹원 측 서버로 연결되는 구조](https://raw.githubusercontent.com/bcyoo/bcyoo/940ea9f67f4879d4eb8bb674d3e3497e63295f8d/assets/portfolio/group-session.png)

</details>

<details>
<summary><strong>03　Android 화면 송출 중 네이티브 메모리 누수 해결</strong></summary>

송출을 중지하면 SDK는 버퍼와의 연결만 끊었고, 앱은 재시작할 때 이전 주소를 덮어쓰고 있었습니다.  
별도 개발 브랜치에서 앱이 버퍼를 `std::unique_ptr`로 관리하도록 수정했습니다.  
프레임 처리와 송출 중지에 같은 뮤텍스를 적용했습니다. 마지막 프레임 처리가 끝나면 SDK에서 버퍼를 분리하고 앱에서 메모리를 해제합니다.

![캡처가 끝난 뒤 SDK에서 버퍼를 분리하고 해제하는 순서](https://raw.githubusercontent.com/bcyoo/bcyoo/940ea9f67f4879d4eb8bb674d3e3497e63295f8d/assets/portfolio/buffer-lifetime.png)

| 갤럭시탭 검증 범위 | 확인 결과 |
|---|---|
| C++ SDK 모사 시험 | 송출 시작·중지 5회를 포함한 시험에서 버퍼 9개 생성·9개 해제 |
| 동시성 시험 | 프레임 처리가 끝날 때까지 중지 요청 대기 |
| 실제 앱 수업 로그 | 캡처 버퍼 11개가 각각 한 번씩 해제된 기록 확인 |

</details>

<details>
<summary><strong>04　PTZ 카메라 제어와 다중 카메라 녹화 영상 재생</strong></summary>

### CCTV 영상 분석과 장비 제어

Python·OpenCV·YOLOv5로 차량을 탐지하고 번호판 OCR과 보행자 경로 분석을 구현했습니다.  
Go 서버에서는 탐지 정보와 차량·번호판 이미지를 구분해 gRPC 스트림으로 분할 전송했습니다.  
서버 담당자와 차량 색상 분류 기준을 정하고 Protobuf의 색상 값을 WPF에서 한글로 표시했습니다.

**조이스틱 입력과 장비 제어**

클릭 좌표가 한 축에서만 허용 범위를 벗어나도 카메라에 이동 명령이 전달되지 않았습니다.  
고정된 WPF 캔버스를 기준으로 클릭 위치를 구하고 두 축의 값을 각각 보정했습니다.  
조이스틱 중심에서 떨어진 거리를 수평·수직 속도로 바꿔 대각선 이동을 제어했습니다. 버튼을 놓으면 정지 명령을 보냈습니다.

![가상 관제 화면에서 조이스틱 위치를 수평·수직 이동 속도로 변환하는 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/25bab6de7dff2316e39597426458ee0104292329/assets/portfolio/ptz-joystick.png)

> WPF 조이스틱 → gRPC · Protobuf → Go 서버 → ONVIF 카메라

C#과 Go 사이의 메시지를 `.proto`에 직접 정의하고 장비 보안등급과 줌 속도 전달에 필요한 필드를 추가했습니다.  
마우스 휠로 확대·축소와 초점을 조절하는 기능도 구현했습니다.

[**줌 속도 전달 과정 그림 보기 ↗**](https://raw.githubusercontent.com/bcyoo/bcyoo/940ea9f67f4879d4eb8bb674d3e3497e63295f8d/assets/portfolio/camera-control.png)

**장비 등록과 접근 권한**

ONVIF 카메라를 한 번에 등록할 수 있도록 구현하고, MySQL 테이블과 SQL을 수정했습니다.  
sqlc로 생성한 Go 함수를 이용해 카메라별 보안등급과 녹화 영상 보관 기간을 관리했습니다.

사용자와 상위 그룹에 같은 장비가 할당되면 조회 결과에 중복으로 포함되는 문제가 있었습니다.  
Go 서버에서 장비 ID와 화면 레이아웃 ID를 각각 비교해 중복을 제거했습니다.

### WPF 타임라인과 LibVLCSharp 재생

WPF 타임라인에서 선택한 위치를 녹화 시각으로 변환해 카메라별 미리보기를 조회했습니다.  
카메라 ID와 선택 시각을 gRPC로 보내고, 서버가 알려 준 주소를 LibVLCSharp에 전달해 영상을 재생했습니다.

![네 대의 가상 카메라에서 같은 시각의 영상을 조회하는 녹화 타임라인](https://raw.githubusercontent.com/bcyoo/bcyoo/25bab6de7dff2316e39597426458ee0104292329/assets/portfolio/recording-timeline.png)

**30초 이동 시 카메라마다 달라지던 조회 시각**

30초 이동 버튼을 한 번 눌러도 카메라마다 다른 시각의 장면이 표시됐습니다. 카메라를 순회할 때마다 기준 시각을 30초씩 변경하고 있었습니다.  
반복문에 들어가기 전에 이동할 시각을 한 번만 계산해 모든 카메라에 같은 시각의 미리보기를 요청했습니다.

**재생 상태와 예외 처리**

재생 주소를 일정한 간격으로 요청하던 코드를 LibVLCSharp의 재생 상태에 맞춰 바꿨습니다.  
재생이 끝나면 재시도를 시작하고, 버퍼링이나 재생이 시작되면 요청을 중단했습니다.

선택한 시간대에 녹화 영상이 없어 서버에서 빈 주소를 반환하는 경우에는 재생 상태를 초기화하고 사용자가 다른 구간을 선택할 수 있도록 했습니다.

</details>

## 추가 개발 경험

<details>
<summary><strong>음성 인식·번역 공통 DLL과 gRPC 스트림 전환</strong></summary>

일반 수업과 그룹 수업에서 함께 쓰는 .NET Standard 2.0 음성 인식·번역 DLL을 개발했습니다.  
Google Speech-to-Text의 gRPC 양방향 스트리밍과 Translation REST API를 연동했습니다.

음성 인식 스트림을 교체하는 과정에서 자막과 번역이 함께 멈추는 문제가 있었습니다.

오디오를 기록하는 도중에 버퍼가 교체되지 않도록 두 작업을 동기화했습니다.  
새 인식기로 첫 오디오를 보낸 뒤에만 인식기를 전환하도록 수정했습니다.

`SemaphoreSlim`으로 재시작 요청이 동시에 실행되지 않도록 하고, 잠금을 획득한 뒤에도 종료나 취소 요청이 들어왔는지 확인했습니다.

WPF 시험 프로그램의 JSON 로그를 이용해 스트림 전환 전후의 음성 인식 결과와 번역 문장을 비교했습니다.

![첫 오디오를 전송한 뒤 새 인식기로 바꾸는 gRPC 스트림 전환 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/940ea9f67f4879d4eb8bb674d3e3497e63295f8d/assets/portfolio/speech-stream.png)

</details>

<details>
<summary><strong>FFmpeg 강의 녹화와 오디오 리샘플링</strong></summary>

화면과 시스템 오디오를 녹화하고 H.264·AAC 인코딩과 RTMP·UDP 송출을 구현했습니다.

녹화를 시작할 때 영상의 첫 부분이 검은 화면으로 저장되는 문제가 있었습니다.

화면과 오디오 캡처, 프레임 타이머가 준비되고 영상 프레임 콜백이 세 번 들어온 뒤 녹화를 시작하도록 수정했습니다.  
2초 안에 조건을 충족하지 못하면 녹화를 시작하지 않도록 했습니다.

C# 오디오 처리 코드에서 출력 주소에 샘플 수가 전달되던 오류를 수정했습니다.  
16비트 PCM의 용량을 채널당 샘플 수 × 채널 수 × 2바이트로 계산하고, 기존 용량이 부족할 때만 버퍼를 재할당했습니다.

</details>

<details>
<summary><strong>공용 계정 사용량 중복 집계와 SQL 트랜잭션</strong></summary>

여러 PC가 하나의 계정으로 음성 인식과 번역을 이용할 때 사용량이 중복 집계됐습니다.  
PHP 서버에서 각 PC가 보낸 누적값의 증가분만 합산하고, 뒤늦게 도착한 값이 작아도 기준값을 유지하도록 수정했습니다.

동시 요청이 같은 기준값을 읽지 않도록 행 잠금을 적용하고 전체 합계·사용 이력·PC별 기준값을 한 트랜잭션에서 갱신했습니다.

</details>

<details>
<summary><strong>Windows 네트워크 장치 제어와 자동 업데이트</strong></summary>

- **네트워크 장치 제어**　WMI로 어댑터를 조회하고 관리자 권한 작업을 별도 프로세스로 분리했습니다.  
  프로세스 간 뮤텍스로 동시 변경을 막고 IPv4 인터페이스 메트릭으로 유선 연결을 우선하도록 설정했습니다.
- **설치·업데이트**　WiX·MSI 업데이트에서 실행 경로로 대상 프로세스를 식별했습니다.  
  45초 안에 종료되지 않으면 기존 버전을 제거하기 전에 업데이트를 중단했습니다.

</details>

## 개발과 검증에 AI를 활용한 경험

- **설계**　ChatGPT로 그룹장 PC의 연결 구조와 음성 인식기의 전환 조건을 검토했습니다. 인식기 교체 전후의 자막과 번역문은 WPF 시험 앱에서 비교했습니다.
- **회귀 시험**　Codex로 JNI와 C++의 호출 순서를 추적한 뒤, SDK 코드에서 버퍼 해제 책임을 확인했습니다. C++ 모사 시험 결과와 실제 수업 중 앱에서 남긴 로그를 따로 검토했습니다.
- **릴리스**　PHP 서버의 작업 범위와 승인 기준을 AGENTS.md에 정리했습니다. Codex Skill로 변경 내역과 릴리스 노트를 검토했습니다.

## 기술 스택

| Category | Technologies |
|---|---|
| **Windows** | C# · .NET 8 · WPF · MVVM |
| **Native & Mobile** | C++ · C++/CLI · Android · Java · JNI |
| **Networking** | TCP/IP · UDP Multicast · gRPC · Protobuf |
| **Video & Device** | Direct3D 11 · FFmpeg · OpenCV · ONVIF |
| **Backend & Database** | Go · MySQL · sqlc |

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)
