```bash
#!/bin/bash
trap resetProxy 0

resetProxy() {
	networksetup -setsecurewebproxystate "Wi-Fi" off
	networksetup -setwebproxystate "Wi-Fi" off

	echo 代理已关闭
	exit 0
}

while ((1)); do
	sleep 2
	networksetup -setsecurewebproxy "Wi-Fi" http://127.0.0.1 12889
	networksetup -setwebproxy "Wi-Fi" http://127.0.0.1 12889
	echo 保持代理中…
done
```