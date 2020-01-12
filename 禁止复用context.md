Context默认的情况下是重复使用（sync.Pool），如果在最后一个Handler处理结束后，还需要使用Context，则需要对此Context禁止复用。


```go
package main

import (
	"bytes"
	"fmt"
	"time"

	"github.com/vicanso/elton"
)

func main() {

	e := elton.New()

	e.GET("/disable-reuse", func(c *elton.Context) (err error) {
		go func() {
			time.Sleep(time.Second)
			// use context
			fmt.Println(c)
		}()
		c.DisableReuse()
		c.BodyBuffer = bytes.NewBufferString("disable reuse context")
		return
	})

	err := e.ListenAndServe(":3000")
	if err != nil {
		panic(err)
	}
}
```

```
curl -v 'http://127.0.0.1:3000/disable-reuse'
*   Trying 127.0.0.1...
* TCP_NODELAY set
* Connected to 127.0.0.1 (127.0.0.1) port 3000 (#0)
> GET /disable-reuse HTTP/1.1
> Host: 127.0.0.1:3000
> User-Agent: curl/7.54.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Length: 21
< Date: Fri, 03 Jan 2020 01:17:08 GMT
< Content-Type: text/plain; charset=utf-8
<
* Connection #0 to host 127.0.0.1 left intact
disable reuse context
```