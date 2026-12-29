# 구축 기록

## NSX 최종 상태

- 토폴로지: `T0-LMS`(Active-Standby) ─ `T1-LMS` ─ `Seg-00`, `Seg-20`
- VM 연결: Seg-00 = yVM-esx01-1, yVM-esx01-2 / Seg-20 = yVM-esx02-2 (esx02로 이동)
- yVM-esx02-1은 VDS 포트그룹 `dPG-LMS_01`에 남겨 VDS 경로와 오버레이 경로를 비교할 수 있게 함
- yVM은 Tiny Core 기반이라 게스트 안에서 IP를 설정하지 않았고, 연결 상태는 NSX 토폴로지와 세그먼트 포트로 확인

## Edge 배포 과정

1. **OVF 검증 실패** — NSX 4.1.0에 들어 있는 Edge OVF의 서명 인증서가 만료됨
   → NSX Manager에서 OVF 검증 플래그를 바꿔 우회 (Broadcom KB 424034)
2. **전원 켜기 실패 (메모리)** — Edge의 메모리 예약을 호스트가 감당하지 못함 → 예약 0
3. **전원 켜기 실패 (스왑)** — 10GB 로컬 데이터스토어에 VM 스왑 파일이 들어가지 않음
   → 클러스터 스왑 위치를 "호스트가 지정한 데이터스토어"로 바꾸고, esx01/02의 스왑 데이터스토어를 `iSCSI-LMS-02`로 지정
4. 재배포 후 edge-01 / edge-02 전원 켜짐 → Edge 클러스터 `EC-LMS` → T0 업링크 · 기본 경로 구성

## 운영 후 정리 항목

- [ ] 물리 호스트 vmk0의 vSAN 트래픽 태그가 켜져 있는지 확인하고 끄기
- [ ] VCHA Passive / Witness VM이 놓인 데이터스토어 위치 정리
- [ ] `iSCSI-LMS-01` 유지보수 모드 해제 (Storage DRS 검증 후 그대로 둠)
