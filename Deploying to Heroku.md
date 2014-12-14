Deploying your build to heroku is a good way to share your work with others. Deploying to heroku with LocalSupport now requires an extra step because we use bower. For a ruby app to use bower on heroku, it needs run two installations: first a node.js installation, and then a ruby installation. To enable this, you need to tell your heroku remote to use multiple buildpacks.

```
heroku config:add BUILDPACK_URL=https://github.com/ddollar/heroku-buildpack-multi.git --app <your heroku remote name>
```
This will cause heroku to detect the buildpacks referenced in `.buildpacks`, and to run the node.js installation before the ruby installation.


A list of deployed servers showcasing Local Support is at the Agile Ventures site:

* http://www.agileventures.org/projects/localsupport/documents/heroku-sites

***
[Previous (Remote Pair Programming Strategy)](Remote-Pair-Programming-Strategy) ::: [Next (Future Plans)](Future-Plans)
***
[Return to Top (Project Overview)](Project-Overview)