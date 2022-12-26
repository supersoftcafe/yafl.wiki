>
> Module Test
> 
> # Import modules so that you don't have to refer to members using their fully qualified names.
> import System
> 
> # Types of values are inferred from context.
> let value = 27
> 
> # Parameters and return types are inferred from context.
> fun addTwenty(n) => n + 20

# '&' literally means that the expression written out for this parameter at the call site
# must be converted to a lambda, and the parameter is a callable. It's shorthand convenience
# for lazy evaluation. Take care to only evaluate once though, as there is no memoization.
fun onlyIf(condition, &ifTrue, &ifFalse) => condition ? ifTrue : ifFalse
fun usOnlyIf(a) => onlyIf(whatIf(), timeConsumingTrueResult + 2, timeConsumingFalseResult.subResult())

# Fully qualified names can be used.
let number: System::Int32 = 200

#
