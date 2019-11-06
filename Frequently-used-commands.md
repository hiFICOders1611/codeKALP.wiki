If the error message is that a particular port is in use. 

1. netstat -ano|findstr "PID :8081"
Proto Local Address Foreign Address State PID
TCP 0.0.0.0:8081 0.0.0.0:0 LISTENING 18264

2. taskkill /pid 18264 /f