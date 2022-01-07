# PacketProtocol

一个包有两部分组成:

1. 包ID (int8)
2. 包内容

## Reply

传递一个int16的id, 用于回复信息

## Serverbound

### 0 - Explorer Get - Reply

导航栏读取

| Field Name | Field Type | Notes |
|----|----|----|
| 类型 | int8 | 类型如下表 |
| 路径 | string | 表示客户端当前要读取的路径 |

客户端收到回复:

| Field Name | Field Type | Notes |
|----|----|----|
| 目录数量 | int32 |  |
| n个目录... | string[] |  |
| 文件数量 | int32 |  |
| n个文件... | string[] |  |

导航栏类型:

0. 收藏
1. 插件

## Clientbound

### 0 - Project Info

项目信息

| Field Name | Field Type | Notes |
|----|----|----|
| 端序 | int16 | 直接为 1 (short int) |
