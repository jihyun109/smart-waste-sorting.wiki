## 역할 분담

- ICT융합학과 202210641 김효민 - 서보모터 코드 작성
- ICT융합학과 202210645 조민기 - AI 모델 학습
- ICT융합학과 201910117 장지현 - Grafana 실습 및 대시보드 구성


# 서보모터 코드 작성
## 기획 이미지
> 202210641 김효민
    
![image](https://github.com/user-attachments/assets/112daf4f-197d-46ef-a52b-09645d3f99af)

2. 라즈베리파이에 넣을 코드

<pre>
<code>
import RPi.GPIO as GPIO
import time

#GPIO 핀 설정
SERVO1_PIN = 17 # 모터 1번 핀
SERVO2_PIN = 18 # 모터 2번 핀

#GPIO 초기화
GPIO.setmode(GPIO.BCM)
GPIO.setup(SERVO1_PIN,GPIO.OUT)
GPIO.setup(SERVO2_PIN,GPIO.OUT)

# 서보 모터 PWM 설정
servo1 = GPIO.PWM(SERVO1_PIN,50)
servo2 = GPIO.PWM(SERVO2_PIN,50)
servo1.start(0)
servo2.start(0)

def set_servo_angle(servo,angle):
# 서보 모터의 각도를 설정하는 함수
# 각도에 따라 Duty Cycle 계산
duty_cycle = 2 + (angle / 18)
servo.ChangeDutyCycle(duty_cycle)
time.sleep(0.5)
# 모터 움직임 멈춤
servo.ChangeDutyCycle(0)

def classify_waste(waste_type):
# 쓰레기 분류 함수
if waste_type == "paper":
print("종이 감지: 1번 모터 -45도 회전")
# -45도(상대적)
set_servo_angle(servo,45)

elif waste_type == "plastic":
print("플라스틱 감지: 1번 모터 45도 회전")
# 45도 (절대적)
set_servo_angle(servo1, 135)
print("2번 모터는 가만히 둠")

elif waste_type == "can":
print("캔 감지: 1번 모터 45도, 2번 모터 90도 회전")
# 45도(절대적)
set_servo_angle(servo1,135)
# 90도
set_servo_angle(servo2,90)

else:
print("알 수 없는 쓰레기 종류입니다.")

</pre>
</code>


3. 테스트 할 때 쓸 코드

<pre>
<code>

try:
while True:
waste_type = input ("쓰레기 종류 입력")
classify_waste(waste_type)

except KeyboardInterrupt:
print("종료합니다.")

finally:
servo1.stop()
servo2.stop()
GPIO.cleanup()

</pre>
</code>


수정한 그림
=============     
1.  그림     
![image](https://github.com/user-attachments/assets/e895cc5a-9248-4569-b2d0-3a093ef3c3e4)

2. 라즈베리파이에 넣을 코드

<pre>
<code>

import RPi.GPIO as GPIO
import time

# GPIO 핀 설정
# 모터 1번 핀
SERVO1_PIN = 17
# 모터 2번 핀
SERVO2_PIN = 18

#GPIO 초기화
GPIO.setmode(GPIO.BCM)
GPIO.setup(SERVO1_PIN, GPIO.OUT)
GPIO.setup(SERVO2_PIN, GPIO.OUT)

# 서보 모터 PWM 설정
servo1 = GPIO.PWM(SERVO1_PIN, 50)
servo2 = GPIO.PWM(SERVO2_PIN, 50)
servo1.start(0)
servo2.start(0)

def set_servo_angle(servo, angle):
# 서보 모터의 각조를 설정하는 함수
# 각도에 따라 Duty Cycle 계산
duty_cycle = 2 + (angle / 18)
time.sleep(0.5)
# 모터 움직임 멈춤
servo.ChangeDutyCycle(0)

def classify_waste(waste_type):
# 쓰레기 분류 함수
if waste_type == "paper":
print("종이 감지: 1번 모터 절대적으로 -45도 회전")
# 절대적으로 -45도 움직이는 함수
set_servo_angle(servo1, -45)

elif waste_type == "plastic":
print("플라스틱 감지: 1번 모터 45도 회전, 2번 모터 90도 회전")
# 절대적으로 45도 움직이는 함수
set_servo_angle(servo1, 45)
# 절대적으로 90도 움직이는 함수
set_servo_angle(servo2, 90)

elif waste_type == "can":
print("캔 감지: 1번 모터 45도 회전, 2번 모터 0도 유지")
# 절대적으로 45도 움직이는 함수
set_servo_angle(servo1, 45)
# 절대적으로 0도 움직이는 함수
set_setvo_angle(servo2, 0)

else:
print("알 수 없는 쓰레기 종류입니다.")
</pre>
</code>

3.  테스트할 코드

<pre>
<code>

try:
while True:
waste_type = input("쓰레기 종류 입력(paper/plastic/can): ").strip()
classify_waste(waste_type)

except KeyboardInterrupt:
print("종료합니다.")

finally:
servo1.stop()
servo2.stop()
GPIO.cleanup()

</pre>
</code>

# AI 학습
> 202210645 조민기

1. 사진, 라벨링 데이터 사용 
    1. train 데이터 약 5000장 
    2. validation 데이터 약 5000장
2. yolov8n 사용
    1. vscode사용 yolov8-env\Scripts\activate로 가상환경 접속
    2. yolo train [[model=yolov8n.pt](http://model=yolov8n.pt/)](http://model=yolov8n.pt/) data="C:/Users/embeded system/project/dataset/data.yaml" epochs=30 batch=16 imgsz=640
        1. train 
        2. data: 저장할 위치 지정
        3. epoch: 전체 데이터셋 학습 횟수 지정
        4. batch: 한번의 학습에 몇개의 데이터를 학습할 것인지
        5. imgsz: 이미지 사이즈 지정

# Grafana 실습 및 대시보드 구성

> 201910117 장지현

### 1. Raspberry4에 Grafana 설치

Raspbian용 Grafana 배포판이 있어 패키지 설치 프로그램을 이용해 쉽게 설치 가능하다.

1. 라즈베리 파이 피키지 업데이트
    
    ```bash
    sudo apt-get update
    sudo apt-get upgrade
    ```
    

1. Grafana GPG 키 추가
    
    Grafana 설치에 필요한 GPG 키를 추가합니다.
    
    ```bash
    sudo apt-get install -y software-properties-common
    wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
    ```
    
2. **Grafana 저장소 추가**
    
    Grafana 패키지 저장소를 라즈베리파이의 APT 소스 목록에 추가합니다.
    
    ```bash
    echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
    ```
    

1. Grafana 설치
    
    ```bash
    sudo apt-get update
    sudo apt-get install grafana
    ```
    

1. Grafana Service 활성화, Service 실행
    
    ```bash
    sudo systemctl enable grafana-server
    sudo systemctl start grafana-server
    ```
    

1. Grafana 대시보드 접근
    
    설치가 완료되면 웹 브라우저에서 라즈베리파이의 IP 주소로 Grafana에 접속할 수 있습니다. (Grafana 기본 포트 : `3000` )
    
    - Raspberry Pi IP 주소 확인
        
        ```bash
        hostname -I
        ```
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/815656ad-2a44-475e-9632-c99e327f1231/image.png)
        
    - PC의 웹 브라우저에서 Raspberry Pi로 접근
        
        ```bash
        라즈베리파이_IP:3000
        ```
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/594e62d0-f9b8-4507-962e-c890f668406b/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/12f4ac67-b6da-49cd-a250-dcc04033f6fb/image.png)
        
    
    - admin으로 로그인 - ID : admin / PW : admin
        
        로그인 후 비밀번호 변경
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/73cca3b5-fc19-4402-96f0-1e7d32226e0b/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/b6ee7693-f73f-4b97-9059-22c70f88a485/image.png)
        

### 2. MySQL db 생성 & 테스트 데이터 삽입.

1. 라즈베리파이에서 root 계정으로 mysql 접속
    
    ```bash
    sudo mysql -u root -p
    ```
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/15c7ff2e-ffc6-4d38-a8b0-4944e5203342/image.png)
    

1. ‘recycle_project_db’ 데이터베이스 생성 & 데이터베이스 생성 확인
    
    ```bash
    create database recycle_project_db default character set UTF8;
    ```
    
    ```bash
    show databases;
    ```
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/fb06729c-c496-4a52-a920-93099549decf/image.png)
    

1. ‘recycle_records’ 테이블 생성
    - ‘recycle_project_db’ 데이터베이스 선택
        
        ```sql
        use recycle_project_db;
        ```
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/56b7dd1f-244f-430f-b874-edfff8f2752b/image.png)
        
    
    - ‘recycle_records’ 테이블 생성
        
        ```sql
        CREATE TABLE `recycle_records` (
          `id` bigint NOT NULL AUTO_INCREMENT,
          `dates` datetime NOT NULL,
          `type` enum('PLASTIC','PAPER','CAN') NOT NULL,
          PRIMARY KEY (`id`)
        );
        ```
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/51fff799-0a8e-45a3-b96f-b83302b31dd8/image.png)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/e0e2aff7-3a1b-499d-9671-a350564e5c73/image.png)
        
    
2. 테스트 데이터 삽입.
    
    오늘로부터 3개월 내의 날짜로 데이터를 삽입했다.
    
    ```sql
    INSERT INTO recycle_records (dates, type)
    VALUES
      (NOW() - INTERVAL FLOOR(RAND() * 90) DAY, ELT(FLOOR(1 + RAND() * 3), 'PLASTIC', 'PAPER', 'CAN')),
      (NOW() - INTERVAL FLOOR(RAND() * 90) DAY, ELT(FLOOR(1 + RAND() * 3), 'PLASTIC', 'PAPER', 'CAN')),
      (NOW() - INTERVAL FLOOR(RAND() * 90) DAY, ELT(FLOOR(1 + RAND() * 3), 'PLASTIC', 'PAPER', 'CAN')),
      -- 이 패턴을 반복해서 원하는 만큼의 레코드를 생성
      (NOW() - INTERVAL FLOOR(RAND() * 90) DAY, ELT(FLOOR(1 + RAND() * 3), 'PLASTIC', 'PAPER', 'CAN'));
    ```
    
    - 데이터가 잘 들어갔는지 확인
        - 최신 데이터 10개 조회
            
            ```sql
            SELECT * FROM recycle_records
            ORDER BY dates DESC
            LIMIT 10;
            ```
            
            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/8180efcd-5fab-4015-bef0-062d1350e297/image.png)
            
        - 타입별 데이터 개수 확인
            
            ```sql
            SELECT type, COUNT(*) as count
            FROM recycle_records
            GROUP BY type;
            ```
            
            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/f5969efd-5ba9-49cd-b044-1b2617daa225/image.png)
            
    
    ## 3. 대시보드 생성
    
    1. mySQL 연동
        
        Home 화면 → ‘Create your first datshboard’ 클릭 → ‘Add visualization’ 클릭 → ‘Configuring new datasource’ 클릭 → ‘mysql’ 선택
        
    
    1. setting
        
        Host URL - localhost:3306
        
        Database name - 생성한 데이터베이스
        
        Timezone - 아래 쿼리로 확인 후 입력
        
        `SELECT @@global.time_zone, @@session.time_zone;`
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/cb0a83c6-4864-4f2e-be8d-eff8c2734287/9221a52d-34cd-4d64-bb32-9c2f2a84b1a2.png)
        
        <aside>
        ❗
        
        데이터베이스 연동이 안될 때
        아래 명령어로 실시간 로그를 확인해 해결할 수 있음.
        
        `sudo tail -f /var/log/grafana/grafana.log`
        
        </aside>
        
    2. 연동이 완료되면 대시보드를 생성할 수 있다.
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/71eb27c6-3a67-45ee-8c0a-5ef5b6e8a2cd/df66a366-5902-403b-8677-3c4173415fb9/image.png)
        
        ```sql
        SELECT dates, COUNT(*) FROM embedded. recycle;
        ```
        
        ```sql
        SELECT type, COUNT(*) AS CAN
        FROM recycle
        WHERE
        tvoe = "CAN";
        ```
        
        위의 쿼리를 사용해 대시보드를 구성했다.
