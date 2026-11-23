###  Download the new version of WebAwesome
Open a cmd window in a folder(1), run `npm install @awesome.me/webawesome@latest`
### Copy WebAwesome to the wwwroot folder
In your folder(1), copy content of node_modules\@awesome.me\webawesome\dist-cdn to the wwwroot/webawesome-&lt;version&gt; folder
### Change path to new webawesome-&lt;version&gt; folder
- [ ] Go to `InternalPaths.cs` and change the `BaseWebAwesomePath` to the new folder
- [ ] Go to `RoarUI.lib.module.js and update the paths.
### Delete the old webawesome-&lt;version&gt; folder