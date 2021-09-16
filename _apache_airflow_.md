### install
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
 > airflow.cfg config 변경해주기 

### 변경해주고 다시 airflow db int 수행 시 발생하는 에러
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
