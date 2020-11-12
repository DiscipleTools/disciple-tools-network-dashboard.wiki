# INSTALLING

## Basic Plugin Installation Steps

1. Download the plugin .zip file from https://disciple.tools/plugins/network-dashboard/
1. Go to the admin area of your Disciple Tools system. (/wp-admin/)
1. Go to the plugins item in the left admin menu (you must be an administrator to see this option)
1. Select “Add New” in the plugins area, and then select “Upload Plugin”. This will reveal a section for uploading a custom plugin.
1. Select “Choose File” to open up your computer file system. Find the disciple-tools-network-dashboard.zip file that you downloaded in step #1.
1. Select “Install Now” to upload the plugin.
1. Activate the plugin once installed.

## Basic Configuration Steps
Configure the Network Tab. By default the Network Tab is not added to the upper bar of the Disciple Tools system. There are use cases where a 1. site might want to run the Network Dashboard silently in the background and simply be reporting outward.
1. Configure your “Network Profile”. Set your network name and site description. Your site id will be set up automatically and permanently added to the Disciple Tools system.
1. (optional) Go to the System tab and go to the section called “Manage Local Site Data” and click “Refresh Snapshot” and “Rebuild Local Activity”. These two steps just confirm database readiness.
1. (optional) Under the Upgrades tab you can find the Mapbox API key. This adds the ability to view data with the Mapbox mapping views, which is a higher quality dashboard experience. 

## Basic Dashboard Site Linking Steps
1. Go to the Admin area and find the “Site Links” section in the list and create a new link between this site and another. (For more information on creating a site link, see the site link tutorial). When creating the site link, select the connection type “Network Dashboard Transfer Both Ways” or “Network Dashboard Receiving Only” or “Network Dashboard Sending Only”.
1. Once this connection is made, a new section at the bottom of the site link page will appear called “Network Dashboard Site Profile”. This box should confirm the status with a green “Linked” indicator, and display the connected site name, url, and unique site id.
1. Navigate back to the Extensions > Network Dashboard > Incoming Tab and you should see the new remote site listed. You can then update the name and configure the behavior of the connected site.
1. Dashboard data is synced daily in the morning by an automatic background process called a “Cron”. You can view the scheduled timing of this process at the bottom of the System Tab.

## Advanced Multisite Configuration Steps
In addition to the basic steps above, if you are setting up a dashboard on a multisite server and want to use the dashboard to see other sites on the multisite server, then a few more steps are required. The Network Dashboard plugin can be run on a multisite server without enabling any of the following. These next steps are optional and depend on the purpose of the network design.

**Activate Network Dashboard for the Network**

1. Go to the Network administration area of the multisite. This is often listed at the top of the admin area as My Sites > Network, or alternatively (usually found at {sitename}/wp-admin/network/).
1. Navigate to the plugins section.
1. Find the Network Dashboard plugin in the list and activate the plugin at the network level. 
1. This will enable the Network Dashboard for all Disciple Tools sites in the network, but will not add the “Network” tab to the upper bar of those sites, unless the site administrator enables it.
1. After this step, it is recommended to open each site to the login page which will trigger the database migration. Or, which is highly recommended, install the following plugin and use the triggering tool on its home page.

**Install and Configure the Disciple Tools Multisite helper utility**

1. To enable multisite view within the Network Dashboard, you must install the additional helper plugin called “Disciple Tools - Multisite” in the multisite network administrative area and you must be a Super Admin in the Multisite to do this.
1. Download the “Disciple Tools - Multisite” plugin from https://disciple.tools/plugins/multisite/ and save this .zip file to your computer.
1. Go to the administrative area of the network in the multisite (usually found at {sitename}/wp-admin/network/) and go to the plugins section. 
1. Select “Add New” and then “Upload Plugin”. 
1. Upload and install the disciple-tools-multisite.zip file you downloaded in step #1.
1. Once installed, activate. A new section in the network admin area will appear called “Disciple Tools”.
1. Navigate to this new section and find the tab “Network Dashboard Plugin”.
1. This page will list all the sites with the Network Dashboard plugin activated. If you activate the network dashboard at the network level, all the network sites will show up. If no sites show up, then you have no sites with the Network Dashboard activated.
1. Enable the sites, you wish to see the entire network. 
1. Additional configuration can be done inside each of the Network Dashboards individually.

## Advanced Upgrading Mapbox Mapping

Upgraded mapbox mapping uses a free api key from Mapbox.com, which is a service that uses the Open Street Maps project, and gives higher quality mapping and geocoding to both Disciple Tools and the Network Dashboard plugin.

1. Go to Mapbox.com and register. No credit card is required. The service has a generous free level that serves nearly all Disciple Tools site needs.
1. Once registered, on the main dashboard page, create an API key. Name it anything you want. 
1. Copy the key.
1. Paste the key into the Mapbox API key field (found on the Upgrades Tab in the Network Dashboard admin configuration.)
1. (Alternatively, if on a multisite network) Use the Disciple Tools Multisite plugin installed in the section above, to install the Mapbox key across a number of Disciple Tools systems at one time.
1. Once the Mapbox key is saved, a green indicator bar should show that the key is working. If you get a red bar, check that you copied the key correctly.

