## How it works.

### Initialise

```
my $OS=$^O;
my %config;
$workingDirectory="$ENV{HOME}/PerlChallenges";
print "Starting EZPWC \n";
loadConfig();
```

Gets operating system, initialises %config which store settings. and sets working directory.  Prints out starting message.

### Set up directory `setupDirectory();`
Sets up a working directory if it does not exist, and cds into that directory.  Change the $workingDrectory to set up a different location.  This directory is created if not already present.  a Config file is loaded, or if one does not exist a new one with reasonable defaults is created.

### Set up user's github account `setupGithub();`     
At first run a user Github account is set, and checked for existence.  This may be skipped, but means that forks and clones are not made.  If user does not have a Github account, the user is directed to to Github.com to create one.

### Set up fork `makeFork();`
Once the account is setup, the user's github is examined to see if a fork has been made, if not, the user is directed to the website to make a fork.

### Clone `clone();`
A git clone is made in the working directory if one does not already exist.
This contains all files in the fork, and is the local image of the fork

### Setup Upstream `addUpstream();`
Subsequent runs requires syncing with the master. So identify that upstream has been set up...

### Fetch upstream `fetchUpstream();`
...and fetch the upstream changes, updating the local clone.
![Upstream](https://github.com/saiftynet/EZPWC/blob/master/.images/EZPWC%20Fetching%20upstream.png)

### Get Challenges  `getChallenges();`  
This loads the blog and tries to find the challenges.  The home page contains a link to the latest set of challenges.  From this we get the "current week" number. The blog is loaded, and the tasks appear to be in consistent locations.  The tasks are loaded.

### Get branches, set up new branch `getBranches();`
Modifying the clones are done in a "branch", to be subsequently merged upstream

### Ready to Code  `readyToCode();`
This offers a opportunity to create code.  The challenges are submitted as files into a folder, for our purposes it is challenge-<challenge-week>/<username>/<coding-language>/ch-<1or2>.<extension>.  A couple of prompts allow the user to select what he/she want sot work on, a file is created pre-populated with a shebang line and the commented summary of the tasks to be attempted.  The file is then opened in the default editor.
![Screenshot2](https://github.com/saiftynet/EZPWC/blob/master/.images/EZPWC%20editing%20code.png)


### Ready to Test  `readyToTest();`
This temporarily `chdirs`  to the relevant code folder uses a `system("<interpreter> <codeFile> <parameters>")` to execute the file, to allow the user to test that the code being submitted works as expected, prior to submission. 
![Screenshot2](https://github.com/saiftynet/EZPWC/blob/master/.images/EZPWC%20testing%20code.png)

### Ready to Add `readyToAdd();`

### Save data `saveConfig();`
