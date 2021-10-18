### install
 - 참고 : https://austcoconut.tistory.com/entry/%EB%AC%B4%EC%9E%91%EC%A0%95-%EB%94%B0%EB%9D%BC%ED%95%98%EA%B8%B0-LinuxUbuntu-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-Airflow-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0

 > https://pypi.org/project/apache-airflow 
 > 위 페이지에서 tar 파일 다운로드 
 > 압축 풀고 install 

### requirements
 > 필요한 module 이 없을 경우 아래와 같은 에러가 발생하므로 (httpx pypi 로 검색하여 install) 
 ex) pkg_resources.DistributionNotFound: The 'httpx' distribution was not found and is required by apache-airflow
 > setenv AIRFLOW_HOME "설정하고자 하는 디렉토리"
 > airflow db init

 + ※ kubernetes 지원되지 않아서 아래와 같은 warning 발생
   - WARNI [unusual_prefix_c3f257d70d30b00c30acc2c8b59339df1fa66249_example_kubernetes_executor_config] Could not import DAGs in example_kubernetes_executor_config.py: No module named 'kubernetes'
   - WARNI [unusual_prefix_c3f257d70d30b00c30acc2c8b59339df1fa66249_example_kubernetes_executor_config] Install kubernetes dependencies with: pip install apache-airflow['cncf.kubernetes']
 
 > cd "설정하고자 하는 디렉토리" 

### airflow.cfg 변경하기 

```
# [21.09.15] modified by jjin.choi
#cluster_address = 127.0.0.1:8786
cluster_address = 10.230.74.23:8786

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

### airflow db init 수행
> airflow db init

 + Fernet key
   - airflow.exceptions.AirflowException: Can't decrypt encrypted password for login=airflow, FERNET_KEY configuration is missing

```python
formation.
>>> from cryptography.fernet import Fernet
>>> k=Fernet.generate_key()
>>> print (k)
b'_7tkXp3RWKKQ-5q2CXl9EH-AmcrtIj5TCuYFmfW7Xx8='
```
 
 + Invalid toekn
   - cryptography.fernet.InvalidToken


### Webserver 
> airflow webserver -D (for Daemonize instead of running in the foreground) & 
 + firefox {host}:{port} 
   - -D option for daemonize instead of running in the foreground
   - log path: /user/athome/utils/airflow 
   - airflow-webserver.pid : 현재 수행중인 airflow webserver daemon process id
   - airflow-webserver.log : 현재 수행중인 airflow webserver daemon log file


### Scheduler
> airflow scheduler -D
 + webserver 가 띄워지고 나면 scheduler 를 수행하기 전에는 아래와 같이 warning 발생한다. 
   - The scheduler does not appear to be running. The DAGs list may not update, and new tasks will not be scheduled.
 + https://github.com/puckel/docker-airflow/commit/d4636f9fde903dbd706fef98592bfb17ad8f9a7f
   - I've fixed the problem in branch v1.8.0 (commit d4636f9). 
   - Airflow try to fetch logs on port tcp/8793 which is created by airflow worker. 
   - If using LocalExecutor, the sheduler and the webserver must be on the same host.

### Config
 + https://airflow.apache.org/docs/apache-airflow/1.10.14/configurations-ref.html#run-duration

### Worker monitoring 
 + Celery, Flower : https://insaid.medium.com/set-up-celery-flower-and-rabbitmq-for-airflow-1ed552fe131f
 

```shell
### version info
celery-4.4.7-py3.6.egg
flower-0.9.7-py3.6.egg

(airflow) jjin.choi:jjin.choi@vwpl316ev01:/user/athome/utils/airflow> airflow celery flower                                                         [2021-10-18 09:21:08,955] {command.py:137} INFO - Visit me at http://0.0.0.0:5555
[2021-10-18 09:21:08,977] {command.py:142} INFO - Broker: amqp://airflow:**@10.230.74.23:5672//
[2021-10-18 09:21:08,980] {command.py:145} INFO - Registered tasks: 
['airflow.executors.celery_executor.execute_command',
 'celery.accumulate',
 'celery.backend_cleanup',
 'celery.chain',
 'celery.chord',
 'celery.chord_unlock',
 'celery.chunks',
 'celery.group',
 'celery.map',
 'celery.starmap']
```


### broker
 - rabbitmq 설치 및 env 파일 생성

```shell
setenv AIRFLOW_HOME     /user/athome/utils/airflow
setenv RABBITMQ_HOME    /user/athome/utils/rabbitmq
setenv PATH $RABBITMQ_HOME/sbin:$ERL_HOME/bin:$PATH
 
/> source env.csh
```
   + https://docs.celeryproject.org/en/stable/getting-started/backends-and-brokers/rabbitmq.html#setting-up-rabbitmq

```linux

# server 먼저 띄우고 설정하기
rabbitmq-server &
rabbitmqctl add_user airflow airflow
# (add_user [USER_NAME] [PASSWORD])
# Adding user "airflow" ...

rabbitmqctl change_password airflow at1234!
# Changing password for user "airflow" ...

rabbitmqctl add_vhost airflow
# Adding vhost "airflow" ...

rabbitmqctl set_user_tags airflow airflow_athome
# Setting tags for user "airflow" to [airflow_athome] ...

rabbitmqctl set_permissions -p airflow airflow ".*" ".*" ".*"
# Setting permissions for user "airflow" in vhost "airflow" ...



# airflow.cfg file 
broker_url = pyamqp://airflow:airflow@vwpl316ev01:5672/
```

### worker


```shell
/>  airflow celery worker

 * Serving Flask app "airflow.utils.serve_logs" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
[2021-10-18 15:25:08,501] {_internal.py:113} INFO -  * Running on http://0.0.0.0:8789/ (Press CTRL+C to quit)
 
 -------------- celery@pivy1208 v4.4.7 (cliffs)
--- ***** ----- 
-- ******* ---- Linux-3.10.0-514.26.2.el7.x86_64-x86_64-with-redhat-7.3-Maipo 2021-10-18 15:25:08
- *** --- * --- 
- ** ---------- [config]
- ** ---------- .> app:         airflow.executors.celery_executor:0x7f756364fe50
- ** ---------- .> transport:   amqp://airflow:**@vwpl316ev01:5672/airflow
- ** ---------- .> results:     postgresql://airflow:**@10.230.74.125:5432/airflow
- *** --- * --- .> concurrency: 16 (prefork)
-- ******* ---- .> task events: OFF (enable -E to monitor tasks in this worker)
--- ***** ----- 
 -------------- [queues]
                .> default          exchange=default(direct) key=default
                

[tasks]
  . airflow.executors.celery_executor.execute_command

[2021-10-18 15:25:10,080: INFO/MainProcess] Connected to amqp://airflow:**@vwpl316ev01:5672/airflow
[2021-10-18 15:25:10,088: INFO/MainProcess] mingle: searching for neighbors
[2021-10-18 15:25:11,112: INFO/MainProcess] mingle: all alone
[2021-10-18 15:25:11,137: INFO/MainProcess] celery@pivy1208 ready.

```