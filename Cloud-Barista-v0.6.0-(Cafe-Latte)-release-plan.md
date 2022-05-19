
### ■ Cloud-Barista v0.6.0 (Cafe Latte) 릴리스 추진 계획

- 릴리스 리드 : 서지훈(주), TBD(부)
- 릴리스 목표일 : 2022/07/07 (목) 오후 3시

- 릴리스 대상 FW
  - CB-Spider, CB-Tumblebug, CB-MCKS, CB-Dragonfly, cb-webtool, cb-operator, cb-log, cb-store
  - 참고: CB-Larva(cb-cladnet), CB-Ladybug 은 현재 PoC 단계로 정식 릴리스에 포함하지는 않고,  Readme에 링크를 제공하여 PoC 코드로써 활용 및 기여할 수 있도록 가이드

### ■ [~07/07(목) 오전 11시] 프레임워크(저장소)별 Pre-Release 준비 

- 릴리스 포함 기능 및 테스트 범위
  - 시스템 및 기능 안정화 측면에서만 개선 (행사에 포함된 내용 이외에 신규 기능 개발 없음)
  - 기능 시험 대상 클라우드 
    - CSP Group 1: AWS, GCP, Azure, Alibaba
    - CSP Group 2: Tencent, IBM-VPC
    - CSP Group 3: Cloudit, OpenStack
    - CSP Group 4: NCP-VPC, NHNCLOUD (VPC 관련 제약 있음), NCP (SG 관련 제약 있음)

- 통합 및 테스트 일정 (FW별 단계별 작업)

  | 마감 일정   | 06/28(화)   | 06/30(목)      | 07/05(화)      | 07/07(목)<br>오전 11시 | 07/07(목)<br>정오 |
  | -------- | --------- | ------------ | ------------ | ----------------- | ------------- |
  | 대상 저장소  | CB-Spider | CB-Tumblebug | CB-MCKS        | cb-webtool        | cb-operator   |
  | 대상 저장소  |  cb-log   |              | CB-Dragonfly   |         |                   |
  | 대상 저장소  |  cb-store |           |              |              |                   |

  @ FW별 통합 테스트가 빨리 처리가 되는 경우, 일정을 조금씩 조정  
  @ 일정에 영향을 주는 문제 발생시, sig-release 채널에 공지

- 문서화 (FW에서 각자 작업하여 Pre-release에 포함. 통합 시험에 독립적으로 선행 작업 필요)
  - API 문서 업데이트
  - Readme 업데이트
  - ChangeLog 작성 
    (스타일 참고: https://github.com/cloud-barista/cb-tumblebug/blob/master/CHANGELOG.md)

- Pre-release 생성 (Tag: v0.5.XX)
    (스타일 참고: https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.5.4)
  - 작업 완료 시, Cloud-Barista Slack의 sig-release 채널에 공지


### ■ [~07/07(목) 오후 2시] 개별 FW 릴리스, 통합 소스 구성 및 업로드

- 개별 FW 릴리스 (v0.6.0)
- cloud-barista/cloud-barista 저장소 소스 업데이트
- cloud-barista/cloud-barista 저장소 Readme 및 사용 방법 업데이트 

### ■ [~07/07(목) 오후 3시] 통합 소스 릴리스 생성

- cloud-barista/cloud-barista 릴리스 생성 (v0.6.0)
- 릴리스 관련 문서 업데이트
