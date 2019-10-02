Por padrão os pinos da placa serão:

* PIN1 = 18
* PIN2 = 19
* PIN3 = 22
* PIN4 = 23

[Arquivo](https://github.com/Robo4al/robot/blob/master/step.py)

1. phase IN4
2. phase IN4 and IN3
3. phase IN3	
4. phase IN3 and IN2
5. phase IN2
6. phase IN2 and IN1
7. phase IN1
8. phase IN1 and IN4

## Classe

```python  
class StepMotor:
	
	def __init__(self, PIN1=18, PIN2=19, PIN3=22, PIN4=23):
		self.in1 = Pin(PIN1, Pin.OUT)
		self.in2 = Pin(PIN2, Pin.OUT)
		self.in3 = Pin(PIN3, Pin.OUT)
		self.in4 = Pin(PIN4, Pin.OUT)
	
	def step(self, left, sleepMs=5, stepCount=1):
		pass
```

## Utilização

```python  
stepMotor = StepMotor()  
stepMotor.step(False)  
stepMotor.step(False, 10)  
stepMotor.step(True, 10, 100)  
stepMotor.step(False, stepCount=100)  
```
