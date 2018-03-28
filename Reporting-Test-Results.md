Each test should report its result. If you did 4 tests and 2 of them failed you have to report that you have 2 passed and 2 failed tests. We do this so we don't have to read through the whole test output to see if it passes.

## How to do that?
Each test should return a TestResult structure. You can create a TestResult structure using the following function:
```C
/**
 * @author Igor Rinkovec
 * @brief Returns the amount of successful and failed tests.
 * @param successfulAmount amount of successful tests
 * @param failedAmount amount of failed tests
 * @return TestResult
 */
TestResult TEST_result(int successfulAmount, int failedAmount);
```
So in the example I gave before I would call this at the end of the function:  
```C
// successful and failed are defined somewhere above and count successful and failed tests
return TEST_result(successful, failed);
```

## Came here because of the warning message in the output?
If your test returns `TEST_result(0, 0)` that means the test result is still not implemented. It could be really easy to do it in your example or really hard. I haven't bothered doing it for all tests so **please do it** yourself!

All you have to do is create some vars to count the successful and failed tests and then return those numbers. The testing library will take care of the messages that appear in the output.