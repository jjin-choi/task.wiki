## Architecture Overview

 + ※ scale out : 접속된 서버의 대수를 늘려 처리 능력을 향상시키는 것으로 수평 스케일.     
   - <img src="http://idchowto.com/wp-content/uploads/2016/09/Drawing1.jpg" width="700">

 + ※ SPOF (Single Point of Failure) : 단일 고장점. 어떤 시스템에서 하나의 구성 요소가 동작하지 않으면 시스템 전체가 중단되는 요소    
   - <img src="https://upload.wikimedia.org/wikipedia/commons/8/83/Single_Point_of_Failure.png" width="700"> 





### Apache airflow 장점
 + python 기반으로 데이터 분석에 용이함
 + 콘솔이 따로 존재하여 task 관리를 서버에 들어가 하지 않아도 되고, 작업 별 시간이 나와 bottleneck 찾을 때에도 유용
   - https://zzsza.github.io/data/2018/01/04/airflow-1/


### Airflow Executor 종류
 + https://yahwang.github.io/posts/airflow
 + Sequential Executor : task 순차 처리 / SQLite3 을 backend 로 설정 / TEST 로 사용 권장 
 + Local Executor : task 병렬 처리 가능 / MySQL 이나 PostgreSQL 을 backend 로 설정 / task 마다 subprocess 생성 
 + Celery Executor : task 를 여러 서버 (node) 에 분산 처리 가능 (cluster) / Celery backend (Redis, RabbitMQ) 설정 필요
   - Celery는 Python으로 작성된 비동기 작업 큐(Asynchronous task queue/job queue). 작업(Task)를 브로커(Broker, 스포카 서버는 Redis를 사용)를 통해 전달하면 하나 이상의 워커(Worker)가 이를 처리하는 구조
   - Airflow 도입기 : https://www.bucketplace.co.kr/post/2021-04-13-%EB%B2%84%ED%82%B7%ED%94%8C%EB%A0%88%EC%9D%B4%EC%8A%A4-airflow-%EB%8F%84%EC%9E%85%EA%B8%B0/
   - Worker 수를 스케일아웃 할 수 있다는 장점이 있지만, 메시지 브로커를 따로 관리해야하고 워커 프로세스에 대한 모니터링도 필요하다는 단점이 있습니다.

 + Dask Executor : Celery 와 같은 역할이지만 Dask 로 처리
 + Kubernetes Executor : Kubernetes 로 cluster 자원을 효율적으로 관리 가능  


### Kubernetes
 + kubernetes ? 컨테이너화된 워크로드와 서비스를 관리하기 위한 이식성 있고, 확장 가능한 오픈소스 플랫폼


### install
 + airflow.cfg 변경하기 

```
# [21.09.15] modified by jjin.choi
# default_timezone = utc
default_timezone = Asia/Seoul 

# [21.09.15] modified by jjin.choi
# executor = SequentialExecutor
executor = CeleryExecutor 

# [21.09.15] modified by jjin.choi
# sql_alchemy_conn = sqlite:////user/athome/utils/airflow/airflow.db
sql_alchemy_conn = postgresql+psycopg2://airflow:at1234!@10.230.74.125:5432/airflow

# [21.09.15] modified by jjin.choi
# load_examples = True 
load_examples = False 

# [21.09.15] modified by jjin.choi
# Path to the folder containing Airflow plugins
plugins_folder = /user/athome/utils/airflow/plugins

# [21.09.15] modified by jjin.choi
base_log_folder = /user/atlog/airflow/logs

# [21.09.15] modified by jjin.choi
# full path of dag_processor_manager logfile
dag_processor_manager_log_location = /user/athome/utils/airflow/logs/dag_processor_manager/dag_processor_manager.log

# [21.09.15] modified by jjin.choi
#base_url = localhost:8080
base_url = http://10.230.74.24:5432

# [21.09.15] modified by jjin.choi
# default_ui_timezone = UTC
default_ui_timezone = KST 

# The ip specified when starting the web server

# [21.09.15] modified by jjin.choi
#web_server_host = 0.0.0.0
web_server_host = 10.230.74.24

# The port on which to run the web server

# [21.09.15] modified by jjin.choi
#web_server_port = 5432
web_server_port = 5432


# [21.09.15] modified by jjin.choi
# worker_refresh_interval = 6000
worker_refresh_interval = 30


# Log files for the gunicorn webserver. '-' means log to stderr.

# [21.09.15] modified by jjin.choi
access_logfile = /user/atlog/airflow/logs/gunicorn.log 

# Log files for the gunicorn webserver. '-' means log to stderr.

# [21.09.15] modified by jjin.choi
error_logfile = /user/atlog/airflow/logs/gunicorn.err 

# [21.09.15] modified by jjin.choi
# result_backend = db+postgresql://postgres:airflow@postgres/airflow
result_backend = db+postgresql://airflow:at1234!@10.230.74.125:5432/airflow

# [21.09.15] modified by jjin.choi
# child_process_log_directory = /user/athome/utils/airflow/logs/scheduler
child_process_log_directory = /user/atlog/airflow/logs/scheduler 

# [21.09.15] modified by jjin.choi
# catchup_by_default = True
catchup_by_default = False 



```


 + airflow db init
 + airflow webserver --port 8080

