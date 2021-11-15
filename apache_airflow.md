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



### Useful pages
 + Airflow 기본 정보 (상시 업데이트) : https://yahwang.github.io/posts/airflow
 + dag 실행시 arguments를 전달하여 실행하는 방법 : https://louisdev.tistory.com/28


### DAGs
 + DAGs/task 수행 기록에서 검은 보더로 표현된 것은 스케줄링 된 작업. 일반 표시는 매뉴얼 트리거 작업. 
 + task 구성학
```python
# 순차처리
t1 >> t2 >> t3

# 분기
t1 >> [t2, t3]

# 서로 다른 2개 task (t1, t4) 에서 각각 [t2, t3] 분기
t1 >> [t2, t3] << t4

# t1 에서 시작해서 t2, t3 분기 처리 후 t4
t1 >> [t2, t3] >> t4

# 2개 줄기가 t4 에서 합쳐짐
t1 >> t2 >> t4
t3 >> t4 
```



### Xcoms 사용법

```python

def push_by_xcom(**xcom):
    # xcom keys : task_instance or ti

    xcom['task_instance'].xcom_push(key='PUSHTEST', value='Hello world') 
    return 'My name is Jin'


def pull_by_xcom(**xcom):

    value = xcom['task_instance'].xcom_pull(task_ids='pushed')
    value2 = xcom['task_instance'].xcom_pull(key='PUSHTEST')

    print ('TEST1: ', value) #My name is Jin
    print ('TEST2: ', value2) #Hello world


with DAG(
    'Clustering',
    default_args=default_args,
    description='Clustering Testcases',
    schedule_interval=timedelta(days=1),
    start_date=days_ago(2),
    tags=['cluster', 'tcp', 'etl'],
) as dag:
    
    t0 = PythonOperator(task_id='config_test', 
                        python_callable=parse_job_args_fn, 
                        provide_context=True,
                        dag=dag)

    t1 = BashOperator(task_id='collect_log_files', 
                        bash_command='sleep 1')

    pushed = PythonOperator(task_id='pushed', 
                            python_callable=push_by_xcom) 

    pulled = PythonOperator(task_id='pulled', 
                          python_callable=pull_by_xcom) 
```

### Variable 사용법

```python
def parse_var(**kwargs):
    print ('TEST1 :', type(Variable.get('IPR_P4')))
    # <class 'str'>

    print ('TEST2 : ', type(Variable.get('IPR_P4', deserialize_json=True)))
    # <class 'dict'>
    return Variable.get('IPR_P4')

```
 
### parameter 튜닝
 - https://jybaek.tistory.com/923