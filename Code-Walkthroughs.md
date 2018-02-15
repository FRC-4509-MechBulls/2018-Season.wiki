# Code Walkthroughs
### `command.execute()` returns false

~~~
         Scheduler                              Command

runs command  ----------------------->
                            <---------  run checks isCanceled and returns false
removes command from table
frees requirements
runs command.removed()  ------------->
                                        runs interrupted() if cancelled, otherwise runs end()
                                        sets all status variables to false
~~~