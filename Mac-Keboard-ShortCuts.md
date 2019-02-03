
**"Command + Shift + Period(Dot Key)"** to instantly toggle to show hidden files   
**"Command + K"** To clear screen in iTerm  
**"Command + Shift + 4"** For taking screen snapshot  

**ls /Volumes** - Will show all the drives as like C, D drive in Windows  
Commands to go to MyDrive
```bash
cd /Volumes/MyDrive
```

## Solutions

## On running java application from the eclipse, a java icon is appearing in the mac dock, and on stop running the icon is going  away. So for not showing the icon in the dock please add this line in jre setup of your eclipse.  
```bash
-Dapple.awt.UIElement=true
```

[[https://github.com/silvermoon2006/images/blob/master/mac/jre_definition.png]]

## when you are getting the following error like node-sass

```console
> ionic-app-scripts serve --address 0.0.0.0 --port 8100 --livereload-port 35729 --dev-logger-port 53703 --nobrowser
[app-scripts] /Volumes/MyDrive/Angular/iManager/node_modules/node-sass/lib/binding.js:15
[app-scripts]       throw new Error(errors.missingBinary());
[app-scripts]       ^
[app-scripts] Error: Missing binding /Volumes/MyDrive/Angular/iManager/node_modules/node-sass/vendor/darwin-x64-57/binding.node
[app-scripts] Node Sass could not find a binding for your current environment: OS X 64-bit with Node.js 8.x
[app-scripts] Found bindings for the following environments:
[app-scripts]   - Windows 64-bit with Node.js 8.x
[app-scripts] This usually happens because your environment has changed since running `npm install`.
[app-scripts] Run `npm rebuild node-sass --force` to build the binding for your current environment.
[app-scripts]     at module.exports (/Volumes/MyDrive/Angular/iManager/node_modules/node-sass/lib/binding.js:15:13)
[app-scripts]     at Object.<anonymous> (/Volumes/MyDrive/Angular/iManager/node_modules/node-sass/lib/index.js:14:35)
[app-scripts]     at Module._compile (module.js:652:30)
[app-scripts]     at Object.Module._extensions..js (module.js:663:10)
[app-scripts]     at Module.load (module.js:565:32)
[app-scripts]     at tryModuleLoad (module.js:505:12)
[app-scripts]     at Function.Module._load (module.js:497:3)
[app-scripts]     at Module.require (module.js:596:17)
[app-scripts]     at require (internal/module.js:11:18)
[app-scripts]     at Object.<anonymous> (/Volumes/MyDrive/Angular/iManager/node_modules/@ionic/app-scripts/dist/core/bundle-components.js:6:16)
```

Use the below command to resolve the issue:
```bash
npm rebuild node-sass
```
// Active internet Connections:
netstat -tlpn

## put index.html at the below location

/home/monirul/public_html

## How to inspect XML files in a terminal

You can use xmllint to pretty-print ugly XML files on your terminal. Just say:

Copy
xmllint --format file.xml

That will restructure containers nicely into individual sections with proper indentation.\
Note that it will automagically work on gzipped XML files!

To write pretty output to a new file, just use the -o switch (short for --output):

Copy
xmllint --format file.xml -o pretty_file.xml



## I've been reading on many sites how to use iptables to reroute one port to another in Linux. For instance, rerouting port 80 to 8080 would look like this...

iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to 8080

My concern is, what if I change my mind? I haven't read anywhere that gives syntax for correcting it. I assume there is a (simple?) way to do it, but I'm too new at Linux to intuitively figure out how to restore port 80 to its original behavior without reinstalling the OS.

So the solution is below:
To add:
```bash
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to 8080
```
Notice the -A? it means add.

To remove:
```bash
iptables -t nat -D PREROUTING -p tcp --dport 80 -j REDIRECT --to 8080. 
```
Notice the -D? it means delete.  


sudo find / -name webapps






## To restart apachee server:

sudo systemctl restart httpd.service


## Find the location of files with extention key

find / -type f -name *.key
