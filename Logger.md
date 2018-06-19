This article describes using the logger. A reference to the logger can be obtained by calling getLogger() on [the monochrome instance](https://github.com/mistval/monochrome/wiki/The-monochrome-object).

The logger has the following functions.

### logSuccess(title, description)

Log a green success message to stdout and the log file.

**title** (required): The title for the log message (should be short, could just use 'SUCCESS' if you don't have any better ideas.  
**description** (required): The message to log.

### logFailure(title, description, error)

**title** (required): The title for the log message (should be short, could just use 'FAILURE' if you don't have any better ideas.  
**description** (required): The message to log.  
**error** (optional): If an Error was thrown, you can optionally pass it in and its stack trace will be logged.