We work hard to ensure that contribution to our project is easy. All of our code is commented extensively. If you have any questions about how the program is architectured or what some code does, please don't hesitate to ask. We use Github to develop Distributive out in the open, so issues and pull requests are more than welcome.

Code Architecture
=================
**Note: This is actually all being changed, currently. https://github.com/CiscoCloud/distributive/issues/17**

`main.go` is where the real action is. It defines how checks are read from JSON, the construction of a checklist, how the checklist is run, and how to output results. 

Checks are represented internally as a struct. Its fields mirror the JSON fields (they have to - the fields are directly filled using Unmarshall), except for one extra: `Work`. 
``` go
// Check is a struct for a unified interface for health checks
// It passes its check-specific fields to that check's Worker
type Check struct {
	Name, Notes string
	Check       string // type of check to run
	Parameters  []string
	Work        Worker
}

```

``` go
// Worker is the type of function that takes a list of string params and returns
// an error code and an exit message to be printed to stdout.
// Generally, if exitCode == 0, exitMessage == "".
type Worker func(parameters []string) (exitCode int, exitMessage string)
```

These workers are (or are created by) the functions in `filesystem.go`, `network.go`, `packages.go`, etc. These workers use a variety of Go standard library functions, homebrewed methods, and general utilities from `worker-utils.go` to actually perform a check and return the appropriate output. They are the functions that use a check's `Parameters` field. The number of parameters a check takes are set: they are defined in `register.go`. This provides a bit of validity checking so a panic doesn't occur. Here is a simple worker that takes one argument: 

``` go
func greaterThanSeven(parameters []string) Worker {
    if i > 7 {
        return 0, ""
    }
    msg := "Given number not greater than seven"
    // genericError returns 1, and an error message according to verbosity
    return genericError(msg, fmt.Sprint(7), fmt.Sprint(i))
}

```

A checklist is constructed from JSON using Unmarshall as well. Its checklist is then populated with the appropriate checks, each with its own worker. The checklist is then run, generating a report that includes details from every single check, depending on verbosity level and whether or not the check failed. Ultimately, every check is run and the report is output to stdout. 
