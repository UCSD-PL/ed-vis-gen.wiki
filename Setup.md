Here are instructions to get the code working on your computer (based on instructions originally written by John Sarracino).

EDDIE depends on scala, sbt, node.js, a number of npm libraries, typescript, and cassowary.

## Install scala/sbt/node.js
Install scala, sbt, and node.js, following the instructions on their websites. I recommend using your OS's package manager, either [homebrew](http://brew.sh/) on Macs or apt on linux. (Note, if you're on a Mac, you might need to install homebrew before you can use it.)

For a mac:
```
brew update
brew install scala
brew install sbt
brew install node
```

[Here are the step](https://stackoverflow.com/questions/11284634/upgrade-nodejs-to-the-latest-version-on-mac-os) that I (Ben) did on a Mac that already had homebrew and node:
```
brew update
brew upgrade node
brew link --overwrite node
npm install -g npm
```

Note: I first did `chown -R $USER /usr/local` because my permissions were a bit messed up.

Note: I had to run `brew link --overwrite node` because I (think) I had a previously installed non-homebrew version of node.

## Install Typescript
```
npm install -g typescript
```
## Get the EDDIE code
   1. Clone EDDIE to a stable place on your computer (i.e., not `tmp`): `git clone https://github.com/UCSD-PL/ed-vis-gen`
   1. Change to the `develop` branch: 
```
cd ed-vis-gen
git checkout develop
```

## Install Cassowary
Unfortunately, we can't use npm's version of cassowary and instead must build it locally and tell npm to link it. 

   1. Clone cassowary to a stable place on your computer (i.e., not `tmp`): `git clone https://github.com/slightlyoff/cassowary.js/`
   1. Add cassowary to homebrew by running the following commands:
      1. `cd <directory-of-cassowary-code>`
      1. `npm link`
      1. `cd <directory-of-eddie-code>`
      1. `npm link cassowary`



## Set up EDDIE's dependencies
In the `ed-vis-gen` directory, run the following command: `npm run-script initialize`

**Note: I (Ben) had to also run `npm install -g browserify` before I could get the tool to build. Is this something we could add to the initialize script?**

## Building/running:
To build the tool, run "npm run-script build". This will run tsc, browserify,
and several rsyncs, and will place everything in new/target/. Also, run "sbt ~container:start" in a new terminal tab. If you open
new/target/html/index.html with chrome, you should see EDDIE. Firefox should work
as well, but safari is broken because they don't support ES6. I haven't tested
IE/Edge and don't intend to unless I have to :).

## Directory structure:
Ask John about it when we meet. The directories "src/model", "src/view", 
"src/controller", "src/static/html/", and "src/util" contain stuff worth looking
at: of particular interest are "src/main.ts" and "src/static/html/index.html"/
"src/static/html/style.css", as they're the most visible code. 

Two things to keep in mind:

1) the typescript compiler (tsc) puts the javascript translation of a typescript
file in place e.g. after running tsc, "src/main.js" is the translation of 
"src/main.ts".

2) changes to src files aren't reflected until you run "npm run-script build".