# C#·WPF 개발자

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0078D4?style=flat-square&logoColor=white)
<br>
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logoColor=white)

**C#·WPF 기반의 Windows 응용 프로그램 개발자입니다.**

CCTV 영상 관제 시스템과 교육용 원격 제어 프로그램을 개발해 왔습니다.<br>
Windows·Android 애플리케이션 개발과 C++ 네이티브 SDK 연동,<br>
실시간 영상 처리 및 네트워크 장비 제어를 담당했습니다.

현재는 교육용 소프트웨어의 신규 기능 개발과 유지보수,<br>
학교 현장의 네트워크 장애 대응 및 제품 릴리스 관리를 맡고 있습니다.

[**Notion 포트폴리오 ↗**](https://bcyoo.notion.site/C-WPF-4459feb63526809ba619f9e4ad81d075)　·　[**LinkedIn ↗**](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)

## 경력

**보은전자방송통신**　·　2023.05 – 현재

- Windows·Android 원격 제어, 실시간 자막, 네이티브 SDK 연동

**딕스소프트**　·　2022.01 – 2023.01

- CCTV 영상 분석, WPF 관제 프로그램과 Go 서버 개발

## 대표 프로젝트

*교육용 소프트웨어는 코드의 처리 순서를, CCTV 관제는 조작 결과를 그림으로 정리했습니다. 그림에는 예시 데이터를 사용했습니다.*

### 01　일반 수업 · Windows와 Android 화면 공유

- 교사·학생·리모트용 Windows 프로그램 3종과 학생·리모트용 Android 앱 2종을 개발했습니다.
- Windows에서는 C++/CLI로, Android에서는 JNI로 같은 C++ SDK를 연동했습니다.
- C++ SDK가 이전 화면과 달라진 영역을 JPEG로 압축해 보냅니다. 교사 PC에서는 전달받은 좌표에 맞춰 해당 영역만 WPF로 다시 그렸습니다.

![SDK에서 변경 영역을 JPEG로 전송하고 교사 PC에서 좌표와 행 간격에 맞춰 해당 영역만 복사하는 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/screen-sharing.png)

<details>
<summary><strong>Android 화면 밀림 수정과 WPF 부분 갱신</strong></summary>

#### 단말별 캡처 버퍼 처리

- 같은 Android 13에서도 일부 단말의 화면만 왼쪽으로 밀렸습니다. 행 끝에 패딩이 있어도 행 간격이 픽셀 크기의 배수가 될 수 있었습니다.
- 픽셀 형식과 색상 순서를 확인한 뒤 행 간격이 실제 영상 한 줄의 크기와 같으면 원본 버퍼를 사용했습니다. 패딩이 있는 경우에는 유효한 픽셀만 재사용 버퍼로 복사했습니다.

![가로 4픽셀 예시. 패딩 4바이트를 건너뛰고 두 번째 행의 5~8번 픽셀만 복사하는 과정](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/row-stride.png)

#### 화면 수신과 원격 제어

- 수신 측에서는 원본과 출력 버퍼의 행 간격을 각각 적용해 변경 영역을 복사하고 `WriteableBitmap.AddDirtyRect`로 갱신 범위를 지정했습니다.
- SDK의 UDP 멀티캐스트 탐색과 TCP/IP 연결을 연동했습니다. 학생이 다시 접속하면 학생 번호로 연결 ID를 갱신하고 입력을 전달하기 전에 제어 권한을 확인했습니다.
- 교사 PC와 갤럭시탭 사이에 파일을 왕복 전송해 원본·수신본·반송본의 SHA-256 값이 일치하는지 확인했습니다.

</details>

### 02　그룹 수업 · 다중 단말 관제와 원격 제어

- 교사·그룹장·그룹원·리모트용 Windows 프로그램 4종을 C#·.NET 8·WPF(MVVM)로 개발했습니다.
- 그룹장 PC가 교사 PC에 접속하면서 그룹원의 연결도 받도록 C++/CLI 서버·클라이언트 래퍼를 구현했습니다.
- 그룹 화면에서 전체 보기로 돌아갈 때 모니터링을 다시 시작하던 중복 요청을 제거했습니다.

![전체 보기 전환 시 모니터링 시작 요청을 없애고 그룹 선택만 해제하도록 수정한 전후 비교](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/group-session.png)

<details>
<summary><strong>영상 송신자 검증과 C++ 객체의 중복 해제 방지</strong></summary>

#### 화면 전환과 재접속

- C++/CLI 콜백에서 송신자 유형과 선택한 그룹원 ID를 대조했습니다. 일치한 영상만 WPF Dispatcher를 통해 화면에 반영했습니다.
- 그룹장 연결이 끊기면 그룹원 목록과 화면 선택 상태를 초기화했습니다.
- 네이티브 담당자와 같은 전환 순서로 문제를 재현했습니다. 저는 프로그램의 요청을 추적했고, 동료는 SDK에서 영상 수신이 중단되는 문제를 수정했습니다.

#### 객체 소유권

- 상위 C++ 객체가 소유한 서버와 클라이언트를 래퍼 종료자에서도 해제하는 경로를 찾았습니다.
- 래퍼는 참조만 정리하고 상위 객체에서 메모리를 해제하도록 수정했습니다.

</details>

### 03　CCTV 관제 · PTZ 카메라 제어

- WPF 조이스틱을 대각선으로 조작할 때 한쪽 축이 범위를 벗어나면 이동 명령이 끊겼습니다.
- 고정된 캔버스에서 클릭 위치를 구하고 두 축의 좌표를 각각 보정했습니다.
- 좌표를 수평·수직 속도로 바꿔 gRPC로 전달하고 버튼을 놓으면 정지 명령을 보냈습니다.

![가상 CCTV 관제 화면에서 조이스틱 위치로 카메라의 수평·수직 이동 속도를 조절하는 장면](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/ptz-joystick.png)

<details>
<summary><strong>영상 분석 결과 전송과 장비 통신 규격 확장</strong></summary>

#### 영상 분석과 서버 통신

- Python·OpenCV·YOLOv5로 차량을 탐지하고 번호판 OCR과 보행자 경로 분석을 구현했습니다.
- Go 서버에서 탐지 정보와 차량·번호판 이미지를 구분해 gRPC로 분할 전송했습니다. 서버 담당자와 차량 색상값을 정하고 WPF에서 한글 색상명으로 표시했습니다.

#### 장비 제어와 접근 권한

- C# 클라이언트와 Go 서버 사이의 `.proto` 메시지를 직접 작성하고 줌 속도와 장비 보안등급 필드를 추가했습니다.
- ONVIF 카메라의 일괄 등록과 마우스 휠을 이용한 줌·초점 제어를 구현했습니다. MySQL 테이블과 SQL을 확장하고 sqlc가 생성한 Go 함수로 장비 설정을 저장했습니다.
- 직접 할당한 장비와 상위 그룹에서 상속한 장비를 합칠 때 장비 ID와 레이아웃 ID를 각각 비교해 중복을 제거했습니다.

[줌 속도가 카메라에 전달되는 과정 ↗](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/camera-control.png)

</details>

### 04　다중 카메라 녹화 영상 조회와 재생

- 전체 카메라의 녹화 시각을 30초 옮겼을 때 카메라마다 다른 장면이 나왔습니다.
- 카메라를 하나씩 조회할 때마다 기준 시각이 바뀌고 있었습니다. 이동할 시각을 한 번만 계산해 모든 카메라에 같은 시각의 미리보기를 요청했습니다.

![30초 이동 후 카메라 네 대의 미리보기와 WPF 타임라인이 같은 조회 시각을 표시하는 예시](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/recording-timeline.png)

<details>
<summary><strong>WPF 타임라인과 LibVLCSharp 재생 상태 처리</strong></summary>

- 타임라인에서 선택한 위치를 녹화 시각으로 변환하고 카메라 ID와 함께 서버에 전달했습니다. 반환된 주소로 영상을 재생했습니다.
- 주기적으로 재생 주소를 요청하던 코드를 수정했습니다. 재생이 끝나면 재시도를 시작하고 버퍼링이나 재생이 시작되면 요청을 멈췄습니다.
- 해당 시간대에 녹화 영상이 없으면 재생 상태를 초기화해 다른 구간을 선택할 수 있도록 했습니다.

</details>

## 심화 개발 경험

<details>
<summary><strong>Android · 프레임 처리와 송출 중지 사이의 메모리 누수</strong></summary>

- 송출을 재개할 때 앱이 이전 캡처 버퍼를 해제하지 않고 주소를 덮어쓰는 문제를 찾았습니다.
- 별도 개발 브랜치에서 버퍼를 `std::unique_ptr`로 관리하고 프레임 처리와 송출 중지에 같은 뮤텍스를 적용했습니다.
- 마지막 프레임 처리가 끝난 뒤 SDK에서 버퍼를 분리하고 앱에서 메모리를 해제하도록 수정했습니다.

![갤럭시탭 독립 시험에서는 송출 시작·중지 5회를 포함해 버퍼 9개를 모두 해제. 별도의 앱 수업 로그에서 11개가 각각 한 번씩 해제된 기록 확인](https://raw.githubusercontent.com/bcyoo/bcyoo/f3da6a33fec85c72ac0b63263b948799892112b8/assets/portfolio/buffer-lifetime.png)

</details>

<details>
<summary><strong>음성 인식·번역 공통 DLL · gRPC 스트림 전환</strong></summary>

- 두 수업 프로그램에서 함께 쓰는 .NET Standard 2.0 DLL을 개발했습니다. 음성 인식은 Google Speech-to-Text의 gRPC 양방향 스트리밍으로, 번역은 REST API로 연동했습니다.
- 마이크에 소리가 들어와도 자막과 번역이 멈출 때가 있었습니다. 새 인식기에 첫 오디오를 보낸 뒤 활성 인식기를 교체하도록 수정했습니다.
- 오디오 쓰기와 버퍼 교체를 동기화하고 `SemaphoreSlim`으로 중복 재시작을 막았습니다. WPF 시험 앱의 JSON 로그에서 전환 전후의 문장을 비교했습니다.

![기존 연결을 유지하면서 새 인식기에 첫 오디오를 전송한 뒤 활성 인식기를 바꾸는 순서](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/speech-stream.png)

</details>

<details>
<summary><strong>Windows · 다중 모니터 잠금과 네트워크 제어 권한 분리</strong></summary>

- 학생 PC를 잠글 때 WebView2 키오스크의 최상위 표시와 자동 활성화를 해제했습니다. 모니터 구성이 바뀌면 각 화면에 맞게 잠금 창을 다시 배치했습니다.
- WMI로 네트워크 어댑터를 조회하고 관리자 권한이 필요한 작업을 별도 프로세스로 분리했습니다. 이름 있는 뮤텍스로 프로세스 간 동시 변경을 막았습니다.
- 유·무선 동시 연결 시 IPv4 인터페이스와 기본 경로의 메트릭을 조정해 유선 연결을 우선했습니다.

![브라우저의 최상위 표시 해제, 모니터별 잠금 창 재배치, 해제 시 설정 복원 순서](https://raw.githubusercontent.com/bcyoo/bcyoo/f371dfa4a68b6ef3bfc1a05b6838d7e97c4f3a84/assets/portfolio/display-lock.png)

</details>

<details>
<summary><strong>FFmpeg · 녹화 첫 장면과 오디오 리샘플링 오류</strong></summary>

- 녹화 첫 장면이 검게 저장되는 문제를 수정했습니다. 화면·오디오 캡처와 타이머가 준비되고 영상 콜백을 3회 이상 받은 뒤 녹화를 시작했습니다.
- C#에서 리샘플링 결과를 전달할 때 출력 버퍼 주소와 샘플 수가 뒤바뀐 오류를 수정했습니다. 16비트 PCM의 용량을 채널당 샘플 수 × 채널 수 × 2바이트로 계산하고 부족할 때만 재할당했습니다.

</details>

<details>
<summary><strong>PHP·MySQL · 공용 계정의 사용량 중복 집계 방지</strong></summary>

- 여러 PC가 보낸 누적 사용량을 PC별 기준값과 비교해 증가분만 합산했습니다. 작은 값이 뒤늦게 도착해도 기준값을 낮추지 않았습니다.
- 동시에 들어온 요청이 같은 값을 읽지 않도록 행을 잠그고, 계정 합계와 이력, PC별 기준값을 한 트랜잭션에서 갱신했습니다.

</details>

## AI를 활용한 개발과 검증

- **설계**　그룹장 PC의 연결 구조와 음성 인식기 전환 조건을 ChatGPT와 검토했습니다. 전환 전후의 자막과 번역문은 직접 만든 WPF 시험 프로그램으로 비교했습니다.
- **회귀 시험**　Codex로 JNI와 C++ 호출 경로를 추적하고 SDK 코드에서 버퍼 해제 책임을 확인했습니다. 갤럭시탭에서 실행한 C++ 모사 시험 결과와 실제 앱 로그를 구분해 검증했습니다.
- **릴리스**　PHP 서버의 작업 범위와 승인 기준을 AGENTS.md에 정리하고 Codex Skill로 변경 내역과 릴리스 노트를 검토했습니다.

## 기술 스택

| 분야 | 기술 |
|---|---|
| **Windows** | C# · .NET 8 · WPF · MVVM |
| **Native & Mobile** | C++ · C++/CLI · Android · Java · JNI |
| **Networking** | TCP/IP · UDP Multicast · gRPC · Protobuf |
| **Video & Device** | Direct3D 11 · FFmpeg · OpenCV · ONVIF |
| **Backend & Database** | Go · MySQL · sqlc |

[**Notion 포트폴리오 ↗**](https://bcyoo.notion.site/C-WPF-4459feb63526809ba619f9e4ad81d075)　·　[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/byungchul-yoo-2721a0226/)
