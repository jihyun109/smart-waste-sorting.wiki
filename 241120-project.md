# 기획 이미지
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
