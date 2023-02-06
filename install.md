## Build

1. `git clone https://github.com/soxft/time-counter && cd time-counter`
2. `go build -o counter main.go`
3. 根据提示修改 config.yml
4. 编辑 dist/counter.js 替换链接为自己的, 也可以编辑ts文件自行编译
5. 通过命令 ./counter 启动程序

## Docker (Recommend)

1. `git clone https://github.com/soxft/time-counter && cd time-counter`
2. Edit `docker-compose.yaml`
2. docker compose up -d