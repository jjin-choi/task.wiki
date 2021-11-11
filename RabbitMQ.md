###

### § Core concept
#### Producer
 - 메시지를 생성하고 발송하는 주체
 - 메시지는 Queue 에 저장되는데, 이 Queue 에 직접 접근하는 게 아니라 항상 Exchange 를 통해서 접근. 
#### Queue
 - Producer 들이 발송한 메시지들이 Consumer 가 소비하기 전까지 보관되는 장소. 
#### Exchange
 - Producer 들에게서 전달받은 메시지들을 어떤 Queue 들에게 발송할지를 결정하는 객체. 
 - 4가지 타입이 있으며 일종의 라우터 개념. 
   + Direct: Routing key 가 정확히 일치하는 Queue 에 메시지 전송 (Unicast)
     * 하나의 큐에 여러 개의 라우팅 키를 지정할 수 있음.
   + Topic: Routing key 패턴이 일치하는 Queue 에 메시지 전송 (Multicast)
   + Headers: [key:value] 로 이루어진 header 값을 기준으로 일치하는 Queue 에 메시지 전송 (Multicast)
   + Fanout: 해당 Exchange 에 등록된 모든 Queue 에 메시지 전송 (Broadcast)

#### Binding
 - Exchange 에게 메시지를 라우팅 할 규칙을 지정하는 행위.
 - 특정 조건에 맞는 메시지를 특정 Queue에 전송하도록 설정하는데, 해당 Exchange 타입에 맞게 설정되어야 한다.  
#### Consumer
 - 메시지를 수신하는 주체. Queue 에 직접 접근해서 메시지를 가져옴.
 - <img src="https://blog.dudaji.com/assets/rabbitmq/MessageFlow.png" width="500">
 - Reference: https://blog.dudaji.com/general/2020/05/25/rabbitmq.html

### Command 

/> source /user/athome/env.csh

```sh
setenv RABBITMQ_HOME    /user/athome/utils/rabbitmq
setenv ERL_HOME         /user/athome/utils/otp_src_23.1
setenv PATH $RABBITMQ_HOME/sbin:$ERL_HOME/bin:$PATH
```

```sh
/> rabbit-server

  ##  ##      RabbitMQ 3.8.9
  ##  ##   
  ##########  Copyright (c) 2007-2020 VMware, Inc. or its affiliates. 
  ######  ## 
  ##########  Licensed under the MPL 2.0. Website: https://rabbitmq.com

  Doc guides: https://rabbitmq.com/documentation.html  
  Support:    https://rabbitmq.com/contact.html  
  Tutorials:  https://rabbitmq.com/getstarted.html 
  Monitoring: https://rabbitmq.com/monitoring.html


  Logs: /user/athome/utils/rabbitmq/var/log/rabbitmq/rabbit@vwpl316ev01.log   
        /user/athome/utils/rabbitmq/var/log/rabbitmq/rabbit@vwpl316ev01_upgrade.log

  
  Config file(s): (none)
  Starting broker... completed with 3 plugins.

 
/> rabbitmqctl add_user airflow airflow
# (add_user [USER_NAME] [PASSWORD])
# Adding user "airflow" ...


/> rabbitmqctl change_password airflow at1234!
# Changing password for user "airflow" ...

 
/> rabbitmqctl add_vhost airflow
# Adding vhost "airflow" ...

 
/> rabbitmqctl set_user_tags airflow airflow_athome
# Setting tags for user "airflow" to [airflow_athome] ...

 
/> rabbitmqctl set_permissions -p airflow airflow ".*" ".*" ".*"
# Setting permissions for user "airflow" in vhost "airflow" ...
 

/> rabbitmqctl set_user_tags airflow administrator 
# Setting tags for user "airflow" to [administrator] ...
```