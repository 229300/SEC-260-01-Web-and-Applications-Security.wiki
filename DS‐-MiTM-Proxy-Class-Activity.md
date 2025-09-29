1. Run the proxy on Kali with no options:

mitmproxy

2. Configure Windows 10 to use Kali as a proxy

* Open Internet Explorer
* Click the gear icon (Tools) → Internet options
* Click the Connections tab 
* Click LAN settings (near bottom)
* Under Proxy server, check Use a proxy server for your LAN
* In Address, enter your Kali VM IP (10.0.17.21). In Port, enter 8080
* Click OK, then OK again to close Internet Options
* Settings → Network & Internet → Proxy → Manual proxy setup → Use a proxy server → enter IP and 8080 → Save

**NOTE: This process is being done manually for the purposes of demonstration of this lab.  However, malicious software can modify the configuration files for Firefox and inject their own Proxies IP address.   Also, keep in mind, that we’re only modifying the proxy for the web browser.  Almost all applications support using proxies**

3. 
