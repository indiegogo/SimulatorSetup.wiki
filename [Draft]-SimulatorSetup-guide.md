'SimulatorSetup' is a script which allows you to apply a previously captured simulator state to your iOS simulator prior to running your tests. This allows you to run tests which would otherwise require manual simulator setup prior to running the tests.

SimulatorSetup has been able to capture and restore the following simulator states:
 - Settings.app Facebook Account information 
 - User Notification permissions (required to show remote or local notifications to the user)
 - Permissions to access Photos, and Contacts
 - Dismissal of the Keyboard emoji information notice

# Setup Guide

Using 'SimulatorSetup' requires

1. Manually setting up your simulator in the state you want to capture 
 1. i.e. with the permissions 
1. manually copy and store the simulator in the state 

1. Taking a snapshot of a iOS simulator in a particular state
2. Configuring Xcode to restore this simulator snapshot before you run your Acceptance Tests (or Unit Tests run as Application tests)

In order to setup a simulator prior to running your user acceptance or Application based unit tests you must first have a snapshot of the simulator in the state 

# Important Note
This snapshot and setup is done from a blackbox perspective without knowledge or understanding of internal iOS simulator operation. As a result there is a chance it could cause your simulator to get into a broken state. Although typically the any issues can be recovered via a simulator reset, or Xcode re-install, please remember this code is provided as is without warrantee ([See License for full details](https://github.com/IndieGoGo/SimulatorSetup/blob/master/LICENSE))