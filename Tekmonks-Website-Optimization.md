## Tekmonks Website HTTPD/Server Optimization

1. DiskCache parameter is not added on the httpd.json file from the repository, so we need to set manually and hard code the disk cache configuration

```json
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
```

* Need to install the following via npm
> * [uglify-js](https://www.npmjs.com/package/uglify-js)
> * [html-minifier](https://www.npmjs.com/package/html-minifier)
> * [clean-css](https://www.npmjs.com/package/clean-css)
> * [terser](https://www.npmjs.com/package/terser)

<br/> <br/>
2. Update ports for frontend and backend accordingly. The ports are documented in [CloudFlare Config for Monkshu](https://github.com/TekMonksGitHub/monkshu/wiki/Cloudflare-changes-for-Monkshu)


| HTTP Ports       | HTTPS Ports    |
|------------------|----------------|
|80 (Redirection)  | 443 (Frontend) |
|8080              | 2053           |
|8880              | 2083           |
|2052              | 2087           |
|2082              | 2096           |
|2086              | 8443 (Backend) |
|2095              |                |

<br/> <br/>
3. Add a redirection server that runs on port 80. <br>
> _Note: If DNS is pointed to server and no redirection server is set up, Cloudflare will produce an error 521 (Web server is down) when accessing http://tekmonks.com_ <br>

To add a redirection server, <br>
&nbsp;1. Go to ```monkshu/frontend``` and create a copy of the server folder. <br> <br>
&nbsp;&nbsp;&nbsp; a. Run this command to create a copy of the server folder with a different name
```
cp -r server server1
```

&nbsp;&nbsp;&nbsp; b. Edit the httpd.json file inside the new server (server1 in this case) and add/update these parameters
> * port
> * extensions
> * redirects
> * ssl

```
{
   "port": 80,
   "extensions": ["redirect"],
   "redirects":[
         {"^http://tekmonks.com/index.html$":"https://tekmonks.com/apps/tekmonks/index.html"},
         {"^http://tekmonks.com/$":"https://tekmonks.com/apps/tekmonks/index.html"},
         {"^http://tekmonks.com$":"https://tekmonks.com/apps/tekmonks/index.html"}
    ],
    "ssl": false,
}
```

4. In relation to the CORS issue encountered, the issue occurred in the `expandIPv6Adrress` function of `backend/server/lib/utils.js`. This error stops the backend server from running thus producing CORS errors when APIs are requested.

*  Solution: Changed host parameter in backend httpd.json configuration from `::` to `0.0.0.0`
