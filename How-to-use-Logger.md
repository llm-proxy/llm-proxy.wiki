# Setup
How to setup Logger:
1. Import pre-configured logger
```python
from llmproxy.utils.log import logger
```
2. Custom Name logger
```python
from llmproxy.utils import log
logger = log.getLogger("name_of_logger_instance")
```



# Usage
How to use Logger:
```python
logger.<logging-level>("message")
Example: logger.error(e.args[0])
```



Reference: https://docs.python.org/3/howto/logging.html