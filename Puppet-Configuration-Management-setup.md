This document describes the use of Puppet configuration management server to manage our servers

1)	Puppet is being used to control configuration on each of our servers, it is used to manage various configuration files that live outside of deployable package from github
2)	Puppet is used to maintain software and server inventory and manages creation of users and ssh keys
3)	Puppet runs as client server setup, Main Puppet server controls the puppet clients that can get installed manually or via CI tool
4)	Puppet can install monitoring software on all servers and manage it centrally
5)	Puppet can control Host Based security by deploying OSSEC to target servers to monitor logs and server activity.