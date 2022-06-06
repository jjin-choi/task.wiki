Welcome to the task wiki!


1. 인력 감축 효과

감축되는 인력: 7명 (과제당 1명 * 과제수 ) -> 

DVR 시스템 이슈 발생시 대응 인력 0.5명 (DVR 시스템 개발 완료 가정)

기존: 과제당 1명이 전담하여 central regression을 진행.

central regression 1회가 100% close될때까지 2달정도 전담하여 진행

DVR: 과제별 전담인력 없이 DVR 시스템에서 개별 사용자들의 요청을 자동으로 처리하여 db update & job rerun을 수행함

현재 7개 과제 진행중이므로, 7명(과제별 1명씩 7명) -> 1명(DVR maintenance 인력)





2. 검증 Quality 향상

과제 중간에 변경된 RTL로 인한 bug 발견 가능 시점: MTO 1개월 전 -> MTO 3개월 전

기존: 기존에는 전담인력을 따로 두지 못하고 잠시 1~2개월 central regression을 수행해야 해서 

과제당 central regression을 마지막에 1회정도 수행하고, 그 이전에는 local regression으로 대응. 

local regression의 특성상 개인 업무가 바빠서 수행을 못하는 인력이 있을 수 밖에 없었고, 

이로 인해 MTO에 임박하여 central regression에서 bug이 발견되는 경우가 발생할 수 밖에 없는 구조였음.

DVR: 전담인력이 필요치 않아 ML3에 initial run,ML4 기간동안 과제당 3~4번 central regression을 수행하여 

조기에 regression으로 검출 가능한 bug을 검출할 수 있는 구조임. 여러번 수행하므로 과제 중간에 RTL 변경으로 인해 발생한 bug도 시스템에 의해 검출됨.





3. 검증 효율성 향상

debug 시간 감축: 1인당 하루 20분 save 했다고 하면, 개인별 업무효율 4% 향상.

기존: central regression 담당자가 수기로 pass/fail report를 생성하여 발송. 

pass/fail report상의 testcase ID를 가지고 개별적으로 bug을 하나하나 확인해야 했음. 

DVR: 자동 reporting system으로 시스템이 인별/프로젝트별로 자동으로 pass/fail report를 발송. 

시스템에서 first failure별로 분류하여 유사한 failure를 일괄적으로 재수행 편리.







(2021)

uvma , dvcc

log data 분석을 통해 regression / license 효율화 

failure prediction 시나리오 개발, 시스템 효율화 (admin 기능) 개발



------------

(2020)

AntsDVA - SoC (Regression) 시나리오 개발 및 보완

1. Initial regression 을 위한 w/s 생성 및 compile & regression 수행

- de 별 compile & run 이 수행되도록 시나리오 보완하여 효율적 regression 수행

- mconf file 생성 및 vsif 파일 자동 생성 로직 구현

- Perforce view 와 depot 구조를 파악하여 w/s 생성 시 Perforce 부하 감소, sync 시간 단축, storage 사용량 감소



2. Rerun / newrun 을 위한 sanity check 및 simulation, regression

- de 별 결과가 최종 regression 수행에 반영되도록 수정

- compile 결과 DB 화

- vManager tool ID 와 DVA job ID 연동

- rerun / newrun 중 발생하는 interface Error 를 DB화 하여 user 에게 제공

3. Admin user 을 위한 시나리오 개발

- label 중에 추가되는 user 들을 위한 w/s create 시나리오 개발

- 전체 w/s 에 sync 할 수 있는 admin sync 개발

- golden label 만들 수 있는 시나리오 개발



AntsDVA - SoC (Job Control) 시나리오 개발

1. DVA Job Control 을 위한 Flush 기능 구현

- 해당 job 뿐만 아니라 파생된 sub job 의 process 정리

- DVA job 내에서 수행된 vManager job 정리

- 최종 DVA job status 업데이트

2. DVA 개발자를 위한 utility 개발

- .rpt 파일 정리

- DVA job id 로 process 정리

- user 혹은 w/s 입력 시 관련된 job의 status, log 를 정리



기술 습득 및 세미나 / 프로그래밍 능력 향상을 위한 교육 수강

1. DAC 논문 리뷰

- Machine Learning Guided Stimulus Generation for Functional Verification 논문 리뷰 및 발표

2. DVA 용 시나리오 Python 개발

- 기존 step 뿐만 아니라 새로 추가되는 step 및 script Python 이용하여 개발

3. 자료 구조 및 프로그래밍 수업 후 세미나 진행 (6주간 매일 20분씩 진행)

4. Python 중급 수업, Python ML 수업 후 과제 적용

5. Data Scientist 온라인 수업 수강 및 Im 취득 및 Ad 준비 중

6. SW Certi Pro 취득을 위해 수업 수강 (온라인 수업)



AntsDVA - SoC (Enhancement ) 시나리오 개발

1. vManager status 동기화

- running / waiting 으로 남아있는 job 들 중

.log file 이 24시간동안 변경되지 않을 경우

.simulation 이 끝났으나 vManager 나 DB 가 업데이트 되지 않은 경우

.여러 이유로 directory 가 생성되지 않을 경우

에 대해서 vManager 와 DB status 를 에러 원인에 맞게 업데이트

2. Save & Restore 적용

- Save & Restore 파일럿 적용 (S5EP150)

- initial regression 시 de 별 SnR 적용될 수 있도록 인터페이스 추가

- Rerun 시 단계별 (Save 부터 / Retest 만) 로 수행될 수 있도록 논의 후 적용

3. Coverage merge 적용

- 기존 label 에서의 .ucd 파일과 해당 label 에서의 결과가 매일 업데이트

- Total summary 와 Block 별 coverage 결과 DB화

4. Error pattern 추출 및 vector 화

- Error log 에서 유의미한 pattern 추출하여 testcase 별 DB화

- Error pattern 벡터화하여 testcase (macro) 혹은 file difference 와 상관관계



------------

(2019) 



[WARP] 진행

- weight bypass / warping mode 추가

- yuv format 에 맞춰 spec 변경

- boundary expansion weight

- 16:9 image size test



[GDC]  과제 진행

-  WDMA/RDMA 추가

- WDMA/RDMA 추가

- Calibration tool 대응





[Design Data Analytics System]

- Debugging Information System

. rtl information version level information

. coverage data gathering and managing system





[AntsDVA V2.0]

- Regression Automation System . golden labeling management (ci:sanity test, deploy automation) . 

Project/User management(authority , job, assignee, result summary, etc..) . full regression automation in batch type . Scenario/Steps setup and operating the scenario service

- SLR (System Local Regression for User)

. new label regression (passed test cases)

. rerun & new run automatic test service

. de compile & rom compile service for each test cases

. User application (GUI/CLI)

- SCR (System Central Regression for project champion)

. new label regression (all test cases)

. de compile & rom compile service for each test cases

. User application (GUI/CLI)























