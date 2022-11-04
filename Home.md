# Windows指令（持续更新中）
## 查看所有运行的端口
`netstat -ano`
## 查看被占用端口的PID
`netstat -aon|findstr "3600"`
## 查看指定PID的进程
`tasklist|findstr "9088"`
## 结束进程
`taskkill /T /F /PID 9088`
