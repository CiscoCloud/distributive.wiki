We work hard to ensure that contribution to our project is easy. All of our code is commented extensively. If you have any questions about how the program is architectured or what some code does, please don't hesitate to ask. We use Github to develop Distributive out in the open, so issues and pull requests are more than welcome.

Code Architecture
=================
**Note: This is actually all being changed, currently. https://github.com/CiscoCloud/distributive/issues/17**

`main.go` is where the real action is. It defines how checks are read from JSON, the construction of a checklist, how the checklist is run, and how to output results. 

Checks are represented internally as a struct. Its fields mirror the JSON fields (they have to - the fields are directly filled using Unmarshall), except for one extra: `Fun`. 
``` go
// Check is a struct for a unified interface for health checks
// It passes its check-specific fields to that check's Thunk constructor
type Check struct {
	Name, Notes string
	Check       string // type of check to run
	Parameters  []string
	Fun         Thunk
}
```

In functional programming, a thunk is a promise to compute something later, and that is exactly what a Check's `Thunk` provides. From the code:

``` go
// Thunk is the type of function that runs without parameters and returns
// an error code and an exit message to be printed to stdout.
// Generally, if exitCode == 0, exitMessage == "".
type Thunk func() (exitCode int, exitMessage string)
```

These thunks are created by thunk constructors - the functions in `filesystem.go`, `network.go`, `packages.go`, etc. These thunk constructors use a variety of Go standard library functions, homebrewed methods, and general utilities from `thunk-utils` to actually perform a check and return the appropriate output. They are the functions that use a check's `Parameters` field. Here is a simple thunk constructor that takes one argument: 

``` go
func greaterThanSeven(i int) Thunk {
    return func() (exitCode int, exitMessage string) {
        if i > 7 {
            return 0, ""
        }
        msg := "Given number not greater than seven"
        // genericError returns 1, and an error message according to verbosity
        return genericError(msg, fmt.Sprint(7), fmt.Sprint(i))
    }
}

```

A checklist is constructed from JSON using Unmarshall as well. Its checklist is then populated with the appropriate checks, each with its own thunks. The checklist is then run, generating a report that includes details from every single check, depending on verbosity level and whether or not the check failed. Ultimately, every check is run and the report is output to stdout. 
