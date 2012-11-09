## Common
With any reverse proxy setup you would probably want to change the path someone uses to access Kiwi. The default path is /kiwi/ but this may be changed in the config file under `conf.http_base_path`.

You may switch `/kiwi` anywhere in this document for the path you specify in your config.

Make sure to whitelist any proxy servers! This done by adding the address of your proxy connections to `conf.http_proxies`. Any unlisted connections attempting to specify the clients real-ip will be forcefully rejected.

Most, if not all reverse proxies will be far slower than connecting directly to a kiwi server. This is in part due to websockets not being supported by many proxies as of yet. Clients will be forced to poll the kiwi server for new data instead of being sent new data directly.


## Apache mod_proxy
Assuming you have mod_proxy setup and working, people have got it working with the following as a guideline:

    ProxyVia On
    ProxyRequests Off
    ProxyPass /kiwi/ http://localhost:7778/kiwi/
    ProxyPassReverse /kiwi/ http://localhost:7778/kiwi/
    ProxyPreserveHost on


## Cloudflare
Make sure caching is **disabled** for your Kiwi URL. The addresses to use in `conf.http_proxies` can be found at https://www.cloudflare.com/ips