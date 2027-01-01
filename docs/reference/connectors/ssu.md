# Shadowsocks UDP

名称： `ssu`

状态： Stable

ssu连接器使用Shadowsocks UDP转发协议进行数据交互。

!!! tip "默认监听器"
    当不指定拨号器时，SSU处理器默认使用UDP作为拨号器。当然你也可以指定其他兼容类型的拨号器(例如TCP, TLS等)。
    
=== "命令行"
    ```
	gost -L :8000 -F ssu://AEAD_CHACHA20_POLY1305:123456@:8338
	```
	等同于
	```
	gost -L :8000 -F ssu+udp://AEAD_CHACHA20_POLY1305:123456@:8338
	```

=== "配置文件"
    ```yaml
	services:
	- name: service-0
	  addr: ":8000"
	  handler:
		type: auto
		chain: chain-0
	  listener:
		type: tcp
	chains:
	- name: chain-0
	  hops:
	  - name: hop-0
		nodes:
		- name: node-0
		  addr: :8338
		  connector:
			type: ssu
			auth:
              username: AEAD_CHACHA20_POLY1305
              password: "123456"
		  dialer:
			type: udp
	```

!!! note "`none` / `dummy` 密码模式 (v3.3.0+)"
    GOST 支持 `none` 和 `dummy` 密码模式（大小写不敏感），用于调试、测试和互通场景。包含[线路格式修复（go-gost/x#195）](https://github.com/go-gost/x/pull/195) 的版本使用 Shadowsocks 明文格式，不包含 AEAD 的 salt 或长度帧封装。原生 UDP 的每个数据报包含地址和数据。

    旧版 GOST 实现（包括 v3.3.3）使用无加密的 AEAD 帧封装，与修正后的线路格式不兼容。请同时升级 GOST 客户端和服务端；配置语法不变。

    === "命令行"
        ```
        gost -L ":8080" -F "ssu://none@proxy.example.com:8338"
        ```

    === "配置文件"
        ```yaml
        connector:
          type: ssu
          auth:
            username: none
            password: ""
        ```

    !!! warning "安全提示"
        `none` / `dummy` 模式不提供任何数据机密性和完整性保护。仅用于调试、测试和兼容性场景，切勿在生产环境中使用。

## 参数列表

`bufferSize` (int, default=1500)
:    UDP数据缓冲大小
