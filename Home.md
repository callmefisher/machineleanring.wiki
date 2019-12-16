- [rtmp推流](#rtmp%e6%8e%a8%e6%b5%81)
- [回放](#%E5%9B%9E%E6%94%BE-1)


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

## 回放
### 查询切片片段
查询某个时间段内的切片记录

请求包
```
GET /v1/apps/<appid>/devices/<encodeDeviceName>/vod/segments?start=<strartTimestamp>&end=<endTimestamp>&marker=<marker>&limit=<limit>&channelid=<Channelid>&meta.key1=<value1>&meta.key2=<value2>
Authorization: <QiniuToken>
```
根据meta查询, 若k,v有一对则url中为`meta.key1=<value1>`  k,v有两对则url中含`meta.key1=<value1>&meta.key2=<value2>` 以此类推

返回包
```
200 {
    "items": [
        {
            "from": <fromTimestamp>,
            "to": <totTimestamp>,
            "frame": "<frameURL>"
        },
        {
            "from": <fromTimestamp>,
            "to": <totTimestamp>,
            "frame": "<frameURL>"

        }       
        ...
    ],
    "marker": "<marker>"
}
```

注意:
  1. 查询网关设备channel对应的片段记录,需要指定channelid