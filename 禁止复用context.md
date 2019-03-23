Context默认的情况下是重复使用（sync.Pool），如果在最后一个Handler处理结束后，还需要使用Context，则需要对此Context禁止复用。


```go
package main

import (
	"bytes"
	"fmt"
	"time"

	"github.com/vicanso/cod"
)

func main() {

	d := cod.New()

	d.GET("/disable-reuse", func(c *cod.Context) (err error) {
		go func() {
			time.Sleep(time.Second)
			// use context
			fmt.Println(c)
		}()
		c.DisableReuse()
		c.BodyBuffer = bytes.NewBufferString("disable reuse context")
		return
	})

	d.ListenAndServe(":7001")
}
```
