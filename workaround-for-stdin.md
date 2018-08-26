### Possibility to test simple interactive scripts

Let's say you have a simple script that uses stdin (descriptor 0). There is a possibility to create parent script (test.sh) and call your script (test2.sh) with predefined input.

**test.sh** - redirects "y\n":
```shell
#!/bin/bash

source ./test2.sh arg1 <<EOF
y

EOF

```

**test2.sh** - consumes redirected input, while debugging:
```shell
#!/bin/bash

read -p "Are you sure? " -n 1 -r
echo    # (optional) move to a new line
if [[ $REPLY =~ ^[Yy]$ ]]
then
    echo "success $1"  # prints success arg1 
fi
```