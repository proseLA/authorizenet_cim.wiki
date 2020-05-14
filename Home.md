notes:

wholesale changes based on date:
```
find -mtime -9 -type f | xargs perl -pi -e 's/ version 2.0/ version 2.1/g'
```

