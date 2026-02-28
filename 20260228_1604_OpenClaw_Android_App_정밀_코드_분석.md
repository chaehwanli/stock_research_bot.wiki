# 📦 [OpenClaw Android App](https://github.com/chaehwanli/openclaw/tree/main/apps/android) 정밀 코드 분석 및 아키텍처 설계서

## 1. 아키텍처 개요 (Architecture Overview)

OpenClaw Android Application은 하드웨어 디바이스에 상주하며 다양한 센서와 시스템을 제어하는 **Node(노드) 에이전트** 역할을 수행합니다. 내부적으로는 **MVVM (Model-View-ViewModel)** 패턴과 **이벤트 기반 (Event-Driven) 아키텍처**가 융합된 구조를 채택하고 있습니다. 
주요 생명주기 및 상태(하드웨어 권한, 연결 상태, 오디오 캡처 등)는 `NodeRuntime`에 의해 관리되며, UI 계층에서는 `MainViewModel`을 통해 단방향(Uni-directional)으로 상태를 전달받아 **Jetpack Compose**를 통해 렌더링 됩니다. 외부 통신(Gateway)은 WebSocket을 통한 양방향 RPC 및 이벤트 버스로 구현되었으며, 로깅부터 보안 세션까지 모든 통신 채널이 추상화되어 강력한 모듈성을 제공합니다.

```mermaid
graph TD
    %% Define Styles
    classDef ui fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef viewmodel fill:#ffe0b2,stroke:#e65100,stroke-width:2px;
    classDef core fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef net fill:#ede7f6,stroke:#4527a0,stroke-width:2px;
    classDef hw fill:#fbe9e7,stroke:#d84315,stroke-width:2px;
    classDef voice fill:#e0f7fa,stroke:#00838f,stroke-width:2px;

    %% Components
    subgraph UILayer [Jetpack Compose UI]
        MainActivity
        OnboardingFlow
        CanvasScreen
        VoiceTabScreen
    end
    class UILayer ui
    
    subgraph PresentationLayer [Presentation Layer]
        MainViewModel
    end
    class PresentationLayer viewmodel
    
    subgraph CoreLogicLayer [Core Logic Layer]
        NodeRuntime
        NodeForegroundService
        InvokeDispatcher
    end
    class CoreLogicLayer core
    
    subgraph HardwareOSHandlers [Hardware & OS Handlers]
        CameraCaptureManager
        ScreenRecordManager
        DeviceNotificationListenerService
        LocationHandler
        HardwareHandlers["..."]
    end
    class HardwareOSHandlers hw
    
    subgraph VoiceInteractionFlow [Voice Interaction Flow]
        TalkModeManager
        MicCaptureManager
        VoiceWakeManager
    end
    class VoiceInteractionFlow voice
    
    subgraph GatewayNetworkSystem [Gateway Network System]
        GatewaySession
        GatewayEndpoint
        DeviceAuthStore
    end
    class GatewayNetworkSystem net

    %% Relationships
    MainActivity --> MainViewModel
    OnboardingFlow --> MainViewModel
    CanvasScreen --> MainViewModel
    VoiceTabScreen --> MainViewModel
    
    MainViewModel -->|StateFlow Subscribe| NodeRuntime
    NodeForegroundService --> NodeRuntime
    
    NodeRuntime --> GatewaySession
    NodeRuntime --> InvokeDispatcher
    NodeRuntime --> TalkModeManager
    
    GatewaySession <-->|WebSocket RPC / Publish| Gateway
    GatewayEndpoint --> GatewaySession
    DeviceAuthStore --> GatewaySession
    
    InvokeDispatcher --> CameraCaptureManager
    InvokeDispatcher --> ScreenRecordManager
    InvokeDispatcher --> LocationHandler
    InvokeDispatcher --> HardwareHandlers
    InvokeDispatcher --> DeviceNotificationListenerService
    
    TalkModeManager --> MicCaptureManager
    TalkModeManager --> VoiceWakeManager
```

## 2. 모듈 및 인터페이스 상세 (Module & Interface Details)

이 섹션에서는 OpenClaw 시스템을 구성하는 핵심 클래스와 인터페이스의 역할을 정의합니다. 구조는 고도로 추상화되어 있으며, 각 핸들러들의 독립적인 생명주기가 보장됩니다.

- **`MainViewModel` & `NodeRuntime`**: 
  애플리케이션의 핵심 중앙 제어소입니다. `MainViewModel`은 UI에서 필요로 하는 방대한 `StateFlow` 프로퍼티들(카메라 상태, 네트워크 연결 상태, 마이크 스트리밍 등)을 `NodeRuntime`에서 그대로 투영 받아 표시합니다. 
- **`GatewaySession.Connection`**:
  WebSocket을 이용한 실시간 통신 시스템. 백오프(Backoff) 재연결 알고리즘과 DeviceId, SessionKey를 이용한 보안 인증(Identity)을 수행하며 송수신된 패킷을 `RpcResponse`로 파싱하여 상위 레벨로 전달합니다.
- **`InvokeDispatcher`**:
  외부(`GatewaySession`)에서 수신된 텍스트/JSON 명령어 패킷(예: `OpenClawCameraCommand`, `OpenClawScreenCommand`)을 스위칭하여 각 하드웨어별 특수 인터페이스인 Handler에게 전달합니다. 런타임에 동적으로 권한 및 설정(예: Foreground 동작 필수 여부)을 체크합니다.
- **`TalkModeManager`**:
  마이크 버퍼를 캡처하는 `MicCaptureManager`와 협력하여 음성 대화를 관리합니다. WakeWord를 감지(`VoiceWakeManager`)하거나 시스템 TTS를 실행하며, 텍스트 버퍼를 조합해 음성-AI 대화 파이프라인을 전담합니다.

```mermaid
classDiagram
    class NodeRuntime {
        +StateFlow~Boolean~ isConnected
        +StateFlow~String~ mainSessionKey
        +TalkModeManager talkModeManager
        +connect(endpoint: GatewayEndpoint)
        +disconnect()
        +handleGatewayEvent(event, payload)
    }

    class MainViewModel {
        +StateFlow~Boolean~ isConnected
        +connect(endpoint)
    }

    class InvokeDispatcher {
        +handleInvoke(command, paramsJson): InvokeResult
        -checkAvailability(): Boolean
    }

    class GatewaySession {
        +connect(endpoint, token, password)
        +request(method, params, timeoutMs): RpcResponse
        +sendNodeEvent(event, payload)
    }

    class TalkModeManager {
        +start()
        +stop()
        +streamAndPlay()
        -handleTranscript(text, isFinal)
        -speakWithSystemTts(text)
    }

    class DeviceAuthStore {
        +loadToken(deviceId, role): String
        +saveToken(deviceId, role, token)
    }

    %% Relationships
    MainViewModel --> NodeRuntime : Delegate
    NodeRuntime *-- GatewaySession : Composition
    NodeRuntime *-- TalkModeManager : Composition
    NodeRuntime *-- InvokeDispatcher : Composition
    GatewaySession --> DeviceAuthStore : Dependency
```

## 3. 핵심 비즈니스 흐름 (Core Business Sequences)

Node App의 특성상 가장 빈번하고 중요한 동작은 1) **Gateway 장비 탐색/인증(Connect)** 흐름과 2) **원격 명령(Invoke) 및 하드웨어 응답** 흐름입니다. 다음은 제어 명령이 외부에서 들어와 하드웨어를 작동시키고 응답을 반환하는 전체적인 Sequence Diagram입니다.

```mermaid
sequenceDiagram
    autonumber
    participant Gateway as Remote Gateway (Server)
    participant Session as GatewaySession
    participant Node as NodeRuntime
    participant Dispatcher as InvokeDispatcher
    participant Handler as Hardware Handler (e.g., Camera)
    participant OS as Android OS/Hardware

    Gateway->>Session: WebSocket Message (Method: node.invoke, Params: json)
    Session->>Node: handleGatewayEvent(event="node.invoke", payload)
    Node->>Dispatcher: handleInvoke(command="camera.snap", paramsJson)
    
    %% 권한 검사 및 전제 조건
    Dispatcher->>Dispatcher: Check Command Availability (Foreground, Permissions)
    
    alt Permissions Denied or Background
        Dispatcher-->>Session: InvokeResult.error("CAMERA_DISABLED")
        Session-->>Gateway: RpcResponse(Error)
    else Permissions Valid
        Dispatcher->>Handler: handleSnap(paramsJson)
        Handler->>OS: Capture Image / Read Sensor
        OS-->>Handler: Image Bytes (Base64)
        Handler-->>Dispatcher: InvokeResult.ok(Base64 JSON)
        Dispatcher-->>Node: InvokeResult.ok(...)
        Node-->>Session: Return valid Object
        Session-->>Gateway: RpcResponse(Result: Base64 Image)
    end
```

### 단계별 기술 설명:
1. **수신**: Gateway 서버가 WebSocket 채널을 통해 JSON 형태의 RPC 명령어(`node.invoke`)를 송신합니다.
2. **이벤트 핸들링**: `GatewaySession`의 내부 Listener(`onMessage`)가 이를 파싱하여 `NodeRuntime`으로 이벤트를 위임합니다.
3. **디스패처 분기**: `InvokeDispatcher`가 명령어 규격(예: `OpenClawCameraCommand.Snap.rawValue`)을 파싱하고, 이 명령어가 Foreground 또는 특정 하드웨어 권한이 필요한지 선제조건을 확인합니다.
4. **하드웨어 제어 처리**: 권한이 허가되어 있다면(Valid), 알맞은 `Handler` 모듈로 제어권을 넘겨 안드로이드 네이티브 API(CameraX/LocationServices 등)를 호출하여 작동합니다.
5. **결과 반환**: 네이티브 OS의 응답콜을 JSON으로 묶어 `GatewaySession`을 통해 WebSocket으로 반환합니다.

## 4. 라이브러리 및 의존성 설계 분석 (Dependencies Design)

- **`Kotlinx Coroutines` & `Flow (StateFlow)`**:
  다중 스레딩에서의 안전한 비동기 작업과 UI 상태 반환을 위해 사용되었습니다. 안드로이드 `MainViewModel` 및 컴포즈 UI와 완벽하게 반응형(Reactive)으로 밀착되어 있어, 하드웨어 센서의 초당 수백 번 발생할 수 있는 변경 사항을 효율적으로 UI에 전파합니다.
- **`Jetpack Compose` & `Navigation Compose`**:
  선언형 UI 프레임워크 도입으로, Activity/Fragment의 파편화를 제거하였습니다. 단일 액티비티 아키텍처(Single Activity Architecture) 및 `MainViewModel`을 매개로 UI를 렌더링하도록 묶어(State Hoisting), 관리의 효율성과 성능을 높였습니다.
- **`OkHttp3` & WebSocket**:
  Restful API 요청뿐만 아니라 고속의 양방향 WebSocket 통신 채널을 안정적으로 유지하기 위해 채택되었습니다. 내부적으로 백오프(Backoff) 및 핑(Ping)/퐁 메커니즘 처리에 견고함을 제공합니다.
- **`CameraX` (`1.5.2`)**:
  안드로이드 기기 파편화로 인한 Camera2 API의 복잡성을 회피하기 위해 사용되었습니다. 단순한 스티치 이미지가 아닌, 렌즈 리스트업, 해상도 제어, Video 클립 레코딩 등 고급 렌즈 제어 기능을 일관되게 제공하기 위해 인프라 계층에 녹아있습니다.
- **`Security Crypto` & `BouncyCastle (bcprov)`**:
  단순한 패스워드 인증을 넘어 Gateway 장비 간의 신뢰 교환(Trust), 디바이스 인증 페이로드 암호화 및 TLS(보안 계층 프로토콜) 핸드셰이크를 안전하게 자체 처리하기 위해 코어 시스템에 결합되어 있습니다.
- **`DNS-Java` (`3.6.4`)**:
  로컬 네트워크(LAN) 상에서 멀티캐스트(mDNS/Bonjour) 핑을 전송, 연결 가능한 Gateway 주소를 사용자가 IP 타이핑 없이 즉시 자동 탐색하도록 해주는 스마트한 스캐닝 용도로 도입되었습니다.

## 5. 아키텍트의 인사이트 (Insights & Recommendations)

**[아키텍처 강점 요약]**
1. **높은 유연성 및 확장성**: `InvokeDispatcher` 패턴을 통한 커맨드 릴레이 패턴이 매우 우수합니다. 새로운 하드웨어 센서(예: 조도, 심박수 측정)가 추가되더라도 `Enum/String` 커맨드와 `Handler` 인터페이스 한 쌍만 추가하면 끝이므로 기존 시스템의 수형 변경(OCP 원칙 적용 준수)이 없습니다.
2. **독립된 UI & 런타임 제어**: UI 컴포넌트(`Compose`)와 로직(`NodeRuntime`)이 강하게 분리되어 백그라운드 서비스 및 화면이 꺼진 Background 환경에서도 `NodeForegroundService`를 통해 앱이 강력하게 작동할 수 있는 높은 영속성을 확보했습니다.

**[개선 및 리팩토링 제언 (Recommendations)]**
1. **God Object 존재 가능성 (`MainViewModel`, `NodeRuntime`)**:
   `NodeRuntime`이 약 840줄, `TalkModeManager`가 1300줄 이상의 방대한 코드 및 기능(통신, 하드웨어 초기화 묶음 처리 등)을 포함하고 있습니다.
   * **개선**: 하위 로메인 로직 그룹화 기법(Facade Pattern)이나 `UseCase` 도메인 레이어 도입을 통해, 각 비즈니스(Connection Management, Voice Management, UI State Bridge) 등으로 분리할 것을 권장합니다. (Ex. `GatewayConnectionManager`, `StateObservationManager`)
2. **`DeviceNotificationListenerService` 개선**:
   현재 메모리맵(`DeviceNotificationStore`) 내에서 정적 백업을 운영 중이지만, OS에 의해 프로세스가 갑자기 Kill 될 경우 모든 캐시가 손실될 수 있습니다. 
   * **개선**: 영구적으로 유지되어야 할 Notification 기록이 있다면, Room 데이터베이스나 DataStore 등으로 캐시를 주기적으로 덤프하는 내결함성 설계가 추가 확보된다면 더욱 더 안정적인 시스템이 될 것입니다.
