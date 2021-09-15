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

