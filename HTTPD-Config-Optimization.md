# Optimization - HTTPD Config File

The file frontend/server/conf/httpd.json should be used to configure the built-in HTTP server. An example configuration file is documented below.

```json
{
	"port": 443,
	"ssl": true,
	"sslKeyFile":"/etc/letsencrypt/live/example.com/privkey.pem",
        "sslCertFile":"/etc/letsencrypt/live/example.com/fullchain.pem",
	"host": "::",
	"extensions": [],
	"webroot": "./../",
	"logdir": "./logs",
	"libdir": "./lib",
	"extdir": "./ext",
	"confdir": "./conf",
	"accesslog": "./logs/access.log.json",
	"errorlog": "./logs/error.log.json",
	"indexfile": "index.html",
	"enableGZIPEncoding": true,
	"diskCache": {
		"refresh": 1000, 
		"dontCache": [".*\\.pdf"], 
		"maxSizeInMB": "1024", 
		"ignoreAfterMaxHits":10, 
		"autoUglifyJS": true, 
		"minifier": "uglify-js", 
		"autoMinifyHTML": true, 
		"autoMinifyCSS": true
	},
	"httpdHeaders": {
		"Server": "Monkshu HTTPD",
		"X-Frame-Options": "deny",
		"X-Content-Type-Options": "nosniff"
	},
	"mimeTypes" : {
		".html":	"text/html",
		".htm":		"text/html",
		".thtml":	"text/html",
		".css":		"text/css",
		".js":		"application/javascript",
		".json":	"application/json",
		".mjs":		"application/javascript",
		".page":	"text/plain",
		".otf":		"font/otf",
		".ttf":		"font/ttf",
		".pdf":		"application/pdf",
		".png":		["image/png", false],
		".jpg":		["image/jpeg", false],
		".jpeg":	["image/jpeg", false],
		".gif":		["image/gif", false],
		".md":		["text/markdown", true],
		".mp3":		["audio/mpeg", false],
		".svg":		"image/svg+xml",
		".dummy":   ["<put content mime type here>", "put true for compressable mime and false for not compressable"]
	},
	"restrictServerTree": true,
	"timeout": 120000
}
```

## Configuration/Parameters:

1. **port**- The port number to listen to
> * Example ports: 80, 443, 8080, 9090

2. **host** - This is the host IP or hostname to listen on. Both IPv6 and IPv4 are supported
> * 0.0.0.0 means all IPv4 
> * :: (double colon) means all IPv4 and IPv6


3. **extensions** - Server extensions, order matters as the server evaluates them in this order. This should be an array.
> * redirect 
> * proxy
> * diskcache

		
4. **webroot** - The directory path to the webroot directory. This is relative to the server directory in this example. The deployment model is one HTTP server per application, thus usually this should point to the root frontend tree which is whatever is the path to the frontend directory.

5. **proxies** - HTTP proxies, {{{1...n}}} mean the nth matching group, starting from index 1 for the first one
```json
"proxies": [
      {"http(.*)://localhost:8080/apps/test1/(.*)":"http{{{$1}}}://test1.monkshu.org:8080/apps/test1/{{{$2}}}"}
 ]
```

6. **redirects** - Redirects the user to a certain url or path. For example, the user access the http version of the url, he can be redirected to the https url
```json
{  
"redirects":[  
		{"^http://tekmonks.com/index.html$":"https://tekmonks.com/apps/tekmonks/index.html"},  
		{"^http://tekmonks.com/$":"https://tekmonks.com/apps/tekmonks/index.html"},  
		{"^http://tekmonks.com$":"https://tekmonks.com/apps/tekmonks/index.html"}  
	],  
}
```

7. **rewriteurl** -  URL rewrite (just path), {{{1...n}}} mean the nth matching group, starting from index 1 for the first one
```json
"rewriteurl": [
      {"/test1/(.*)":"/apps/test1/{{{$1}}}"}
 ]
```

8. **logdir** - The server logs directory

9. **libdir** - The path to the frontend/server/lib directory.

10. **extdir** - The extensions directory

11. **accesslog** -  The path to the access log which logs all web access requests

12. **errorlog** -  The path to the error log file

13. **indexfile** -  The index file name

14. **ssl** - Set to true for HTTPS

15. **sslKeyFile** - The path to key file for SSL

16. **sslCertFile** - The path to full chain file for SSL

17. **enableGZIPEncoding** - Everything will be gzip encoded if MIME supports it (see mime section)

18. **ipblacklistRefresh** - Refresh interval to re-read the IP blacklist, if ipblocker extension is enabled. Usually set to 5 or 10 seconds. Use conf/ipblacklist.json to add in blocked IPs. Note: add IPv6 in lowercase only.

19. **diskCache** - A subobject for disk caching
> * **_Refresh_** - the refresh rate of caching the disk in milliseconds
> * **_dontCache_** - array of regex of files that should be excluded from caching
> * **_maxSizeInMB_** - maximum size of disk cache in megabytes
> * **_ignoreAfterMaxHits_** - number of maximum tries to cache
> * **_autoUglifyJS_** - boolean to use the [uglify-js](https://www.npmjs.com/package/uglify-js) dependency
> * **_Minifier_** - dependency to use as javascript minifier (usually uglify-js as it is the recommended minifier), but it will use ‘[terser](https://www.npmjs.com/package/terser)’ if uglify-js is not present.
> * **_autoMinifyHTML_** - boolean to use the [html-minifier](https://www.npmjs.com/package/html-minifier) dependency. uglify-js
> * **_autoMinifyCSS_** - boolean to use the [clean-css](https://www.npmjs.com/package/clean-css) dependency

_Note: need to install dependencies mentioned via npm_

20. httpdHeaders - HTTP request or response that passes additional context and metadata about the request or response
> * **_Server_** - name of the server
> * **_X-XSS-Protection_** - a feature of Internet Explorer, Chrome and Safari that stops pages from loading when they detect reflected cross-site scripting (XSS) attacks
> * **_X-Frame-Options_** - response header can be used to indicate whether or not a browser should be allowed to render a page in a <frame>, <iframe>, <embed> or <object>
> * **_X-Content-Type-Options_** - a marker used by the server to indicate that the MIME types advertised in the Content-Type headers should be followed and not be changed.
> * **_Cache-Control_**  - holds directives (instructions) — in both requests and responses — that control caching in browsers and shared caches

21.  **mimeTypes** - A subobject mapping file extensions to Mime types returned by the server.

22.  **restrictServerTree** - A boolean for restricting the server to serve only within the webroot

23.  **timeout** -  Server timeout waiting for response


----------------------------------------


## Tekmonks Website HTTPD/Server Optimization

1. DiskCache parameter is not added on the httpd.json file from the repository, so we need to set manually and hard code the disk cache configuration


* Need to install the following via npm
> * [uglify-js](https://www.npmjs.com/package/uglify-js)
> * [html-minifier](https://www.npmjs.com/package/html-minifier)
> * [clean-css](https://www.npmjs.com/package/clean-css)
> * [terser](https://www.npmjs.com/package/terser)




