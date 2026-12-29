# 환경 상세 구성

> 비밀번호는 `<…_PASSWORD>` 자리표시자로 바꿨습니다.

## 1. 물리 서버

| 항목 | 내용 |
| :--- | :--- |
| 모델 | Dell PowerEdge R630 |
| 하이퍼바이저 | VMware ESXi 8.0 U3 (`192.168.2.77`) |
| 원격 관리 | iDRAC 8 |
| 설치 ISO | VMware-VCSA-all-8.0.3-24022515 / VMware-VMvisor-Installer-8.0U3-24022510 / Windows Server 2022 평가판 |
| 호환성 | R630은 ESXi 8.0 공식 인증 목록에 없음 (Dell의 8.0 인증 모델은 R640부터) → 실습 환경으로만 사용 |

### vSwitch

| VSS | vmnic | 포트그룹 | VLAN | 용도 |
| :--- | :--- | :--- | :---: | :--- |
| vSwitch0 | vmnic0 | VM Network, Management Network | 0 | 물리 관리망, 공용 서비스 |
| VSS-11 | vmnic1 | esxPG_B_01 ~ 03 | 61 | Tenant B |
| VSS-12 | vmnic2 | esxPG_LMS_01 ~ 03 | 62 | Tenant A |
| (예비) | vmnic3 | - | - | - |

- `esxPG_*` 보안 정책: 무차별 모드 · MAC 주소 변경 · 위조 전송 모두 **수락** (nested ESXi 안의 VM MAC이 바깥 vSwitch를 통과해야 하기 때문)

## 2. 물리 네트워크

| 장비 | 역할 | 주요 설정 |
| :--- | :--- | :--- |
| Catalyst 3750G (L3) | 실습망 게이트웨이, 테넌트 라우팅 | `Vlan1 192.168.2.253`, `Vlan61 60.60.11.254`, `Vlan62 60.60.12.254`, `ip routing`, 하단 스위치와 trunk |
| L2 액세스 스위치 | R630 연결 | VLAN 61~64, R630 vmnic 포트 trunk |

PC에서 테넌트 대역으로 가는 경로:
```
route -p add 60.60.11.0 mask 255.255.255.0 192.168.2.253
route -p add 60.60.12.0 mask 255.255.255.0 192.168.2.253
```

## 3. 공용 인프라 — Windows Server 2022

| 항목 | 내용 |
| :--- | :--- |
| 이름 / IP | `DC.team6.com` / `192.168.2.103` (GW .253, DNS 127.0.0.1) |
| 역할 | AD DS(도메인 `team6.com`), AD 통합 DNS, iSCSI Target Server |
| 역방향 영역 | 192.168.2 / 60.60.11 / 60.60.12 |
| 원격 구성 | PC에서 WinRM(`Invoke-Command`)으로 구성 |
| 디스크 | OS 300GB + 20GB × 4 (E: ~ H:) → iSCSI VHDX 19GB × 4 |

### iSCSI 대상

| 대상 | IQN | 가상 디스크 |
| :--- | :--- | :--- |
| Tenant A (`ms`) | iqn.1991-05.com.microsoft:dc-ms-target | ms-iscsi1, ms-iscsi2 |
| Tenant B | (Tenant B 전용 대상) | 가상 디스크 2개 |

- ESXi에서는 **정적 검색**으로 자기 테넌트 대상만 추가 → 다른 테넌트 디스크가 보이지 않게 함

### DNS 레코드

| FQDN | IP |
| :--- | :--- |
| esx01.ms.team6.com / esx02.ms.team6.com / vcenter.ms.team6.com | 60.60.12.1 / .2 / .3 |
| Tenant B esx01 / esx02 / vcenter | 60.60.11.1 / .2 / .3 |

## 4. Nested ESXi

| 항목 | 내용 |
| :--- | :--- |
| 이름 | ESX-LMS-01, ESX-LMS-02 (Tenant A) / Tenant B 2대 |
| 사양 | 2 vCPU · 32GB · 디스크 40GB + 10GB × 3 · NIC 3개 (`esxPG_*_01 ~ 03`) |
| 버전 | ESXi 8.0.3 |
| 필수 설정 | 하드웨어 가상화 노출 (`NestedHVEnabled = true`) |
| 관리망 | vmnic0, 포트그룹 VLAN은 비움 (바깥 물리 포트그룹이 VLAN 태깅), GW 60.60.x.254, DNS 192.168.2.103 |
| 내부 vSwitch | 업링크 vmnic1, 포트그룹 PG-LMS_01 / PG-LMS_02 (보안 정책 모두 수락) |

## 5. NSX (Tenant A)

| 구성요소 | 값 |
| :--- | :--- |
| NSX Manager | 4.1.0 · Small |
| 계산 관리자 | vcenter.ms.team6.com |
| Transport Node | esx01, esx02 (VDS 기반) |
| Edge | edge-01 `60.60.12.21`, edge-02 `60.60.12.22` → Edge 클러스터 `EC-LMS` |
| Tier-0 | `T0-LMS` Active-Standby, 업링크 `60.60.12.17` / `.18`, 기본 경로 `0.0.0.0/0 → 60.60.12.254` |
| Tier-1 | `T1-LMS` |
| Segment | `Seg-00` 10.10.10.0/24 (yVM-esx01-1, yVM-esx01-2), `Seg-20` 20.20.20.0/24 (yVM-esx02-2) |
