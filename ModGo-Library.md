The ModGo library consists of Go functions used for access ModGo functionality. For users of ModGo, these are the functions to be called inside ModGo module definitions. However, users can also develop a pure Go program to to control ModGo runtime.

# Resource Creation 

# Resource Access 
* Property access
```go
func MG_PropSet()
```
```go
func MG_PropGet()
```

* Function call
```go
func MG_FuncCall()
```
* Event access
```go
func MG_EventPublish()
```
