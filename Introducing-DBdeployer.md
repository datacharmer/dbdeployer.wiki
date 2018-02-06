![DBdeployer](http://3.bp.blogspot.com/-AGFSjO6hTOQ/Uda8UJJEcGI/AAAAAAAABdc/AZyELZCZSi4/s287/DBdeployer-multi.png)

DBDeployer is a tool that easily installs and helps using MySQL databases for testing .

## Why?
Why do we need such a tool? There are several reasons:

* If you are testing new database versions, quite often you don't want to use a dedicated server or a resource consumer virtual machine. You want just a new server, deployed in such a way that it does not interfere with existing instances;
* Not everybody is skilled enough to install a server other than in the default locations, which require root access. And even if you *are* skilled, there are many times when you don't want to waste your skills on such chores, and simply want the task to be done, possibly instantly and without thinking too much.
* When you start using a dedicated deployer, your appetite for usage grows. Soon you realize that you can not only deploy a single server, but a whole bunch of them in replication, and you can play with them all the scenarios that would otherwise require expensive dedicated hosts.

## What?

What can this deployer do that you can't do on your own?
Quite a lot, actually:
* It can install a database server in seconds, without requiring any input from you, other than which source you want to use (from a tarball, a n already installed server, or from the source you have just compiled).
* It can easily be scripted to allow deployment of more complex or more fine tuned instances;
* it can install groups of servers in isolation or in replication;
* it provides, out of the box, dedicated tools that allow you to use your instances without need for remembering abstruse options;
* it also allows you to deploy remote instances and eventually to connect them in replication.

# How?

Is it difficult to use? Not really.

In its simpler incarnation, it's as easy as

    $ dbdeployer unpack mysql-5.7.21-linux-glibc2.5-x86_64.tar.gz --unpack-version=5.7.21
    $ dbdeployer single 5.7.21

(will create a single instance)

Or

    $ dbdeployer replication 5.7.21

(will create three instances: 1 master and two slaves in replication)

## Sample interface

    $ dbdeployer
    NAME
    Makes MySQL server installation an easy task.
	Runs single, multiple, and replicated sandboxes.

    Usage:
      dbdeployer [command]

    Available Commands:
      help        Help about any command
      multiple    create multiple sandbox
      replication create replication sandbox
      sandboxes   List installed sandboxes
      single      deploys a single sandbox
      unpack      unpack a tarball into the binary directory
      versions    List available versions
    
    Flags:
          --bind-address string      defines the database bind-address  (default "127.0.0.1")
          --config string            config file (default "./dbdeployer.json")
      -p, --db-password string       database password (default "msandbox")
      -u, --db-user string           database user (default "msandbox")
          --gtid                     enables GTID
      -h, --help                     help for dbdeployer
      -i, --init-options strings     mysqld options to run during initialization
          --keep-auth-plugin         in 8.0.4+, does not change the auth plugin
      -c, --my-cnf-options strings   mysqld options to add to my.sandbox.cnf
          --remote-access string     defines the database access  (default "127.%")
          --rpl-password string      replication password (default "rsandbox")
          --rpl-user string          replication user (default "rsandbox")
          --sandbox-binary string    Binary repository (default "/Users/gmax/opt/mysql")
          --sandbox-home string      Sandbox deployment direcory (default "/Users/gmax/sandboxes")
          --version                  version for dbdeployer

    Use "dbdeployer [command] --help" for more information about a command.

## Heritage
DBdeployer derives from [MySQL Sandbox](http://mysqlsandbox.net). They don't have any code in common, but the principles behind MySQL Sandbox are used for DBdeployer.
