# Install software

* Git: https://help.github.com/en/articles/set-up-git
  * Also set up SSH authentication
* Java (JDK 8): https://adoptopenjdk.net/
* sbt: https://www.scala-sbt.org/release/docs/Setup.html
* Eclipse: https://www.eclipse.org/

# Get the code

Check out a branch with your initials and a word or two describing your work. I'll use `csh-my-feature` in the descriptions.

In a terminal, change to your home directory, or whichever directory you want to hold your project. Run the following commands, but remember to use your branch name.

```
git clone ssh://git@github.com/cayhorstmann/ltihub.git
cd ltihub
git branch csh-my-feature 
git checkout csh-my-feature
sbt eclipse
sbt compile
```

Then start Eclipse and import the project in the `ltihub` directory. 

# TODO Configure iLearn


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
git branch csh-my-feature
git pull
sbt run
```

Now connect to your instance of LTIHub from iLearn. You should see any logging messages in the terminal window.

# TODO Stackdriver logging






