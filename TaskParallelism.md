# Task-based parallelism

## 1. Packages `parallel`, `speculative`, and `sequential`

### 1.1. Package `parallel`

The package [`parallel`][parallel] provides functions for expressing task-based parallel algorithms, by spawning each task in its own goroutine, and managing task synchronization and panics implicitly to make the semantics similar to a sequential execution of the same program. (Parallelism is not concurrency. Unlike in concurrent programming, mimicking sequential semantics is actually desirable to a certain extent when using parallelism to speed up otherwise sequential algorithms.)

### 1.2. Package `speculative`

Some of the functions are also available as speculative variants in the [`speculative`][speculative] package. The implementations in the [`parallel`][parallel] package always wait for all spawned tasks to terminate, whereas the implementations in the [`speculative`][speculative] package terminate earlier if they can.

While functions in the [`speculative`][speculative] package may terminate early, they do not proactively stop the execution of the spawned goroutines. To ensure that compute resources are freed up in such cases, user programs need to use some other safe form of communication to gracefully stop their execution, for example by using the cancelation feature of Go's [context](https://golang.org/pkg/context/) package. (Any such additional communication is likely to add additional performance overhead, which may not be desirable and which is why this is not done by default.)

### 1.3. Package `sequential`

All functions are also available as purely sequential implementations in the [`sequential`][sequential] package, which are useful for testing and debugging. (It is not recommended to use the implementations the [`sequential`][sequential] package for any other purpose, because they are almost certainly too inefficient for regular sequential programs.)

## 2. Functions `Do`, `And`, and `Or`

| Function           | Parameters                        | Results        | also speculative? |
|--------------------|-----------------------------------|----------------|:-----------------:|
| [`Do`][Do]         | [`...Thunk`][Thunk]               | ---            | no                |
| [`ErrDo`][ErrDo]   | [`...ErrThunk`][ErrThunk]         | `error`        | yes               |
| [`And`][And]       | [`...Predicate`][Predicate]       | `bool`         | yes               |
| [`ErrAnd`][ErrAnd] | [`...ErrPredicate`][ErrPredicate] | `bool, error`  | yes               |
| [`Or`][Or]         | [`...Predicate`][Predicate]       | `bool`         | yes               |
| [`ErrOr`][ErrOr]   | [`...ErrPredicate`][ErrPredicate] | `bool, error`  | yes               |

### 2.1. Basic variants

[`Do`][Do], [`And`][And], and [`Or`][Or] are useful for executing two or more tasks in parallel, by invoking them each in their own goroutine. [`Do`][Do] does this for tasks implemented as functions without return values. [`And`][And] and [`Or`][Or] do this for predicates that return boolean values, and combine these return values with the && or || operator.

### 2.2. `Err`-variants

[`ErrDo`][ErrDo], [`ErrAnd`][ErrAnd], and [`ErrOr`][ErrOr] are like `Do`, `And`, and `Or`, except that the spawned tasks can additionally also return error values. If any task returns an error value different from `nil`, the left-most of those non-`nil` error value is returned by [`ErrDo`][ErrDo], [`ErrAnd`][ErrAnd], or [`ErrOr`][ErrOr] (in addition to the primary return value in the case of [`ErrAnd`][ErrAnd] and [`ErrOr`][ErrOr]).

### 2.3. `speculative` variants

[`parallel.Do`][Do], [`parallel.ErrDo`][ErrDo], [`parallel.And`][And], [`parallel.ErrAnd`][ErrAnd], [`parallel.Or`][Or], and [`parallel.ErrOr`][ErrOr] wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.ErrDo`][specErrDo] terminates early if any of the spawned tasks returns an error value different from `nil`.
* [`speculative.And`][specAnd] and [`speculative.Or`][specOr] terminate early if the final return value is known early (if any of the spawned predicates returns `false` for `And`, or `true` for `Or`).
* [`speculative.ErrAnd`][specErrAnd] and [`speculative.ErrOr`][specErrOr] terminate early both if the final return value is known early, or if any predicate returns a non-`nil` error value.

## 3. Functions `Range`, `RangeAnd`, `RangeOr`, and `RangeReduce`

The `Range`-functions described below are useful for expressing parallel algorithms over slices, or other domains that can be covered by a range of consecutive integers. They all receive a range and a single range function, divide the range up into subranges, and spawn the range function for each of these subranges. Some of the functions described below also combine return values of the subrange tasks into an overall result, and do so in parallel.

| Function                                         | Parameters                                                                                                                                | Results              | also speculative? |
|--------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|----------------------|:-----------------:|
| [`Range`][Range]                                 | `low, high, n int, f` [`RangeFunc`][RangeFunc]                                                                                            | none                 | no                |
| [`ErrRange`][ErrRange]                           | `low, high, n int, f` [`ErrRangeFunc`][ErrRangeFunc]                                                                                      | `error`              | yes               |
| [`RangeAnd`][RangeAnd]                           | `low, high, n int, f` [`RangePredicate`][RangePredicate]                                                                                  | `bool`               | yes               |
| [`ErrRangeAnd`][ErrRangeAnd]                     | `low, high, n int, f` [`ErrRangePredicate`][ErrRangePredicate]                                                                            | `bool, error`        | yes               |
| [`RangeOr`][RangeOr]                             | `low, high, n int, f` [`RangePredicate`][RangePredicate]                                                                                  | `bool`               | yes               |
| [`ErrRangeOr`][ErrRangeOr]                       | `low, high, n int, f` [`ErrRangePredicate`][ErrRangePredicate]                                                                            | `bool, error`        | yes               |
| [`RangeReduce`][RangeReduce]                     | `low, high, n int, reduce` [`RangeReducer`][RangeReducer] `, pair` [`PairReducer`][PairReducer]                                           | `interface{}`        | no                |
| [`ErrRangeReduce`][ErrRangeReduce]               | `low, high, n int, reduce` [`ErrRangeReducer`][ErrRangeReducer] `, pair` [`ErrPairReducer`][ErrPairReducer]                               | `interface{}, error` | yes               |
| [`IntRangeReduce`][IntRangeReduce]               | `low, high, n int, reduce` [`IntRangeReducer`][IntRangeReducer] `, pair` [`IntPairReducer`][IntPairReducer]                               | `int`                | no                |
| [`ErrIntRangeReduce`][ErrIntRangeReduce]         | `low, high, n int, reduce` [`ErrIntRangeReducer`][ErrIntRangeReducer] `, pair` [`ErrIntPairReducer`][ErrIntPairReducer]                   | `int, error`         | yes               |
| [`Float64RangeReduce`][Float64RangeReduce]       | `low, high, n int, reduce` [`Float64RangeReducer`][Float64RangeReducer] `, pair` [`Float64PairReducer`][Float64PairReducer]               | `float64`            | no                |
| [`ErrFloat64RangeReduce`][ErrFloat64RangeReduce] | `low, high, n int, reduce` [`ErrFloat64RangeReducer`][ErrFloat64RangeReducer] `, pair` [`ErrFloat64RangeReducer`][ErrFloat64RangeReducer] | `float64, error`     | yes               |
| [`StringRangeReduce`][StringRangeReduce]         | `low, high, n int, reduce` [`StringRangeReducer`][StringRangeReducer] `, pair` [`StringPairReducer`][StringPairReducer]                   | `string`             | no                |
| [`ErrStringRangeReduce`][ErrStringRangeReduce]   | `low, high, n int, reduce` [`ErrStringRangeReducer`][ErrStringRangeReducer] `, pair` [`ErrStringPairReducer`][ErrStringPairReducer]       | `string, error`      | yes               |

### 3.1. Ranges

The range is always specified by a `low` and `high` integer, with `low <= high`, and the functions will cover the half-open interval ranging from `low` to `high`, including `low` but excluding `high`.

The `n` parameter can typically be set to 0. It is used to determine how the size of the overall range `high - low` is divided up over the available worker threads. If `n` is 0, a reasonable default is chosen that typically works well. If `n` is greater than 0, the size of the overall range `high - low` is divided by `n`. (This means that `n` tasks are spawned. Quite often, `n` should be larger than the number of available worker threads to improve [load balancing](https://en.wikipedia.org/wiki/Load_balancing_(computing)). Passing 0 for `n` ensures that this is taken into account.)

The subrange functions that are passed by user programs as parameters receive a `low` and `high` integer specifying the respective subrange, with `low <= high`. They should in turn cover the respective half-open interval ranging from `low` to `high`, including `low` but excluding `high`, and usually do so sequentially with a simple `for` loop.

### 3.2. Basic variants

[`Range`][Range], [`RangeAnd`][RangeAnd], and [`RangeOr`][RangeOr] are similar to `Do`, `And`, and `Or`, except they receive a range and a single range function each. They divide the range up into subranges and spawn the range function for each of these subranges. `RangeAnd` and `RangeOr` additionally combine the boolean return values of the range predicates with the `&&` or `||` operator.

[`RangeReduce`][RangeReduce] is similar to `RangeAnd` and `RangeOr`, except that the results are of type `interface{}` instead of `bool`, and the results are combined using another function that is explicitly passed as a parameter. [`IntRangeReduce`][IntRangeReduce], [`Float64RangeReduce`][Float64RangeReduce], and [`StringRangeReduce`][StringRangeReduce] can be used in case it is known that the result types are `int`, `float64`, or `string` respectively.

### 3.3. `Err`-variants

[`ErrRange`][ErrRange], [`ErrRangeAnd`][ErrRangeAnd], [`ErrRangeOr`][ErrRangeOr], [`ErrRangeReduce`][ErrRangeReduce], [`ErrIntRangeReduce`][ErrIntRangeReduce], [`ErrFloat64RangeReduce`][ErrFloat64RangeReduce], and [`ErrStringRangeReduce`][ErrStringRangeReduce] behave like the corresponding non-`Err`-variants above, except that the subrange functions can additionally also return error values. If any subrange function returns an error value different from nil, the left-most of those non-`nil` error value is returned.

### 3.4. `speculative` variants

[`parallel.Range`][Range], [`parallel.RangeAnd`][RangeAnd], [`parallel.RangeOr`][RangeOr], [`parallel.RangeReduce`][RangeReduce], [`parallel.IntRangeReduce`][IntRangeReduce], [`parallel.Float64RangeReduce`][Float64RangeReduce], [`parallel.StringRangeReduce`][StringRangeReduce], and their corresponding `Err`-variants, wait for all spawned tasks to terminate before returning.

The [`speculative`][speculative] package additionally provides the following variants:

* [`speculative.RangeAnd`][specRangeAnd] and [`speculative.RangeOr`][specRangeOr] terminate early if the final return value is known early (if any of the spawned predicates returns `false` for `RangeAnd`, or `true` for `RangeOr`).
* [`speculative.ErrRange`][specErrRange], [`speculative.ErrRangeReduce`][specErrRangeReduce], [`speculative.ErrIntRangeReduce`][specErrIntRangeReduce], [`speculative.ErrFloat64RangeReduce`][specErrFloat64RangeReduce], and [`speculative.ErrStringRangeReduce`][specErrStringRangeReduce] terminate early if any of the spawned tasks returns an error value different from `nil`.
* [`speculative.ErrRangeAnd`][specErrRangeAnd] and [`speculative.ErrRangeOr`][specErrRangeOr] terminate early both if the final return value is known early, or if any of the spawned tasks return a non-`nil` error value.

## 4. Panics

All of the functions from the [`parallel`][parallel] package described above also take care of dealing with panics: If one or more of the tasks spawned by a [`parallel`][parallel] function panics, the panic is recovered in the corresponding goroutine, and the [`parallel`][parallel] function then panics with the left-most of the recovered panic values.

The handling of panics is done left-to-right to ensure that the behavior is semantically similar to a corresponding sequential left-to-right execution, just as is the case with error values.

Hoever, functions in the [`speculative`][speculative] package may not propagate panics from one task in case they terminate early because of a known return value or a non-`nil` error value originating from a different task. See the documentations of the [`speculative`][speculative] functions for more precise details of the semantics.


[parallel]:    https://godoc.org/github.com/ExaScience/pargo/parallel
[speculative]: https://godoc.org/github.com/ExaScience/pargo/speculative
[sequential]:  https://godoc.org/github.com/ExaScience/pargo/sequential 

[Do]:     https://godoc.org/github.com/ExaScience/pargo/parallel#Do     "Do receives zero or more Thunk functions and executes them in parallel."
[ErrDo]:  https://godoc.org/github.com/ExaScience/pargo/parallel#ErrDo  "ErrDo receives zero or more ErrThunk functions and executes them in parallel."
[And]:    https://godoc.org/github.com/ExaScience/pargo/parallel#And    "And receives zero or more Predicate functions and executes them in parallel, combining return values with &&."
[ErrAnd]: https://godoc.org/github.com/ExaScience/pargo/parallel#ErrAnd "ErrAnd receives zero or more ErrPredicate functions and executes them in parallel, combining return values with &&."
[Or]:     https://godoc.org/github.com/ExaScience/pargo/parallel#Or     "Or receives zero or more Predicate functions and executes them in parallel, combining return values with ||."
[ErrOr]:  https://godoc.org/github.com/ExaScience/pargo/parallel#ErrOr  "ErrOr receives zero or more ErrPredicate functions and executes them in parallel, combining return values with ||."

[specErrDo]:  https://godoc.org/github.com/ExaScience/pargo/speculative#ErrDo  "ErrDo receives zero or more ErrThunk functions and executes them in parallel."
[specAnd]:    https://godoc.org/github.com/ExaScience/pargo/speculative#And    "And receives zero or more Predicate functions and executes them in parallel, combining return values with &&."
[specErrAnd]: https://godoc.org/github.com/ExaScience/pargo/speculative#ErrAnd "ErrAnd receives zero or more ErrPredicate functions and executes them in parallel, combining return values with &&."
[specOr]:     https://godoc.org/github.com/ExaScience/pargo/speculative#Or     "Or receives zero or more Predicate functions and executes them in parallel, combining return values with ||."
[specErrOr]:  https://godoc.org/github.com/ExaScience/pargo/speculative#ErrOr  "ErrOr receives zero or more ErrPredicate functions and executes them in parallel, combining return values with ||."

[Thunk]:        https://godoc.org/github.com/ExaScience/pargo#Thunk        "A Thunk is a function that neither receives nor returns any parameters."
[ErrThunk]:     https://godoc.org/github.com/ExaScience/pargo#ErrThunk     "An ErrThunk is a function that receives no parameters and returns an error value or nil."
[Predicate]:    https://godoc.org/github.com/ExaScience/pargo#Predicate    "A Predicate is a function that receives no paramaters and returns a bool."
[ErrPredicate]: https://godoc.org/github.com/ExaScience/pargo#ErrPredicate "An ErrPredicate is a function that receives no parameters and returns a bool, and an error value or nil."

[Range]:                 https://godoc.org/github.com/ExaScience/pargo/parallel#Range                 "Range receives a range, a batch count, and a RangeFunc function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[ErrRange]:              https://godoc.org/github.com/ExaScience/pargo/parallel#ErrRange              "ErrRange receives a range, a batch count, and an ErrRangeFunc function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[RangeAnd]:              https://godoc.org/github.com/ExaScience/pargo/parallel#RangeAnd              "RangeAnd receives a range, a batch count, and a RangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[ErrRangeAnd]:           https://godoc.org/github.com/ExaScience/pargo/parallel#ErrRangeAnd           "ErrRangeAnd receives a range, a batch count, and an ErrRangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[RangeOr]:               https://godoc.org/github.com/ExaScience/pargo/parallel#RangeOr               "RangeOr receives a range, a batch count, and a RangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[ErrRangeOr]:            https://godoc.org/github.com/ExaScience/pargo/parallel#ErrRangeOr            "ErrRangeOr receives a range, a batch count, and an ErrRangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[RangeReduce]:           https://godoc.org/github.com/ExaScience/pargo/parallel#RangeReduce           "RangeReduce receives a range, a batch count, a RangeReducer, and a PairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[ErrRangeReduce]:        https://godoc.org/github.com/ExaScience/pargo/parallel#ErrRangeReduce        "ErrRangeReduce receives a range, a batch count, an ErrRangeReducer, and an ErrPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[IntRangeReduce]:        https://godoc.org/github.com/ExaScience/pargo/parallel#IntRangeReduce        "IntRangeReduce receives a range, a batch count, an IntRangeReducer, and an IntPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[ErrIntRangeReduce]:     https://godoc.org/github.com/ExaScience/pargo/parallel#ErrIntRangeReduce     "ErrIntRangeReduce receives a range, a batch count, an ErrIntRangeReducer, and an ErrIntPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[Float64RangeReduce]:    https://godoc.org/github.com/ExaScience/pargo/parallel#Float64RangeReduce    "Float64RangeReduce receives a range, a batch count, a Float64RangeReducer, and a Float64PairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[ErrFloat64RangeReduce]: https://godoc.org/github.com/ExaScience/pargo/parallel#ErrFloat64RangeReduce "ErrFloat64RangeReduce receives a range, a batch count, an ErrFloat64RangeReducer, and an ErrFloat64PairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[StringRangeReduce]:     https://godoc.org/github.com/ExaScience/pargo/parallel#StringRangeReduce     "StringRangeReduce receives a range, a batch count, a StringRangeReducer, and a StringPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[ErrStringRangeReduce]:  https://godoc.org/github.com/ExaScience/pargo/parallel#ErrStringRangeReduce  "ErrStringRangeReduce receives a range, a batch count, an ErrStringRangeReducer, and an ErrStringPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."

[specErrRange]:              https://godoc.org/github.com/ExaScience/pargo/speculative#ErrRange              "ErrRange receives a range, a batch count, and an ErrRangeFunc function, divides the range into batches, and invokes the range function for each of these batches in parallel."
[specRangeAnd]:              https://godoc.org/github.com/ExaScience/pargo/speculative#RangeAnd              "RangeAnd receives a range, a batch count, and a RangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[specErrRangeAnd]:           https://godoc.org/github.com/ExaScience/pargo/speculative#ErrRangeAnd           "ErrRangeAnd receives a range, a batch count, and an ErrRangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with &&."
[specRangeOr]:               https://godoc.org/github.com/ExaScience/pargo/speculative#RangeOr               "RangeOr receives a range, a batch count, and a RangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[specErrRangeOr]:            https://godoc.org/github.com/ExaScience/pargo/speculative#ErrRangeOr            "ErrRangeOr receives a range, a batch count, and an ErrRangePredicate function, divides the range into batches, and invokes the range predicate for each of these batches in parallel, combining return values with ||."
[specErrRangeReduce]:        https://godoc.org/github.com/ExaScience/pargo/speculative#ErrRangeReduce        "ErrRangeReduce receives a range, a batch count, an ErrRangeReducer, and an ErrPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specErrIntRangeReduce]:     https://godoc.org/github.com/ExaScience/pargo/speculative#ErrIntRangeReduce     "ErrIntRangeReduce receives a range, a batch count, an ErrIntRangeReducer, and an ErrIntPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specErrFloat64RangeReduce]: https://godoc.org/github.com/ExaScience/pargo/speculative#ErrFloat64RangeReduce "ErrFloat64RangeReduce receives a range, a batch count, an ErrFloat64RangeReducer, and an ErrFloat64PairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."
[specErrStringRangeReduce]:  https://godoc.org/github.com/ExaScience/pargo/speculative#ErrStringRangeReduce  "ErrStringRangeReduce receives a range, a batch count, an ErrStringRangeReducer, and an ErrStringPairReducer function, divides the range into batches, and invokes the range reducer for each of these batches in parallel. The results of the range reducer invocations are then combined by repeated invocations of the pair reducer."

[RangeFunc]:              https://godoc.org/github.com/ExaScience/pargo#RangeFunc              "A RangeFunc is a function that receives a range from low to high, with 0 <= low <= high."
[ErrRangeFunc]:           https://godoc.org/github.com/ExaScience/pargo#ErrRangeFunc           "An ErrRangeFunc is a function that receives a range from low to high, with 0 <= low <= high, and returns an error value or nil."
[RangePredicate]:         https://godoc.org/github.com/ExaScience/pargo#RangePredicate         "A RangePredicate is a function that receives a range from low to high, with 0 <= low <= high, and returns a bool."
[ErrRangePredicate]:      https://godoc.org/github.com/ExaScience/pargo#ErrRangePredicate      "An ErrRangePredicate is a function that receives a range from low to high, with 0 <= low <= high, and returns a bool, and an error value or nil."
[PairReducer]:            https://godoc.org/github.com/ExaScience/pargo#PairReducer            "A PairReducer is function that receives two values and returns a result."
[RangeReducer]:           https://godoc.org/github.com/ExaScience/pargo#RangeReducer           "A RangeReducer is a function that receives a range from low to high, with 0 <= low <= high, and returns a result."
[ErrPairReducer]:         https://godoc.org/github.com/ExaScience/pargo#ErrPairReducer         "An ErrPairReducer is a function that receives two values and returns a result, and an error value or nil."
[ErrRangeReducer]:        https://godoc.org/github.com/ExaScience/pargo#ErrRangeReducer        "An ErrRangeReducer is a function that receives a range from low to high, with 0 <= low <= high, and returns a result, and an error value or nil."
[IntPairReducer]:         https://godoc.org/github.com/ExaScience/pargo#IntPairReducer         "An IntPairReducer is function that receives two int values and returns an int result."
[IntRangeReducer]:        https://godoc.org/github.com/ExaScience/pargo#IntRangeReducer        "An IntRangeReducer is a function that receives a range from low to high, with 0 <= low <= high, and returns an int result."
[ErrIntPairReducer]:      https://godoc.org/github.com/ExaScience/pargo#ErrIntPairReducer      "An ErrIntPairReducer is a function that receives two int values and returns an int result, and an error value or nil."
[ErrIntRangeReducer]:     https://godoc.org/github.com/ExaScience/pargo#ErrIntRangeReducer     "An ErrIntRangeReduce is a function that receives a range from low to high, with 0 <= low <= high, and returns an int result, and an error value or nil."
[Float64PairReducer]:     https://godoc.org/github.com/ExaScience/pargo#Float64PairReducer     "A Float64PairReducer is function that receives two float64 values and returns a float64 result."
[Float64RangeReducer]:    https://godoc.org/github.com/ExaScience/pargo#Float64RangeReducer    "A Float64RangeReducer is a function that receives a range from low to high, with 0 <= low <= high, and returns a float64 result."
[ErrFloat64PairReducer]:  https://godoc.org/github.com/ExaScience/pargo#ErrFloat64PairReducer  "An ErrFloat64PairReducer is a function that receives two float64 values and returns a float64 result, and an error value or nil."
[ErrFloat64RangeReducer]: https://godoc.org/github.com/ExaScience/pargo#ErrFloat64RangeReducer "An ErrFloat64RangeReduce is a function that receives a range from low to high, with 0 <= low <= high, and returns a float64 result, and an error value or nil."
[StringPairReducer]:      https://godoc.org/github.com/ExaScience/pargo#StringPairReducer      "A StringPairReducer is function that receives two string values and returns a string result."
[StringRangeReducer]:     https://godoc.org/github.com/ExaScience/pargo#StringRangeReducer     "A StringRangeReducer is a function that receives a range from low to high, with 0 <= low <= high, and returns a string result."
[ErrStringPairReducer]:   https://godoc.org/github.com/ExaScience/pargo#ErrStringPairReducer   "An ErrStringPairReducer is a function that receives two string values and returns a string result, and an error value or nil."
[ErrStringRangeReducer]:  https://godoc.org/github.com/ExaScience/pargo#ErrStringRangeReducer  "An ErrStringRangeReducer is a function that receives a range from low to high, with 0 <= low <= high, and returns a string result, and an error value or nil."

