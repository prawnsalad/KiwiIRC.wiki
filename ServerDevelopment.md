_Based on the backbone_ui branch, /server/_

### ToDo
1. Reverse proxy support
2. Control input switch from STDIN to socket in (for deamon support)
3. Deamon + forground running support
4. Change the config 'secure' to 'ssl'
5. Rehash support
6. Remove keys from repo
7. Get the quit messages from the config
8. Is socketio.trigger() always worthy of destroying the client? (client.js:145)
9. Static file server to be updated with new code in current server codebase
10. Remove hardcoded socket.io resource url, get and set this from config
11. Implement the config.max_client_conns setting
12. Implement passing of the clients IP via the 'realname' in IRC
13. Change config file to standard ini file format
14. Remove event bindings on IRC connections

### Naming conventions (To match with the rest and previous of Kiwi codebase)
1. Filename to match the object/class name (ie. weblistener.js for WebListener)
2. Treat acronyms in object names as words (HttpHandler instead of HTTPHandler)
3. Variables to be lowercase, _ delimited word
4. Function names to be camelCase, starting with lowercase
5. Class names to be CamelCase, starting with uppercase
6. When using 'var name = this;', stick to 'var that = this;' unless nested
