# Task-based parallelism

## 1. Packages `parallel`, `speculative`, and `sequential`

### 1.1. Package `parallel`

The package [`parallel`][parallel] provides functions for expressing task-based parallel algorithms, by spawning each task in its own goroutine, and managing task synchronization and panics implicitly to make the semantics similar to a sequential execution of the same program. (Parallelism is not concurrency. Unlike in concurrent programming, mimicking sequential semantics is actually desirable to a certain extent when using parallelism to speed up otherwise sequential algorithms.)

### 1.2. Package `speculative`

Some of the functions are also available as speculative variants in the [`speculative`][speculative] package. The implementations in the [`parallel`][parallel] package always wait for all spawned tasks to terminate, whereas the implementations in the [`speculative`][speculative] package terminate earlier if they can.

While functions in the [`speculative`][speculative] package may terminate early, they do not proactively stop the execution of the spawned goroutines. To ensure that compute resources are freed up in such cases, user programs need to use some other safe form of communication to gracefully stop their execution, for example by using the cancelation feature of Go's [context](https://golang.org/pkg/context/) package. (Any such additional communication is likely to add additional performance overhead, which may not be desirable and which is why this is not done by default.)

### 1.3. Package `sequential`

All functions are also available as purely sequential implementations in the [`sequential`][sequential] package, which are useful for testing and debugging. (It is not recommended to use the implementations of the [`sequential`][sequential] package for any other purpose, because they are almost certainly too inefficient for regular sequential programs.)

## 2. Functions `Do`, `And`, and `Or`

| Function     | Parameters       | Result        |
|--------------|------------------|---------------|
| [`Do`][Do]   | `...func()`      | `()`          |
| [`And`][And] | `...func() bool` | `bool`        |
| [`Or`][Or]   | `...func() bool` | `bool`        |

### 2.1. Basic variants

[`Do`][Do], [`And`][And], and [`Or`][Or] are useful for executing two or more tasks in parallel, by invoking them each in their own goroutine. [`Do`][Do] does this for tasks implemented as functions without return values. [`And`][And] and [`Or`][Or] do this for predicates that return boolean values, and combine these return values with the && or || operator.

### 2.3. `speculative` variants

[`parallel.Do`][Do], [`parallel.And`][And], and [`parallel.Or`][Or] wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.Do`][specDo] terminates early if any of the spawned tasks returns true.
* [`speculative.And`][specAnd] and [`speculative.Or`][specOr] terminate early if the final return value is known early (if any of the spawned predicates returns `false` for `And`, or `true` for `Or`).

## 3. Functions Reduce, with Float64, Int, String, and Product and Sum variants

| Function                                       | Parameters                                                                 | Result        |
|------------------------------------------------|----------------------------------------------------------------------------|---------------|
| [`Reduce`][Reduce]                             | `join func(x, y interface{}) interface{}, functions ...func() interface{}` | `interface{}` |
| [`ReduceFloat64`][ReduceFloat64]               | `join func(x, y float64) float64,         functions ...func() float64`     | `float64`     |
| [`ReduceFloat64Product`][ReduceFloat64Product] | `                                         functions ...func() float64`     | `float64`     |
| [`ReduceFloat64Sum`][ReduceFloat64Sum]         | `                                         functions ...func() float64`     | `float64`     |
| [`ReduceInt`][ReduceInt]                       | `join func(x, y int) int,                 functions ...func() int`         | `int`         |
| [`ReduceIntProduct`][ReduceIntProduct]         | `                                         functions ...func() int`         | `int`         |
| [`ReduceIntSum`][ReduceIntSum]                 | `                                         functions ...func() int`         | `int`         |
| [`ReduceString`][ReduceString]                 | `join func(x, y string) string,           functions ...func() string`      | `string`      |
| [`ReduceStringSum`][ReduceStringSum]           | `                                         functions ...func() string`      | `string`      |

### 3.1 Basic variants

[`Reduce`][Reduce] is useful for executing two or more tasks in parallel, by invoking them each in their own goroutine, and combining their results using the provided join function. (The actual API ensures that at least one function is passed.)

[`ReduceFloat64`], [`ReduceInt`], and [`ReduceString`] can be used in case it is known that the result types are `float64`, `int`, and `string` respectively. The `Product` and `Sum` variants can be used in case it is known that the partial results should be combined with the `*` or `+` operator respectively.

### 3.2 Speculative variants

[`parallel.Reduce`][Reduce] and its variants wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.Reduce`][specReduce], [`speculative.ReduceFloat64`][specReduceFloat64], [`speculative.ReduceInt`][specReduceInt], and [`speculative.ReduceString`][specReduceString] terminate early if any of the spawned tasks returns true as a second return value.
* The `Product` and `Sum` variants do not have speculative counterparts.

## 4. Functions `Range`, `RangeAnd`, `RangeOr`, and `RangeReduce`

The `Range`-functions described below are useful for expressing parallel algorithms over slices, or other domains that can be covered by a range of consecutive integers. They all receive a range and a single range function, divide the range up into subranges, and spawn the range function for each of these subranges. Some of the functions described below also combine return values of the subrange tasks into an overall result, and do so in parallel.

| Function                                                 | Parameters                                                                                            | Result        |
|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------|
| [`Range`][Range]                                         | `low, high, n int, f, func (low, high int)`                                                           | `()`          |
| [`RangeAnd`][RangeAnd]                                   | `low, high, n int, f, func (low, high int) bool`                                                      | `bool`        |
| [`RangeOr`][RangeOr]                                     | `low, high, n int, f, func (low, high int) bool`                                                      | `bool`        |
| [`RangeReduce`][RangeReduce]                             | `low, high, n int, reduce func (low, high int) interface{}, join func (x, y interface{}) interface{}` | `interface{}` |
| [`RangeReduceFloat64`][RangeReduceFloat64]               | `low, high, n int, reduce func (low, high int) float64,     join func (x, y float64) float64`         | `float64`     |
| [`RangeReduceFloat64Product`][RangeReduceFloat64Product] | `low, high, n int, reduce func (low, high int) float64`                                               | `float64`     |
| [`RangeReduceFloat64Sum`][RangeReduceFloat64Sum]         | `low, high, n int, reduce func (low, high int) float64`                                               | `float64`     |
| [`RangeReduceInt`][RangeReduceInt]                       | `low, high, n int, reduce func (low, high int) int,         join func(x, y int) int`                  | `int`         |
| [`RangeReduceIntProduct`][RangeReduceIntProduct]         | `low, high, n int, reduce func (low, high int) int`                                                   | `int`         |
| [`RangeReduceIntSum`][RangeReduceIntSum]                 | `low, high, n int, reduce func (low, high int) int`                                                   | `int`         |
| [`RangeReduceString`][RangeReduceString]                 | `low, high, n int, reduce func (low, high int) string,      join func (x, y string) string`           | `string`      |
| [`RangeReduceStringSum`][RangeReduceStringSum]           | `low, high, n int, reduce func (low, high int) string`                                                | `string`      |

### 4.1. Ranges

The range is always specified by a `low` and `high` integer, with `low <= high`, and the functions will cover the half-open interval ranging from `low` to `high`, including `low` but excluding `high`.

The `n` parameter can typically be set to 0. It is used to determine how the size of the overall range `high - low` is divided up over the available worker threads. If `n` is 0, a reasonable default is chosen that typically works well. If `n` is greater than 0, the size of the overall range `high - low` is divided by `n`. (This means that `n` tasks are spawned. Quite often, `n` should be larger than the number of available worker threads to improve [load balancing](https://en.wikipedia.org/wiki/Load_balancing_(computing)). Passing 0 for `n` ensures that this is taken into account.)

The subrange functions that are passed by user programs as parameters receive a `low` and `high` integer specifying the respective subrange, with `low <= high`. They should in turn cover the respective half-open interval ranging from `low` to `high`, including `low` but excluding `high`, and usually do so sequentially with a simple `for` loop.

### 4.2. Basic variants

[`Range`][Range], [`RangeAnd`][RangeAnd], and [`RangeOr`][RangeOr] are similar to `Do`, `And`, and `Or`, except they receive a range and a single range function each. They divide the range up into subranges and spawn the range function for each of these subranges. `RangeAnd` and `RangeOr` additionally combine the boolean return values of the range predicates with the `&&` or `||` operator.

[`RangeReduce`][RangeReduce] is similar to `RangeAnd` and `RangeOr`, except that the results are of type `interface{}` instead of `bool`, and the results are combined using another function that is explicitly passed as a parameter. [`RangeReduceFloat64`][RangeReduceFloat64], [`RangeReduceInt`][RangeReduceInt], and [`RangeReduceString`][RangeReduceString] can be used in case it is known that the result types are `int`, `float64`, or `string` respectively.

The `Product` and `Sum` variants can be used in case it is known that the partial results should be combined with the `*` or `+` operator respectively.

### 4.3. `speculative` variants

[`parallel.Range`][Range] and its variants wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.Range`][specRange], [`speculative.RangeReduce`][specRangeReduce], [`speculative.Float64RangeReduce`][specRangeReduceFloat64], [`speculative.RangeReduceInt`][specangeReduceInt], and [`speculative.RangeReduceString`][specRangeReduceString] terminate early if any of the spawned tasks returns true as a second return value.
* [`speculative.RangeAnd`][specRangeAnd] and [`speculative.RangeOr`][specRangeOr] terminate early if the final return value is known early (if any of the spawned predicates returns `false` for `RangeAnd`, or `true` for `RangeOr`).
* The `Product` and `Sum` variants do not have speculative counterparts.

## 4. Panics

All of the functions from the [`parallel`][parallel] package described above also take care of dealing with panics: If one or more of the tasks spawned by a [`parallel`][parallel] function panics, the panic is recovered in the corresponding goroutine, and the [`parallel`][parallel] function then panics with the left-most of the recovered panic values.

The handling of panics is done left-to-right to ensure that the behavior is semantically similar to a corresponding sequential left-to-right execution.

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

[Reduce]:               https://godoc.org/github.com/ExaScience/pargo/parallel#Reduce                  "Reduce receives one or more functions, executes them in parallel, and combines their results with the join function."
[ReduceFloat64]:        https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceFloat64           "ReduceFloat64 receives one or more functions, executes them in parallel, and combines their results with the join function."
[ReduceFloat64Product]: https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceFloat64Product    "ReduceFloat64Product receives zero or more functions, executes them in parallel, and multiplies their results in parallel."
[ReduceFloat64Sum]:     https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceFloat64Sum        "ReduceFloat64Sum receives zero or more functions, executes them in parallel, and adds their results in parallel."
[ReduceInt]:            https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceInt               "ReduceInt receives one or more functions, executes them in parallel, and combines their results with the join function."
[ReduceIntProduct]:     https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceIntProduct        "ReduceIntProduct receives zero or more functions, executes them in parallel, and multiplies their results in parallel."
[ReduceIntSum]:         https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceIntSum            "ReduceIntSum receives zero or more functions, executes them in parallel, and adds their results in parallel."
[ReduceString]:         https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceString            "ReduceString receives one or more functions, executes them in parallel, and combines their results with the join function."
[ReduceStringSum]:      https://godoc.org/github.com/ExaScience/pargo/parallel#ReduceStringSum         "ReduceStringSum receives zero or more functions, executes them in parallel, and concatenates their results in parallel."

[specReduce]:               https://godoc.org/github.com/ExaScience/pargo/speculative#Reduce                  "Reduce receives one or more functions, executes them in parallel, and combines their results with the join function."
[specReduceFloat64]:        https://godoc.org/github.com/ExaScience/pargo/speculative#ReduceFloat64           "ReduceFloat64 receives one or more functions, executes them in parallel, and combines their results with the join function."
[specReduceInt]:            https://godoc.org/github.com/ExaScience/pargo/speculative#ReduceInt               "ReduceInt receives one or more functions, executes them in parallel, and combines their results with the join function."
[specReduceString]:         https://godoc.org/github.com/ExaScience/pargo/speculative#ReduceString            "ReduceString receives one or more functions, executes them in parallel, and combines their results with the join function."

[Range]:                        https://godoc.org/github.com/ExaScience/pargo/parallel#Range                        "Range receives a range, a batch count, and a range function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[RangeAnd]:                     https://godoc.org/github.com/ExaScience/pargo/parallel#RangeAnd                     "RangeAnd receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[RangeOr]:                      https://godoc.org/github.com/ExaScience/pargo/parallel#RangeOr                      "RangeOr receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[RangeReduce]:                  https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduce                  "RangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[RangeReduceFloat64]:           https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceFloat64           "RangeReduceFloat64 receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of join."
[RangeReduceFloat64Product]:    https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceFloat64Product    "RangeReduceFloat64Product receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then multiplied with each other."
[RangeReduceFloat64Sum]:        https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceFloat64Sum        "RangeReduceFloat64Sum receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then added together."
[RangeReduceInt]:               https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceInt               "RangeReduceInt receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of join."
[RangeReduceIntProduct]:        https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceIntProduct        "RangeReduceIntProduct receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then multiplied with each other."
[RangeReduceIntSum]:            https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceIntSum            "RangeReduceIntSum receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then added together."
[RangeReduceString]:            https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceString            "RangeReduceString receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of join."
[RangeReduceStringSum]:         https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduceStringSum         "RangeReduceStringSum receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then concatenated together."

[specRange]:              https://godoc.org/github.com/ExaScience/pargo/speculative#Range                        "Range receives a range, a batch count, and a range function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[specRangeAnd]:           https://godoc.org/github.com/ExaScience/pargo/speculative#RangeAnd                     "RangeAnd receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[specRangeOr]:            https://godoc.org/github.com/ExaScience/pargo/speculative#RangeOr                      "RangeOr receives a range, a batch count, and a range predicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[specRangeReduce]:        https://godoc.org/github.com/ExaScience/pargo/speculative#RangeReduce                  "RangeReduce receives a range, a batch count, a range reducer, and a pair reducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specRangeReduceFloat64]: https://godoc.org/github.com/ExaScience/pargo/speculative#RangeReduceFloat64           "RangeReduceFloat64 receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of join."
[specRangeReduceInt]:     https://godoc.org/github.com/ExaScience/pargo/speculative#RangeReduceInt               "RangeReduceInt receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of join."
[specRangeReduceString]:  https://godoc.org/github.com/ExaScience/pargo/speculative#RangeReduceString            "RangeReduceString receives a range, a batch count, a range reducer, and a join function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of join."
