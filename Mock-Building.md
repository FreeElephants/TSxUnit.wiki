For mock any object in tests use ObjectBuilder.  

Example: 

```
testWithMock() {
  let mockBuilded = this.getMockBuilder(YourMockedClassName);
  mockBuilder.stubMethodWithValue("getSomeValueMethodName", "foo");
  let someComputingMethodNameCallTimes = 0;
  mockBuilder.stubMethodWithFunc("someComputingMethodName", () => {someComputingMethodNameCallTimes++;});
  let mock: mockBuilded.getMock();
} 
```