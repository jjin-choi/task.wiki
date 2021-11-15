###


### Beats (Filebeat)
 - filebeat 구성요소
   + Input: 설정 파일에서 harvester 에 대한 입력 소스를 정한다. 
   + Harvester: 입력에 명시된 파일을 직접 수집하는 주체. 파일은 하나의 harvester를 가지며, harvester는 파일을 한 줄씩 읽고 내보내는 역할. (+ 파일 열고 닫는 역할)
   + Spooler: harvester가 수집한 이벤트를 elasticsearch 나 Logstash 같은 장소로 전달. 

 - filebeat 실행
   + filebeat.yml 설정파일 변경
