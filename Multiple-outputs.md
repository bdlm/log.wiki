For more advanced usage such as logging to multiple locations from the same application, you can also create an instance of the `bdlm/log` Logger:

```go
package main

import (
    "os"
    "github.com/bdlm/log"
)

// Create a new instance of the logger. You can have any number of instances.
var logger = log.New()

func main() {
    // The API for setting attributes is a little different than the package level
    // exported logger. See Godoc.
    logger.Out = os.Stdout

    // You could set this to any `io.Writer` such as a file
    // file, err := os.OpenFile("log.log", os.O_CREATE|os.O_WRONLY, 0666)
    //  if err == nil {
    //    logger.Out = file
    //  } else {
    //    logger.Info("Failed to log to file, using default stderr")
    // }

    logger.WithFields(log.Fields{
        "animal": "walrus",
        "size":   10,
    }).Info("A group of walrus emerges from the ocean")
}
```
