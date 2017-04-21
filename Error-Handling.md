zaf classifies program errors  to two categories: logic errors and runtime errors.

Logic errors are mistakes in the code. For example, index out of range;  dereferencing a null pointer; passing in an invalid argument; or executing a code branch which should not be executed, etc. These errors can be fixed by modifying the code.

Runtime errors are generated from external and are unexpected.  For example, opening a file fails; or calling a third party API returns a failure error code, etc. Most  runtime errors can not be fixed, and they should be proper handled or simply ignored.

zaf uses different strategy against these two category errors.

For logic errors, zaf doesn’t check for them because they are fixable. So logic errors would cause undefined behavior - sometimes every thing is alright, but sometimes a crash happens. In most cases, however, zaf uses assertions to help finding logic errors.

For runtime errors, zaf uses `std::error_code` to represent. Every function that may generate runtime error has an output parameter which type is `std::error_code`, regardless of whether the function has return value or not. For example:
```cpp
//A function with return value.
SolidColorBrush CreateSolidColorBrush(const Color& color, std::error_code& error_code);

//A function without return value.
void EndDraw(std::error_code& error_code);
```

When a runtime error occurs, the argument `error_code` contains a concrete error code information. If the function has return value, a default value would be returned, such as a 0, a null pointer or an empty container, depending on the function definition.

`zaf::IsSucceeded` function should be used to determine whether `error_code` contains error. Because `error_code` may contain a `HRESULT` value, which may indicate success even if it is not 0. `zaf::IsSucceeded` checks for this situation.

However, it is inconvenient that an additional argument must be passed in when we calling these functions every time. Besides, we indeed want to ignore the error in some cases. Therefore, all these functions have overload versions without `std::error_code`. For example:
```cpp
//A function with return value.
SolidColorBrush CreateSolidColorBrush(const Color& color);

//A function without return value.
void EndDraw();
```

When a runtime error occurs, an assertion would be used to alert. At the meanwhile, the function with return value would returns a default value. A caller can determine whether the function succeeds according to an unexpected return value.

There is no rule to decide which overload function should be used, it depends on the actual case.

At last, zaf doesn’t encourage using exception. zaf wouldn’t throw any exception, nor catch any exception.