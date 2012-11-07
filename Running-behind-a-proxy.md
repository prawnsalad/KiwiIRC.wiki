## Common
With any reverse proxy setup you would probably want to change the path someone uses to get to Kiwi. The default is /kiwi/ but this may be changed in the config file under `conf.http_base_path`.

You may switch `/kiwi` anywhere in this document for the path you specify in your config.


## Apache mod_proxy
Assuming you have mod_proxy setup and working, people have got it working with the following as a guideline:

    ProxyVia On
    ProxyRequests Off
    ProxyPass /kiwi/ http://localhost:7778/kiwi/
    ProxyPassReverse /kiwi/ http://localhost:7778/kiwi/
    ProxyPreserveHost on