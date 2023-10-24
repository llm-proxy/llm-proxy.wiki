# Setup
How to setup Logger:
1. Import pre-configured logger
```python
from llmproxy.utils.log import logger
```
2. Setup Custom Name logger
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
- Note: There are other ways to use the logger, but avoid doing so to keep the codebase consistent

Reference: https://docs.python.org/3/howto/logging.html