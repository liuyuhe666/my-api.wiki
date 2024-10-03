
请求方法: `GET`

请求路径: `/api/bili/video/cover/:bvid`

添加查询参数 `?e=image` 重定向到原图直链

`/api/bili/video/cover/:bvid?e=image`

成功响应示例:

```json
{
    "ok": true,
    "message": "所有数据均来自官方, 开源地址: https://github.com/liuyuhe666/my-api",
    "data": {
        "pic": "http://i2.hdslb.com/bfs/archive/3e4a4df41d4475b1930bf62879047f493b053501.jpg"
    }
}
```
