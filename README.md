# Simple HTTP Server

## 概要
cszap4の課題。C言語 + システムコールで簡易HTTP Serverをつくる

### 最低限の要件

以下のようなリクエスト・レスポンスを実現できるように

```sh
GET /calc?query=2+10 HTTP/1.1

HTTP/1.1 200 OK
Content-Length: 2

12
```

