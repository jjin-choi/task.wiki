### 유용한 페이지들
 - https://sparkbyexamples.com/pyspark/pyspark-map-transformation/
 - 

### Text File 읽기 
 - RDD vs Dataset ? 
   + https://eyeballs.tistory.com/163
 
 - 특정 path 의 파일 정보 읽어오는 방법

```python
# for pyspark
from pyspark.sql import SQLContext, SparkSession
from pyspark.sql.functions import input_file_name

# pyspark session 
spark = SparkSession.builder.master('spark://pivy1207.seccae.com:7077')\
                        .appName("log_parser")\
                        .getOrCreate()

df = spark.read.text(['/user/antste/user/jjin.choi/python/lib/*']).select(input_file_name(), "value")
df = df.withColumnRenamed('input_file_name()', 'filename')
df.show()
```

### pyspark DataFrame 
 - rename column 
 - sql 을 사용하기 위해 temp table 로 등록

```python
# rename column
df = df.withColumnRenamed('input_file_name()', 'filename')

# register temp table
df.registerTempTable("library")

# sql example
spark.sql("select value from library where input_file_name() like '%setter%'").collect()
```