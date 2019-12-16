- [rtmp推流](#rtmp%e6%8e%a8%e6%b5%81)


### rtmp推流
```
POST /v1/startlive
Authorization: <QiniuToken>
{
    "appid": "<appid>",          // 必填项1: 七牛账户下，在IoT页面创建的appid
    “deviceid”: "<deviceid>",    // 必填项2: 用户自己的设备id标识符
    "publishIP": "<publishIP>",  // 必填项3: 推流端公网ip地址
    "playIP": "<playIP>",        // 可选项4: 播放端公网ip地址
    "model": "<model>",          // 必填项: 0代表改路推流只播放，此时必须提供playIP；1代表改路流只切片存储；2代表即需要播放也需要存储，同样的需要提供playIP
}
```

- appid是用户在七牛portal页面中选择“创建应用”之后，显示的一个id

返回包

```
200 {
    "publishUrl": "<publishUrl>", // 推流地址

    "playUrls": {  // 如果请求参数model为1，则以下地址都为空
        "rtmp": "<rtmp>", // rtmp 播放地址
        "hls": "<hls>", // hls 播放地址
        "flv": "<flv>" // flv 播放地址
    }
}

```