# Install software

* Git: https://help.github.com/en/articles/set-up-git
  * Also set up SSH authentication
* Java (JDK 8): https://adoptopenjdk.net/
* sbt: https://www.scala-sbt.org/release/docs/Setup.html
* Eclipse: https://www.eclipse.org/

# Get the code

Check out a branch with your initials and a word or two describing your work. I'll use `ch-my-feature` in the descriptions.

In a terminal, change to your home directory, or whichever directory you want to hold your project. Run the following commands, but remember to use your branch name.

```
git clone ssh://git@github.com/cayhorstmann/ltihub.git
cd ltihub
git branch ch-my-feature 
git checkout ch-my-feature
sbt eclipse
sbt compile
```

Then start Eclipse and import the project in the `ltihub` directory. 

# Configure iLearn

Log into iLearn and visit the CodeCheck Dev course. Click the Edit button. Add an activity or resource. 

Follow the directions in the LTIHub description at http://horstmann.com/ltihub/#moodle under Moodle. 

Be sure to pick YOUR LTI instance, `https://play.codecheck.ws/lti-ch/assignment` if your initials are `ch`. 

You should have been given a consumer key/shared secret. Use those. Click on Save Assignment, then view the assignment. You should be given the configuration screen. You can safely use those two sample question URLs.

# Coding process

Make whatever changes you like in Eclipse. When you are done, run the following git commands in the `ltihub` directory:

```
git commit -a -m "A description of your change"
git push
```

On the server, as user `ubuntu`, do this:

```
sudo systemctl stop ltihub.service
cd ~/ltihub
git branch ch-my-feature
git pull
sbt run
```

Now connect to your instance of LTIHub from iLearn. You should see any logging messages in the terminal window.

# TODO Debugging in the browser

# TODO Stackdriver logging








