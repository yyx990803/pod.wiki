#### 0. Add your SSH key to GitHub

If you haven't done so already: https://help.github.com/articles/generating-ssh-keys/

#### 1. Create a remote app

Here I'm using a blank test repo.  
![remote](http://i.imgur.com/fw5tyyR.png)

#### 2. Make sure the pod web service is up

![web](http://i.imgur.com/0Hsg52I.png)

#### 3. Setup github remote hook

Goto your repo -> Settings -> Service Hooks, and add a hook to pod's web service:

![hook](http://i.imgur.com/xXpWxyr.png)

Only the `application/json` Content Type is supported (it is selected by default). Otherwise you will get `TypeError: Cannot read property &#39;links&#39; of undefined` with a 500 error returned by the server.

Also note that pod does not handle the initial ping event that GitHub sends out, and will respond with a 500 error and and a body starting with `TypeError: Cannot read property &#39;length&#39; of undefined`, but it should still work properly for push events.

#### 4. Push and profit

If you push to the GitHub repo, your remote app will fetch everything, hard reset to the head of the branch it's tracking, then restart itself. If things go wrong, check `~/.pm2/logs/pod-web-service-err.log` and `~/.pm2/logs/pod-web-service-out.log`.

Several things to note:

- By default the remote app tracks the master branch only. If you want to change that, add a "branch" field in the pod config for that app.
- You can skip a restart by adding `[pod skip]` in your commit message.