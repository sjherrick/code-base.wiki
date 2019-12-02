# Logging

## Basic logger

```
import logging

logging.basicConfig(format='%(name)s - %(levelname)s - %(message)s')

logger = logging.getLogger(__name__)
logger.setLevel(logging.INFO)

logger.info('hello')
```
Result:
```__main__ - INFO - Info: hello```

## Docs
Python Doc: https://docs.python.org/3/howto/logging.html

More complex project structure: https://stackoverflow.com/questions/50714316/how-to-use-logging-getlogger-name-in-multiple-modules