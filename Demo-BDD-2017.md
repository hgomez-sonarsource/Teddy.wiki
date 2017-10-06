# Environment for the demo

We have a remote machine with SonarQube 5.6 and Teddy 2.0 installed and running.

# Scenario

Using Teddy, doing the actions below on the remote instance of SonarQube
* Check that Teddy is alive using the ping service. This will ask for authentication
* stop SonarQube
* deploy a plugin to the correct location
* restart SonarQube
* download SonarQube logs
* check that the plugin is installed > greping the logs
