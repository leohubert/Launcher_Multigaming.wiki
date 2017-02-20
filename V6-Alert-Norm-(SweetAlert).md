For show popup modal you need to return withError()
and you need to pass an array in this function.

Norm of this array:



```
 ['alert' =>
    [
        'type' => 'popup',  //Two type are available ('popup' and 'default') 
        'title' => 'An title of your message',
        'message' => 'An message of your error or success message',
        'style' => 'error' //You need to make ('error' for error message, 'success' for success message, 'warning( for warning message)
    ]
]
```