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
sets up a working directory if it does not exist, and cds into that directory.


