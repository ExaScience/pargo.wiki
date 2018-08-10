# Task-based parallelism

## 1. Packages `parallel`, `speculative`, and `sequential`

### 1.1. Package `parallel`

The package [`parallel`][parallel] provides functions for expressing task-based parallel algorithms, by spawning each task in its own goroutine, and managing task synchronization and panics implicitly to make the semantics similar to a sequential execution of the same program. (Parallelism is not concurrency. Unlike in concurrent programming, mimicking sequential semantics is actually desirable to a certain extent when using parallelism to speed up otherwise sequential algorithms.)

### 1.2. Package `speculative`

The functions are also available as speculative variants in the [`speculative`][speculative] package. The implementations in the [`parallel`][parallel] package always wait for all spawned tasks to terminate, whereas the implementations in the [`speculative`][speculative] package terminate earlier if they can.

While functions in the [`speculative`][speculative] package may terminate early, they do not proactively stop the execution of the spawned goroutines. To ensure that compute resources are freed up in such cases, user programs need to use some other safe form of communication to gracefully stop their execution, for example by using the cancelation feature of Go's [context](https://golang.org/pkg/context/) package. (Any such additional communication is likely to add additional performance overhead, which may not be desirable and which is why this is not done by default.)

### 1.3. Package `sequential`

All functions are also available as purely sequential implementations in the [`sequential`][sequential] package, which are useful for testing and debugging. (It is not recommended to use the implementations of the [`sequential`][sequential] package for any other purpose, because they are almost certainly too inefficient for regular sequential programs.)

## 2. Functions `Do`, `And`, and `Or`

| Function     | Parameters                | Results       |
|--------------|---------------------------|---------------|
| [`Do`][Do]   | `...func() error`         | `error`       |
| [`And`][And] | `...func() (bool, error)` | `bool, error` |
| [`Or`][Or]   | `...func() (bool, error)` | `bool, error` |

### 2.1. Basic variants

[`Do`][Do], [`And`][And], and [`Or`][Or] are useful for executing two or more tasks in parallel, by invoking them each in their own goroutine. [`Do`][Do] does this for tasks implemented as functions without primary return values. [`And`][And] and [`Or`][Or] do this for predicates that return boolean values, and combine these return values with the && or || operator.

The functions passed to [`Do`][Do], [`And`][And], and [`Or`][Or] can additionally also return error values. If any task returns an error value different from `nil`, the left-most of those non-`nil` error value is returned by [`Do`][Do], [`And`][And], or [`Or`][Or] (in addition to the primary return value in the case of [`And`][And] and [`Or`][Or]).

### 2.3. `speculative` variants

[`parallel.Do`][Do], [`parallel.And`][And], and [`parallel.Or`][Or] wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.Do`][specDo] terminates early if any of the spawned tasks returns an error value different from `nil`.
* [`speculative.And`][specAnd] and [`speculative.Or`][specOr] terminate early both if the final return value is known early (if any of the spawned predicates returns `false` for `And`, or `true` for `Or`), or if any predicate returns a non-`nil` error value.

## 3. Functions `Range`, `RangeAnd`, `RangeOr`, and `RangeReduce`

The `Range`-functions described below are useful for expressing parallel algorithms over slices, or other domains that can be covered by a range of consecutive integers. They all receive a range and a single range function, divide the range up into subranges, and spawn the range function for each of these subranges. Some of the functions described below also combine return values of the subrange tasks into an overall result, and do so in parallel.

| Function                                         | Parameters                                                                                                        | Results              |
|--------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------|
| [`Range`][Range]                           | `low, high, n int, f, func (low, high int) error`                                                                       | `error`              |
| [`RangeAnd`][RangeAnd]                     | `low, high, n int, f, func (low, high int) (bool, error)`                                                               | `bool, error`        |
| [`RangeOr`][RangeOr]                       | `low, high, n int, f, func (low, high int) (bool, error)`                                                               | `bool, error`        |
| [`RangeReduce`][RangeReduce]               | `low, high, n int, reduce func (low, high int) (interface{}, error), pair func (x, y interface{}) (interface{}, error)` | `interface{}, error` |
| [`IntRangeReduce`][IntRangeReduce]         | `low, high, n int, reduce func (low, high int) (int, error),         pair func(x, y int) (int, error)`                  | `int, error`         |
| [`Float64RangeReduce`][Float64RangeReduce] | `low, high, n int, reduce func (low, high int) (float64, error),     pair func (x, y float64) (float64, error)`         | `float64, error`     |
| [`StringRangeReduce`][StringRangeReduce]   | `low, high, n int, reduce func (low, high int) (string, error),      pair func (x, y string) (string, error)`           | `string, error`      |

### 3.1. Ranges

The range is always specified by a `low` and `high` integer, with `low <= high`, and the functions will cover the half-open interval ranging from `low` to `high`, including `low` but excluding `high`.

The `n` parameter can typically be set to 0. It is used to determine how the size of the overall range `high - low` is divided up over the available worker threads. If `n` is 0, a reasonable default is chosen that typically works well. If `n` is greater than 0, the size of the overall range `high - low` is divided by `n`. (This means that `n` tasks are spawned. Quite often, `n` should be larger than the number of available worker threads to improve [load balancing](https://en.wikipedia.org/wiki/Load_balancing_(computing)). Passing 0 for `n` ensures that this is taken into account.)

The subrange functions that are passed by user programs as parameters receive a `low` and `high` integer specifying the respective subrange, with `low <= high`. They should in turn cover the respective half-open interval ranging from `low` to `high`, including `low` but excluding `high`, and usually do so sequentially with a simple `for` loop.

### 3.2. Basic variants

[`Range`][Range], [`RangeAnd`][RangeAnd], and [`RangeOr`][RangeOr] are similar to `Do`, `And`, and `Or`, except they receive a range and a single range function each. They divide the range up into subranges and spawn the range function for each of these subranges. `RangeAnd` and `RangeOr` additionally combine the boolean return values of the range predicates with the `&&` or `||` operator.

[`RangeReduce`][RangeReduce] is similar to `RangeAnd` and `RangeOr`, except that the results are of type `interface{}` instead of `bool`, and the results are combined using another function that is explicitly passed as a parameter. [`IntRangeReduce`][IntRangeReduce], [`Float64RangeReduce`][Float64RangeReduce], and [`StringRangeReduce`][StringRangeReduce] can be used in case it is known that the result types are `int`, `float64`, or `string` respectively.

For all these functions, the subrange functions can additionally also return error values. If any subrange function returns an error value different from nil, the left-most of those non-`nil` error value is returned.

### 3.4. `speculative` variants

[`parallel.Range`][Range], [`parallel.RangeAnd`][RangeAnd], [`parallel.RangeOr`][RangeOr], [`parallel.RangeReduce`][RangeReduce], [`parallel.IntRangeReduce`][IntRangeReduce], [`parallel.Float64RangeReduce`][Float64RangeReduce] and [`parallel.StringRangeReduce`][StringRangeReduce] wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.Range`][specRange], [`speculative.RangeReduce`][specRangeReduce], [`speculative.IntRangeReduce`][specIntRangeReduce], [`speculative.Float64RangeReduce`][specFloat64RangeReduce], and [`speculative.StringRangeReduce`][specStringRangeReduce] terminate early if any of the spawned tasks returns an error value different from `nil`.
* [`speculative.RangeAnd`][specRangeAnd] and [`speculative.RangeOr`][specRangeOr] terminate early both if the final return value is known early (if any of the spawned predicates returns `false` for `RangeAnd`, or `true` for `RangeOr`), or if any of the spawned tasks return a non-`nil` error value.

## 4. Panics

All of the functions from the [`parallel`][parallel] package described above also take care of dealing with panics: If one or more of the tasks spawned by a [`parallel`][parallel] function panics, the panic is recovered in the corresponding goroutine, and the [`parallel`][parallel] function then panics with the left-most of the recovered panic values.

The handling of panics is done left-to-right to ensure that the behavior is semantically similar to a corresponding sequential left-to-right execution, just as is the case with error values.

Hoever, functions in the [`speculative`][speculative] package may not propagate panics from one task in case they terminate early because of a known return value or a non-`nil` error value originating from a different task. See the documentations of the [`speculative`][speculative] functions for more precise details of the semantics.


[parallel]:    https://godoc.org/github.com/ExaScience/pargo/parallel
[speculative]: https://godoc.org/github.com/ExaScience/pargo/speculative
[sequential]:  https://godoc.org/github.com/ExaScience/pargo/sequential 

[Do]:     https://godoc.org/github.com/ExaScience/pargo/parallel#Do     "Do receives zero or more thunks and executes them in parallel."
[And]:    https://godoc.org/github.com/ExaScience/pargo/parallel#And    "And receives zero or more predicate functions and executes them in parallel, combining return values with &&."
[Or]:     https://godoc.org/github.com/ExaScience/pargo/parallel#Or     "Or receives zero or more predicate functions and executes them in parallel, combining return values with ||."

[specDo]:  https://godoc.org/github.com/ExaScience/pargo/speculative#Do        "Do receives zero or more thunks and executes them in parallel."
[specAnd]:    https://godoc.org/github.com/ExaScience/pargo/speculative#And    "And receives zero or more predicate functions and executes them in parallel, combining return values with &&."
[specOr]:     https://godoc.org/github.com/ExaScience/pargo/speculative#Or     "Or receives zero or more predicate functions and executes them in parallel, combining return values with ||."

[Range]:                 https://godoc.org/github.com/ExaScience/pargo/parallel#Range                 "Range receives a range, a batch count, and a range function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[RangeAnd]:              https://godoc.org/github.com/ExaScience/pargo/parallel#RangeAnd              "RangeAnd receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[RangeOr]:               https://godoc.org/github.com/ExaScience/pargo/parallel#RangeOr               "RangeOr receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[RangeReduce]:           https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduce           "RangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[IntRangeReduce]:        https://godoc.org/github.com/ExaScience/pargo/parallel#IntRangeReduce        "IntRangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[Float64RangeReduce]:    https://godoc.org/github.com/ExaScience/pargo/parallel#Float64RangeReduce    "Float64RangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[StringRangeReduce]:     https://godoc.org/github.com/ExaScience/pargo/parallel#StringRangeReduce     "StringRangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."

[specRange]:                 https://godoc.org/github.com/ExaScience/pargo/speculative#Range                 "Range receives a range, a batch count, and a range function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[specRangeAnd]:              https://godoc.org/github.com/ExaScience/pargo/speculative#RangeAnd              "RangeAnd receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[specRangeOr]:               https://godoc.org/github.com/ExaScience/pargo/speculative#RangeOr               "RangeOr receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[specRangeReduce]:           https://godoc.org/github.com/ExaScience/pargo/speculative#RangeReduce           "RangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specIntRangeReduce]:        https://godoc.org/github.com/ExaScience/pargo/speculative#IntRangeReduce        "IntRangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specFloat64RangeReduce]:    https://godoc.org/github.com/ExaScience/pargo/speculative#Float64RangeReduce    "Float64RangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specStringRangeReduce]:     https://godoc.org/github.com/ExaScience/pargo/speculative#StringRangeReduce     "StringRangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
