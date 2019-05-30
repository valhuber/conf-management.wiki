## About
This is a revised version of Conference Offer and Conference Management APIs, pre-installed in LAC.  This revision:
1. Provides examples of advanced concepts such as timers, request events, etc.
1. Illustrates an approach to integration, including services for scalable support to address high volumes of in-coming APIs or messages

Please briefly review the existing Conference Offer and Conference Management API descriptions:
* In the [docs](https://docops.ca.com/ca-live-api-creator/5-2/en/tutorials-and-samples/conference-offers-and-management-api-samples), and
* Within the product on the **Learning Center > Example** page

## Install
This presumes you are running the [LAC 5.2 Single-User Demonstration Package](https://docops.ca.com/ca-live-api-creator/5-2/en/installing-and-upgrading/install-the-single-user-demonstration-package).

Install the revised versions of Conference Offer and Conference Management API using the following steps:

* In LAC, rename the existing Conference Offers and Conference Management APIs
   * In the API Properties > Details tab, change the URL Fragment and the API name (e.g., just add a Z)
* Stop LAC from the console
* Obtain the revised Conference Management project using git clone:
   * `cd %lac-install%/CALiveAPICreator/jetty.repository/teamspaces/default/apis`
   * `git clone https://github.com/valhuber/conf-management.git`
* Locate the **UserFiles** folder, within the cloned project, e.g.:
   * `%lac-install%/CALiveAPICreator/jetty.repository/teamspaces/default/apis/CALiveAPICreator/jetty.repository/teamspaces/default/apis/conf-management/UserFiles`
![](https://github.com/valhuber/conf-management/blob/master/UserFiles/images/UserFiles.png)
   * Copy the 2 folders under the datatabases folder to your clip board
* In the %lac-install%/CALiveAPICreator folder, replace the Derby database directories:
   * Rename the ConfOffer and ConfManagement folders (e.g., add a Z)
   * Replace the ConfOffer and ConfManagement folders (paste from your clip board). This updates both the ConfOffer and ConfManagement Derby databases with the revised version from GitHub. 
* Restart LAC
* The revised Conference Management API is now installed.  
* You also need the revised Conference Offers API:
   * Use LAC to Import UserFiles/Conference  Offers.json

The resultant %lac-install% folder should look like this:

![](https://github.com/valhuber/conf-management/blob/master/UserFiles/images/Installing%20conf-mgmt.png)


## Explore

To explore the concepts and how they are implemented:
* See the [LAC - Integration slides](https://docs.google.com/presentation/d/1AwM_BFHnOdphn1UqN1toWOUUnF0RhhSgVEK54nIUnrQ/edit#slide=id.g5aa7cebe53_0_395), under [this folder](https://drive.google.com/drive/folders/1jrjJ0Kqe3uZ3YFP2ef2mWv4V6plcF4Ye)
* Execute the test functions (see diagram, below)
   1. Click the Conference Management - Revised API.
   2. Go to Listeners > select ConfManagementStartup listener. Click Restart to restart this listener. 
   2. Select REST Lab from the left menu. 
   3. From the upper left, select Function as the endpoint and the testAll function. Click GET.
   4. Wait a moment (this is to allow timers to run)
   5. Click Format JSON (middle right)

![](https://github.com/valhuber/conf-management/blob/master/UserFiles/images/testAll.png)