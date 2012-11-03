To make it easier navigating throughout the codebase we try to adhere to certain naming conventions.

1. Filename to match the object/class name in lowercase (weblistener.js for WebListener)
2. Treat acronyms in object names as words (`HttpHandler` instead of `HTTPHandler`)
3. Variables to be lowercase, _ delimited word (`my_var`)
4. Function names to be camelCase, starting with lowercase (`myFunction`)
5. Class names to be CamelCase, starting with uppercase (`MyClass`)
6. When using `var name = this;`, stick to `var that = this;` unless nested