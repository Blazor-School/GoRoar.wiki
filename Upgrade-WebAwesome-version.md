###  Download the new version of WebAwesome
Open a cmd window in a folder(1), run `npm install @awesome.me/webawesome`
### Copy WebAwesome to the wwwroot folder
In your folder(1), copy content of node_modules\@awesome.me\webawesome\dist-cdn to the wwwroot/webawesome-<version> folder
### Change path to new webawesome-<version> folder
Go to InternalPaths.cs and change the `BaseWebAwesomePath` to the new folder
### Delete the old webawesome-<version> folder