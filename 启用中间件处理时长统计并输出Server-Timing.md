elton可以非常方便的获取各中间件的处理时长，获取统计时长之后，则可方便的写入相关的统计数据或HTTP响应的Server-Timing了。

如图所示在chrome中network面板所能看得到Server-Timing展示：

![](https://raw.githubusercontent.com/vicanso/elton/master/.data/server-timing.png)


```go
package main

import (
	"github.com/vicanso/elton"
	responder "github.com/vicanso/elton-responder"
)

func main() {

	d := elton.New()
	d.EnableTrace = true
	d.OnTrace(func(c *elton.Context, traceInfos elton.TraceInfos) {
		serverTiming := string(traceInfos.ServerTiming("elton-"))
		c.SetHeader(elton.HeaderServerTiming, serverTiming)
	})

	entry := func(c *elton.Context) (err error) {
		c.ID = "random id"
		c.NoCache()
		return c.Next()
	}
	d.Use(entry)
	// 设置中间件的名称，若不设置从runtime中获取
	// 对于公共的中间件，建议指定名称
	d.SetFunctionName(entry, "entry")

	fn := responder.NewDefault()
	d.Use(fn)
	d.SetFunctionName(fn, "responder")

	d.GET("/", func(c *elton.Context) (err error) {
		c.Body = &struct {
			Name    string `json:"name,omitempty"`
			Content string `json:"content,omitempty"`
		}{
			"tree.xie",
			"hello world!",
		}
		return
	})

	d.ListenAndServe(":7001")
}
```
