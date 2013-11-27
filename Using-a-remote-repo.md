#### 1. Create a remote app

Here I'm using a blank test repo.  
![remote](http://i.imgur.com/fw5tyyR.png)

#### 2. Make sure the pod web service is up

![web](http://i.imgur.com/vpqthAT.png)

#### 3. Setup github remote hook

Goto your repo -> Settings -> Service Hooks, and add a hook to pod's web service:

![hook](http://i.imgur.com/xXpWxyr.png)

#### 4. Push and profit

If you push to the GitHub repo, your remote app will fetch everything, hard reset to the head of the branch it's tracking, then restart itself. If things go wrong, check `~/.pm2/logs/pod-web-interface-err.log` and `~/.pm2/logs/pod-web-interface-out.log`.