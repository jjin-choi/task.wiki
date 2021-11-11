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
#### Binding
 - Exchange 에게 메시지를 라우팅 할 규칙을 지정하는 행위.
 - 특정 조건에 맞는 메시지를 특정 Queue에 전송하도록 설정하는데, 해당 Exchange 타입에 맞게 설정되어야 한다.  
#### Consumer
 - 메시지를 수신하는 주체. Queue 에 직접 접근해서 메시지를 가져옴.

[!img] https://blog.dudaji.com/assets/rabbitmq/MessageFlow.png

