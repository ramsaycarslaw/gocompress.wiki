One of the new features coming to GoCompress is arithmetic compression. There are several functions relating to the implementation of this within GoCompress. All of the code relating to arithmetic compression can be found within the arithmetic folder in the source code.

You can use `arithmetic.Encode(src string)` to arithmetically encode a string, this will return a `float64` with the result, an example is listed below.

```

package main
 
import (
        "fmt"
        "log"
 
        "github.com/ramsaycarslaw/gocompress/arithmetic"
        "github.com/ramsaycarslaw/gocompress/utils"
)
 
func main() {
        src, err := utils.LoadFile("main.go")
        if err != nil {
                log.Fatal(err)
        }
 
        out := arithmetic.Encode(src)
        fmt.Println(out)
 
        err = utils.WriteFile(fmt.Sprintf("%f", out), "compressed")
        if err != nil {
                  log.Fatal(err)
       }
}
```

This code will compress a source file and write the result to a new file called compressed as well as printing the result to stdout.