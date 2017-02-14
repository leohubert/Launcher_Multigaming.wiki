For show popup modal you need to return withError()
and you need to pass an array in this function.

Norm of this array:



```
["default" => [
  "type" => "popup",  // Two type are available ( popup, default)
  "message" => "Your error message", //This is the message of your error
  "" => ""
]]
```