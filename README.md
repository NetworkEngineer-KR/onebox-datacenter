<img width="100%" alt="원박스 데이터센터 · 서버 한 대 안의 가상 데이터센터" src="./images/onebox-card.svg" />

# 🗄️ 원박스 데이터센터 (OneBox Datacenter)

> 물리 서버 **한 대**(Dell R630) 안에 서로 격리된 **가상 데이터센터 두 개**를 만들고, 각 데이터센터에 컴퓨트 · 스토리지 · 고가용성 · SDN 계층을 실제 데이터센터와 같은 순서로 쌓은 프로젝트입니다.

| 항목 | 내용 |
| :--- | :--- |
| 기간 | 2026.11 |
| 형태 | 개인 프로젝트 · 한국전파진흥협회(RAPA) 클라우드 보안 전문가 과정 가상화 실습 기반 |
| 규모 | 물리 ESXi 1대 → 테넌트 2개 → nested ESXi 4대, vCenter 2대, NSX Manager 1대, Edge 2대 |
| 기술 | VMware vSphere 8 (ESXi · vCenter) · vSAN ESA · iSCSI · Storage DRS · VCHA · NSX 4.1 · Windows Server 2022 · Cisco Catalyst · PowerCLI |

<br>

## 📌 1. 왜 서버 한 대인가

교육기관 실습실, 사내 테스트 랩, 소규모 호스팅처럼 **장비는 한 대인데 쓰는 사람(팀, 고객)은 여럿**인 곳이 많습니다. 이런 곳에서 서버를 그냥 나눠 쓰면 서로의 VM과 네트워크가 섞이고, 한 사람의 실수가 전체 장애로 번집니다.

이 프로젝트는 그 상황을 가정하고, **서버 한 대를 테넌트별 독립 데이터센터로 나누는 것**을 목표로 했습니다. 각 테넌트는 자기만의 ESXi 호스트, vCenter, 데이터스토어, 오버레이 네트워크를 갖고, 다른 테넌트와는 L2부터 분리됩니다.

<br>

## 🎯 2. 요구사항과 구축 결과 (AS-WAS → AS-IS)

| 요구사항 | 기존 문제 (AS-WAS) | 구축 결과 (AS-IS) | 적용 기술 |
| :--- | :--- | :--- | :--- |
| **테넌트 격리** | 서버 하나를 나눠 쓰면 VM과 네트워크가 섞임 | 테넌트마다 **전용 vSwitch · vmnic · VLAN(61/62)**, 각자 nested ESXi 2대 | `VSS`, `VLAN trunk`, `Nested ESXi` |
| **공용 서비스 통합** | 테넌트마다 DNS · 스토리지를 따로 두면 관리 지점이 늘어남 | Windows Server 한 대에 **AD/DNS + iSCSI Target**, 테넌트별 iSCSI 대상 분리 | `AD DS`, `DNS`, `iSCSI` |
| **중앙 관리** | 호스트를 하나씩 따로 관리 | 테넌트별 **vCenter + 클러스터(DRS 부분 자동화)**, **VDS**(업링크 2, dPG 2) | `vCenter`, `DRS`, `VDS` |
| **무중단 스토리지 점검** | 저장소를 점검하려면 VM을 꺼야 함 | **Storage DRS 클러스터**: 데이터스토어를 유지보수 모드로 바꾸면 **VM 3대가 자동으로 다른 저장소로 이동** | `Storage DRS`, `Storage vMotion` |
| **관리 서버 이중화** | vCenter가 하나라 죽으면 관리 불가 | **vCenter HA** (Active · Passive · Witness) | `VCHA` |
| **외부 스토리지 의존 탈피** | 공유 스토리지가 없으면 클러스터 기능 제한 | nested 호스트 디스크로 **vSAN ESA** 스토리지 풀 | `vSAN ESA` |
| **네트워크 셀프서비스** | 서브넷을 늘릴 때마다 물리 스위치에 VLAN 추가 | **NSX 오버레이**: T0(Active-Standby) → T1 → Segment 2개, 물리 스위치 변경 없이 서브넷 추가 | `NSX`, `Geneve`, `Tier-0/1` |
| **배포 표준화** | VM을 매번 손으로 생성 | 템플릿 · 콘텐츠 라이브러리 · vApp → OVA, **PowerCLI · ovftool**로 반복 작업 스크립트화 | `PowerCLI`, `ovftool` |

<br>

## 🌐 3. 아키텍처

[![원박스 데이터센터 논리 구성도](./images/architecture.svg)](./images/architecture.svg)

### 계층별 구성

* **물리 네트워크:** Catalyst 3750G(L3)에 테넌트별 SVI(`60.60.11.254`, `60.60.12.254`), L2 액세스 스위치의 R630 연결 포트는 VLAN 61~64 trunk
* **물리 ESXi (Dell R630, ESXi 8.0 U3):** vmnic 하나에 vSwitch 하나씩
  * `vSwitch0` / vmnic0 — 물리 관리망, 공용 서비스
  * `VSS-11` / vmnic1 / VLAN 61 — Tenant B
  * `VSS-12` / vmnic2 / VLAN 62 — Tenant A
  * nested ESXi가 붙는 포트그룹은 무차별 모드 · MAC 변경 · 위조 전송을 모두 수락
* **Nested ESXi:** 2 vCPU · 32GB · 디스크 40GB + 10GB×3 · NIC 3 · 하드웨어 가상화(VT-x) 노출
* **공용 인프라:** Windows Server 2022 `DC.team6.com` — AD 통합 DNS(정방향 + 역방향 3개 영역), iSCSI VHDX 19GB×4를 테넌트별 대상으로 분리
* **Tenant A 내부:** vCenter(VCHA) → 클러스터 2호스트 → VDS → iSCSI 데이터스토어 클러스터 · vSAN ESA → NSX T0/T1/Segment

### IP 계획

| 구역 | 대역 | 게이트웨이 | 주요 주소 |
| :--- | :--- | :--- | :--- |
| 물리 관리 | 192.168.2.0/24 | .253 | R630 `.77`, DC `.103` |
| Tenant B | 60.60.11.0/24 (VLAN 61) | .254 | esx01 `.1`, esx02 `.2`, vCenter `.3` |
| Tenant A | 60.60.12.0/24 (VLAN 62) | .254 | esx01 `.1`, esx02 `.2`, vCenter `.3`, T0 업링크 `.17/.18`, Edge `.21/.22` |
| NSX 오버레이 | 10.10.10.0/24, 20.20.20.0/24 | T1-LMS | Seg-00, Seg-20 |

<br>

## 🛠️ 4. 구축 단계

| 단계 | 내용 |
| :--- | :--- |
| **1. 물리 · 테넌트 분리** | 호환성 확인(VCSA 8.0.3 ↔ ESXi 8.0 U3, R630 HCL), vSwitch 4개, VLAN trunk, 테넌트별 포트그룹 |
| **2. 공용 서비스** | Windows Server 2022에 AD DS · DNS · iSCSI Target 구성, 테넌트별 레코드와 iSCSI 대상 |
| **3. Nested ESXi** | 테넌트당 2대, 내부 vSwitch(업링크 vmnic1) · 포트그룹 · 10GB 데이터스토어 3개 · yVM 2대씩, VM 간 ping |
| **4. 중앙 관리** | vCenter 설치, 클러스터(DRS 부분 자동화 · HA 해제), 관리 네트워크 롤백 테스트와 에러 로그 확인 |
| **5. 분산 네트워크** | VDS(업링크 2, dPG 2)로 yVM 이전, VM 간 통신 확인 |
| **6. 운영 기능** | 템플릿 · 스냅샷 · 로컬 콘텐츠 라이브러리 · vMotion |
| **7. 스토리지** | iSCSI 2개 연결 → 데이터스토어 클러스터(SDRS 완전 자동) → 유지보수 모드로 자동 이동 검증, vSAN ESA |
| **8. 이식성** | yVM 3대를 vApp으로 묶어 OVA로 내보내고 VMware Workstation에 설치 |
| **9. 고가용성** | vCenter HA(VCHA) 구성 |
| **10. SDN** | NSX Manager 배포 → 계산 관리자 등록 → 호스트를 Transport Node로 전환 → Edge · T0 · T1 · Segment 생성 후 VM 연결 |

<br>

## 🔥 5. 트러블슈팅

| 문제 | 원인 | 해결 |
| :--- | :--- | :--- |
| NSX Edge 배포가 OVF 검증 단계에서 실패 | NSX 4.1.0에 포함된 Edge OVF 서명 인증서 만료 | NSX Manager에서 OVF 검증 플래그 조정으로 우회 (Broadcom KB 424034) |
| Edge VM 전원이 켜지지 않음 | 메모리 예약 부족, 10GB 데이터스토어에 스왑 공간 부족 | 메모리 예약 해제, 클러스터 스왑 위치를 호스트 지정 데이터스토어로 바꾸고 iSCSI 데이터스토어 지정 |
| nested 호스트에 NSX Manager 배포 후 전원 켜기 실패 | nested VM에 하드웨어 가상화 미노출, NSX Small 요구 메모리(16GB) 부족 | `NestedHVEnabled` 설정, Manager는 물리 ESXi에 배포 |
| ovftool 로그인 반복 실패 | 대상 URL의 비밀번호 특수문자 `!`가 그대로 들어감 | URL 인코딩(`%21`)으로 해결 |
| ovftool로 ESXi에 직접 배포하면 IP 설정이 안 들어감 | vCenter 없이 배포하면 OVF 속성이 VM에 전달되지 않음 | `--X:injectOvfEnv` 옵션 추가 |
| 설치 전 호환성 확인 | Dell R630이 ESXi 8.0 공식 인증 목록에 없음 | 실습용으로 진행하되, 호환성 확인 화면을 근거로 남김 |

<br>

## 📂 6. 문서

| 문서 | 내용 |
| :--- | :--- |
| [docs/environment.md](docs/environment.md) | 물리 서버 · 스위치 · vSwitch · 공용 서버 · nested ESXi 상세 구성 |
| [docs/commands.md](docs/commands.md) | PowerCLI · ovftool · vcsa-deploy · NSX REST API 명령 모음 |
| [docs/build-log.md](docs/build-log.md) | NSX 최종 상태와 정리 항목 |

> 실습망 내부 사설 주소만 담았고, 비밀번호는 모두 `<…_PASSWORD>` 자리표시자로 바꿨습니다.
