## Logical  
Logical operation functions.

```csharp
// register when creating the registry
new FunctionsRegistry().AddLogical();
// or afterwards using the Evaluator instance
evaluator.FinctionsRegistry.AddLogical();
```    

|name|parameters|description
|--|--|--|
|GreaterThan|x, y|Returns 1 if `x` is grater than `y`, 0 otherwise. 
|GreaterThanOrEqual|x, y|Returns 1 if `x` is grater than or equal to `y`, 0 otherwise. 
|LessThan|x, y|Returns 1 if `x` is less than `y`, 0 otherwise.
|LessThanOrEqual|x|Returns 1 if `x` is less than or equal to `y`, 0 otherwise. 
|EqualTo|x, y|Returns 1 if `x` is equal to `y`, 0 otherwise. 
|NotEqualTo|x, y|Returns 1 if `x` is not equal to `y`, 0 otherwise. 
|Not|x|Returns 1 if `x` is 0, 1 otherwise.
|Between|x, y, z|Returns 1 if `x` is grater than `y` and less than `z`, 0 otherwise. 
|BetweenLeftInclusive|x, y, z|Returns 1 if `x` is grater than or equal to `y` and less than `z`, 0 otherwise. 
|BetweenRightInclusive|x, y, z|Returns 1 if `x` is grater than `y` and less than or equal to `z`, 0 otherwise. 
|BetweenInclusive|x, y, z|Returns 1 if `x` is grater than or equal to `y` and less than or equal to `z`, 0 otherwise. 
|Or|x, y|Returns 1 if any of `x`, `y` is different than 0, 0 otherwise.
|Or|x, y, z|Returns 1 if any of `x`, `y`, `z` is different than 0, 0 otherwise.
|And|x, y|Returns 1 if all of `x`, `y` are different than 0, 0 otherwise.
|And|x, y, z|Returns 1 if all of `x`, `y`, `z` are different than 0, 0 otherwise.
|If|x, y, z|Returns `y` if `x` is different than 0, `y` otherwise.


## Math  
Some methods from `System.Math`.

```csharp
// register when creating the registry
new FunctionsRegistry().AddMath();
// or afterwards using the Evaluator instance
evaluator.FinctionsRegistry.AddMath();
```  

|name|parameters|description
|--|--|--|
|Min|x, y|Returns the smaller of two decimal numbers.
|Min|x, y, z|Returns the smallest of three decimal numbers.
|Max|x, y|Returns the larger of two decimal numbers.
|Max|x, y, z|Returns the largest of three decimal numbers.
|Round|x|  Rounds a decimal value to the nearest integral value.
|Round|x, y|Rounds a decimal value to a specified number of fractional digits.
|Floor|x|Returns the largest integer less than or equal to the specified decimal number.
|Ceiling|x| Returns the smallest integral value that is greater than or equal to the specified decimal number.
|Abs|x| Returns the absolute value of a decimal number.
|Pow|x, y|Returns a specified number `x` raised to the specified power `y`.
|Sqrt|x|Returns a positive square root of `x`.


