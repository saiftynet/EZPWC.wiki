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

### Setup Upstream `addUpstream();`
Subsequent runs requires syncing with the master. So identify that upstream has been set up...

### Fetch upstream `fetchUpstream();`
...and fetch the upstream

### Get Challenges  `getChallenges();`  
This loads the blog and tries to find the challenges.  The home page contains a link to the latest set of challenges.  From this we get the "current week" number. The blog is loaded, and the tasks appear to be in consistent locations.  The tasks are loaded.

### Get branches, set up new branch `getBranches();`


### Ready to Add `readyToAdd();`

### Save data `saveConfig();`
