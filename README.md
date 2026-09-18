# 안녕하세요, 유예린입니다. 👋

로봇과 다양한 소프트웨어 시스템을 연결하는  
**로봇 소프트웨어와 FMS, 로봇 시스템 연동**에 관심이 있습니다.

Python과 FastAPI를 기반으로 서버 개발을 시작해,
ROS2 기반 프로젝트에서 로봇의 상태와 작업을 관리하고  
Vision, AI, 관제 시스템과 실제 로봇을 하나의 흐름으로 연결하는 경험을 쌓았습니다.

단순히 API를 구현하는 것보다,  
**로봇과 서버, AI, 관제 시스템 사이에서 상태와 명령이 어떻게 흐르는지 설계하고  
각 시스템을 안정적으로 연결하는 과정**에 관심이 많습니다.

---

## Tech Stack

### Robotics
`ROS2 Jazzy` `rclpy` `Domain Bridge` `CycloneDDS`

### Backend
`Python` `FastAPI` `REST API` `WebSocket` `Redis`  
`SQLAlchemy` `Alembic`

### Database
`PostgreSQL` `MySQL`

### Languages
`Python` `Java` `C` `C#`

### Web / App
`HTML5` `CSS3` `JavaScript` `React` `React Native`

### Environment / Tools
`Linux` `Ubuntu` `Git` `GitHub` `Jira` `Confluence` `Slack`

> Python, FastAPI, PostgreSQL, Redis, ROS2를 중심으로 프로젝트를 진행했으며,  
> 로봇·서버·AI·관제 시스템 간 인터페이스와 시스템 통합 경험을 쌓아가고 있습니다.

---

## Featured Projects

### 🏠 AI 기반 조립식 주택 자동화 공장 시스템

> 음성 생산 요청부터 자재 검사·운반·로봇 조립·품질검사·관제까지  
> TurtleBot, Vision, Robot Cell, Unity를 하나의 생산 흐름으로 연결한 자동화 공장 시스템

**Role**  
Voice AI / FMS / Backend / Database / Robot System Integration

**Tech**  
`Python` `FastAPI` `PostgreSQL` `Redis`  
`ROS2` `WebSocket` `UDP`

**주요 구현**

- API Server · FMS Server · Telemetry Gateway 역할 분리
- PostgreSQL 기반 생산 Job · Step · Delivery · Inspection · 실행 이력 관리
- Redis Pub/Sub 및 Latest-State Cache를 이용한 실시간 상태·이벤트 처리
- ROS2 기반 TurtleBot 자재 운반 및 Robot Cell 작업 연동
- Vision 검사 결과와 생산 상태를 연계한 상태 기반 공정 오케스트레이션
- Unity 관제를 위한 생산 상태 및 로봇 데이터 WebSocket 전달
- Wake Word → STT → 자연어 명령 해석 → 업무 처리 → TTS로 이어지는 음성 생산 제어 기능 구현
- Rule Fast-path와 EXAONE LLM Fallback을 결합한 자연어 명령 해석 구조 구현

👉 [프로젝트 자세히 보기](https://github.com/eduwing-robotics/ros2-ai-cobot-repo2)

---

### 🤖 AI 기반 물류센터 안전·인력관리 자율주행 로봇 시스템

> AI 객체인식과 다중 TurtleBot3를 연동하여  
> 위험 상황 감지부터 로봇 배차, 현장 확인, 관제 알림, 이력 저장까지 수행하는 통합 관제 시스템

**Role**  
Backend / FMS / Database / ROS2 Integration

**Tech**  
`Python` `FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic`  
`ROS2` `CycloneDDS` `Domain Bridge` `WebSocket`

**주요 구현**

- FastAPI와 ROS2를 연동한 FMS 관제 서버 구축
- 화재·쓰러짐·안전모 미착용 이벤트의 우선순위 처리 및 중복 배차 방지
- 로봇 상태와 감지 위치를 기반으로 한 가용 로봇 자동 배차 및 대기 큐 구현
- PostgreSQL 기반 직원·출입·안전 사건·순찰·로봇 명령 이력 설계
- CycloneDDS 유니캐스트 및 ROS2 Domain Bridge를 이용한 다중 로봇 통신 환경 구성
- WebSocket을 통한 로봇 상태·AI 이벤트·관제 데이터 실시간 전달
- FastAPI asyncio와 ROS2 Executor 실행 구조를 분리해 웹 서버와 ROS2를 함께 운영

👉 [프로젝트 자세히 보기](https://github.com/eduwing-robotics/ros2-ai-amr-repo4)

---

## Currently Interested In

- Robot Software & System Integration
- ROS2 기반 로봇 시스템 연동
- Robot FMS / Fleet Management
- Robot Monitoring & Control
- 실시간 상태 · 이벤트 처리
- Smart Factory / Logistics Automation
- Robot Backend & Platform

---

## Contact

- GitHub: [@yyrin](https://github.com/yyrin)
- Email: yry0108yry@gmail.com
