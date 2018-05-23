### Similar URLs are not detected

An error may occur stating *'There are currently 0 similar URLs in the knowledge graph'*. However, you have already scanned many request. You can try the options below to resolve/debug the problem.

* Make sure the status of GraphWave is *'enabled'*
* Make sure the *'minimum edge threshold'* option is set to the correct value. If the value is too high it will take long before similar requests are detected. If the value is too low many false positives will occur.
* If you are spidering using the proxy, make sure you have disabled all caching in your browser. It could occur that HTTP request are cached and therefore return a *'304 Not Modified'*, without any content. Without any content in the response, GraphWave is unable to detect similar requests.