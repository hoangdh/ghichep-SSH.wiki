## Vài mẹo với SSH

### Thực thi một hàm thông qua SSH trong Bash Shell

```
#!/bin/bash

test="abc"
function_hello()
{
	host=$(hostname -I | awk {'print $1'} | cut -d'.' -f3-)
	echo "Hello, $(whoami) + $host, $1"
	exit 0
}

ssh -p2234 -o "SendEnv test" hoangdh@10.10.10.10 "$(typeset -f function_hello); function_hello $test"
```