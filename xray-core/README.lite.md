# Passwall 专用精简构建（Xray 26.12.22）

`193-optional-passwall-lite.patch` 增加 `xray_lite` 构建标签。
默认仍编译完整 Xray；在 menuconfig 的 xray-core 选项下开启
`Build minimal VLESS/REALITY client for Passwall`，对应：

```text
CONFIG_PACKAGE_xray-core=y
CONFIG_PACKAGE_xray-core_INCLUDE_LITE=y
```

修改后重新编译 xray-core 即可，包安装路径仍是 `/usr/bin/xray`。
本源的 Passwall 已支持新版 VLESS 出站的 `settings.multiplex` 配置。
手写配置时请使用扁平的 `settings`，旧的 `settings.vnext` 已移除，出站顶层的 `mux` 会被忽略。
需要使用被裁掉的协议或功能时，请选择完整版。

## 保留范围

- SOCKS5 TCP/UDP 入站，保留同端口 HTTP 回退；tunnel/dokodemo-door 入站。
- TCP REDIRECT、UDP TPROXY、获取原始目标地址、SO_MARK=255，以及原有 sockopt。
- VLESS 客户端及 VLESS 反向代理、RAW/TCP、TLS、REALITY、Chrome 指纹、xtls-rprx-vision、UDP/XUDP。
- freedom/direct、blackhole/block；原有路由规则、日志、policy、环境变量和版本约束。
- 原有 JSON 配置加载/合并、`run -c`、`run -test -c`、`run -dump`、`version`。
- ARM64 的 190/191/192 EIP93 补丁及运行时检测、硬件失败后的软件回退。

不注册其他代理协议或传输（VMess、Trojan、Shadowsocks、WireGuard、Hysteria、
MASQUE、gRPC、XHTTP、WebSocket 等），不提供 VLESS 服务端、API、metrics、
自定义内置 DNS、FakeDNS、观测配置、Lua 路由脚本、geodata 自动更新及额外 CLI 子命令。
按已有裁剪范围排除 YAML/TOML、公共 Lua 绑定、gRPC 凭据适配和 TLS ECH DNS 查询。
SOCKS HTTP 回退与 VLESS 反向代理使用完整上游实现。后续进一步删除功能前须先确认。
系统 DNS 解析仍可用，`env.XRAY_LOCATION_ASSET` 和常规 geodata 路由规则仍保留。
已知被删除的配置项会显式报错；未改写上游的数据转发、Vision 或加密算法。

## 实测体积

2026-12-23 实测，源码包 SHA256 为
`afc60fed6a42fe60e9206ebf29a3137a84367ab7df68c9e99dee5acbd8e9152f`。

完整版和精简版使用相同源码、Go 1.27.5、EIP93 overlay 和下列编译参数，
仅后者增加 `-tags=xray_lite`。未使用 UPX。

| Linux ARM64 静态 ELF | 字节 | MiB |
| --- | ---: | ---: |
| 完整版 | 31,195,260 | 29.75 |
| 精简版（保留 HTTP 回退与 VLESS 反向代理） | 15,794,300 | 15.06 |
| 相比完整版减少 | 15,400,960 | 14.69（49.37%） |

`go list -deps -tags=xray_lite ./main` 保留 `proxy/http` 和 `proxy/vless/reverse`，
排除了上述解析器、Lua、gRPC 和 miekg/dns。`go.mod` 仍保留完整版需要的模块条目，
模块声明不代表代码被链接。

当前 ELF 的主要组成（`readelf -SW`）：

| 内容 | MiB |
| --- | ---: |
| 机器码 `.text`，包括 Go runtime、TLS/uTLS/REALITY、Xray 等 | 6.38 |
| Go 函数、文件、PC 定位信息 `.gopclntab` | 5.60 |
| Go 类型和反射信息 `.go.type` | 1.59 |
| 其余常量、数据、对齐及 ELF 结构 | 1.49 |

函数表和类型信息随保留代码增减，并非所有 Go 程序都固定需要这么大；标准 `-s -w`
已经应用，不能再简单删除这些运行时结构。
这是一份已验证的裁剪结果，不是理论最小值。保留完整的 Go、TLS/uTLS、REALITY
和 Xray 转发机制需要一定体积；进一步删除通用机制需要额外实现和回归验证。

ARM64 设备实际内存和吞吐尚未实测。二进制体积变化不能直接换算为运行内存变化。

## 验证记录

- 四个补丁依次在哈希匹配的干净上游源码包上 `patch -p1 --fuzz=0` 成功。
- x86_64、ARM64、ARMv7 的完整版和精简版均编译成功。ARM64 构建加载了 EIP93 overlay。
- `file` / `readelf` 确认 ARM aarch64、静态链接、已 strip，无 ELF interpreter。
- 使用 `infra/conf/testdata/lite-passwall.json` 样本，原版上游、完整版和精简版生成的
  protobuf 配置逐字节相同（1212 字节），SHA256 为
  `f292f309012fa1674d35a279d119cef64dc9055ddf3df47406ad66f521ba0390`。
- 精简 `infra/conf` 测试通过，覆盖原始目标地址、REDIRECT/TPROXY、mark、UseIP、
  REALITY、环境变量、TCP 别名映射到 RAW、VLESS Multiplex、被裁功能拒绝以及公开 VLESS 无加密检查。
- 两个版本均通过核心、命令行、配置和路由短测试。完整版可加载 YAML/TOML，精简版拒绝这些格式和 ECH。
  完整版的联网测试 `TestECHDial` 查询 `1.1.1.1` 超时，未打补丁的上游源码也出现相同超时。
- 本机精简客户端与完整版服务端互通：REALITY/Vision 下 1 MiB TCP 随机数据
  SHA256 一致、1 MiB TLS 1.3 应用流量一致、UDP/XUDP 的 1/512/1400/4096 字节
  回显一致；TCP REDIRECT 和 UDP TPROXY 监听成功。
- ARM64 和 ARMv7 的两个版本在 QEMU 7.2 中均通过 `version` 和样本配置的 `run -test`。
  两种架构的精简客户端都通过上述 TCP、TLS 1.3 和 UDP/XUDP 互通测试，服务端为本机完整版。
- SOCKS 同端口 HTTP CONNECT 回退和 VLESS 反向代理在三种架构上均通过 64 KiB 回显测试。
- SOCKS server.go 与 VLESS outbound.go 在打补丁后与上游逐字节相同。
- 使用 OpenWrt 的 `golang-build.sh` 在 x86_64 主机上验证了两个版本的构建和配置加载，未打包 APK。
- 没有修改本机防火墙；真实 Passwall 防火墙重定向和 AN7581 EIP93 硬件/IRQ、
  设备吞吐及负载内存仍须上机验证，不能从本机测试推断。

测试命令（在打补丁后的源码目录）：

```sh
go test -short ./core ./main ./infra/conf ./infra/conf/serial
go test -tags=xray_lite -short ./core ./main ./infra/conf ./infra/conf/serial ./proxy/socks ./proxy/vless/multiplex
go test -tags=xray_lite -short ./app/router \
  -run 'Test(RoutingRule|LocalOSRule|SimpleRouter|IPOnDemand|IPIfNonMatch)'
python3 tools/lite/smoke.py /path/to/xray-lite-amd64 /path/to/xray-full-amd64
# 可选第四个参数为 qemu-aarch64-static，用来执行 ARM64 精简客户端。
```

`smoke.py` 用 Go 编译本地 TLS 1.3 测试端点，可用 `GO=/path/to/go` 指定编译器。
它创建临时密钥和配置，使用本地端口，无需真实服务器账号。

## 独立交叉编译

使用 Go 1.27.5，源码先按序应用本目录全部补丁。
Go toolchain 若位于 GOMODCACHE 下，先复制到其外部目录，Go 禁止 overlay 替换
GOMODCACHE 下的文件。无需修改共享 GOROOT。

```sh
python3 tools/eip93/overlay.py --go go --out "$PWD/.eip93-overlay"
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 GOARM64=v8.0 \
  go build -buildvcs=false -trimpath -tags=xray_lite \
  -overlay="$PWD/.eip93-overlay/overlay.json" \
  -ldflags='-s -w -buildid= -X github.com/xtls/xray-core/core.build=OpenWrt' \
  -o xray-linux-arm64 ./main
```

去掉 `-tags=xray_lite` 即为对比的完整版。
在设备上先运行 `./xray-linux-arm64 version`，再用真实配置
`./xray-linux-arm64 run -test -c /tmp/etc/passwall/实际配置.json` 检查。
确认后在 Passwall 的 Xray 可执行文件路径中选择它，或安装至 `/usr/bin/xray`。
