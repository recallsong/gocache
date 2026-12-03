# gocache

Cache library for golang.

# LRU Cache Example

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/recallsong/gocache"
	"github.com/recallsong/gocache/lru"
)

func main() {
	cache := lru.New(gocache.Config[string, string]{
		Size:       3,
		Expiration: 10 * time.Second,
		LoaderFunc: func(ctx context.Context, key string, extra ...any) (string, error) {
			return "value", nil
		},
	})
	value, err := cache.Get(context.Background(), "key")
	if err != nil {
		panic(err)
	}
	fmt.Println(value)
}
```

# LFU Cache Example

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/recallsong/gocache"
	"github.com/recallsong/gocache/lfu"
)

func main() {
	cache := lfu.New(gocache.Config[string, string]{
		Size:       3,
		Expiration: 10 * time.Second,
		LoaderFunc: func(ctx context.Context, key string, extra ...any) (string, error) {
			return "value", nil
		},
	})
	value, err := cache.Get(context.Background(), "key")
	if err != nil {
		panic(err)
	}
	fmt.Println(value)
}
```
