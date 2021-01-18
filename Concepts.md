Implementing the Network Dashboard requires some consideration on the design and security requirements of your network. These issues are covered in the section called “Designing Your Network”. This section is highly recommended to help assist in planning for your network.

Additionally, issues of security, types of data shared, link building, server options, and background tasks that do the network synchronization are covered in the sections below.

# Designing Your Network

There are a couple basic network designs that the Network Dashboard plugin supports, and since you can have multiple Network Dashboard connections you can achieve a combination of all the following without conflict.

Design decisions to consider:

1. What security challenges and vulnerabilities do you face?
1. How much trust is in your network between partners? 
1. Are you connecting just a few sites (<25), or will you expect over 100?
1. What is the goal of sharing?

# 3 Kinds of Supported Networks

1. Hierarchy Network
1. Organic or Flat Network
1. Multisite Network

![3 Kinds of Networks](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/3-kinds-of-networks.png)

1. Hierarchical Network
2. Organic or Flat Network
3. Multisite Network

The Network Dashboard can be set up in a hierarchical configuration where you can have a number of Disciple Tools sites sending metric information to a single top Dashboard. The hierarchy network can be built with a multisite or series of single site environments or a combination of both.  Below is an illustration of a hierarchical network.

![Hierarchy Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/hierarchy.png)

One of the great uses of the hierarchical network design is leadership oversight and stewardship, while protecting the individual nodes from each other. Some movement environments require the separation of nodes but with the need for leadership to understand activity of the movement at a higher level. 

This structure can also be useful for a multi-org or multi-leadership dashboard. It allows the ability to combine data between different networks into an actionable dashboard.

A final application for this kind of topology is as a combined source for a prayer movement. Specifically using the movement activity log as a way of feeding a prayer network live prayer points in near real time. See [https://zume.vision/maps](https://zume.vision/maps) as an example.

![Zume Last 100 Hours](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/last-100-hours-example.jpg)

# (2) Organic or Flat Network

The Network Dashboard can be set up in a flat network where each node is receiving and sharing dashboard metrics. In this configuration both sides of the site link connection would select the “Network Dashboard Transfer Both Ways” connection type.

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/flat-network.png)

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/flat-network-icons.png)

One of the great values of the flat network is solidarity. When you have communities of movement practitioners working in the same geography, as in the same country or the same city, you can combine dashboards for solidarity and movement insight, yet without sharing the same Disciple Tools site. This allows for independence in priorities and efforts, while encouraging a shared dashboard.

# (3) Multisite Network

The Multisite Network implementation is less about the topology of the network and more about managing a large number of Disciple Tools systems and efficiently collecting those sites activity into a single of multiple dashboards. See the section in Installation labeled “Advanced Multisite Configuration Steps” for technical details on setting up a multisite.

The Multisite Network offers special advantages for organizations with many teams, collective efforts where you have a limited amount of technical support and one technical team is willing to serve many field teams, or you are planning a Dashboard for more than 50-100 sites. (The site link system begins to feel the server to server collection strain at around 50 sites and collection success rate will be unstable after 100 sites).

In the Multisite Network you get an additional tab and a few additional sections in the Administrative area. It will also change the “Incoming” tab to “Remote Incoming”. 

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/multisite-tab-example.jpg)

Who sees what in the multisite setup? Not every site in the multisite has permission to see all sites. Permission is granted by the “Disciple Tools - Multisite” which is installed by the Super Admin for the multisite. Only sites enabled by the Super Admin can see the sites in the multisite server. A single site in the multisite server can still use the Network Dashboard to connect to other sites, even sites on the same multisite server, but the special multisite tabs and tools only appear when the Super Admin enables the Network Dashboard in the “Disciple Tools - Multisite” plugin.

# Types of Connections

The basic connection between two on Disciple Tools sites with a Network Dashboard plugin install is setup through the Site Links system. In this case, any Disciple Tools site can connect to any other Disciple Tools site using three kinds of connection types: (1) Network Dashboard Transfer Both Ways, (2) Network Dashboard Receiving Only and (3) Network Dashboard Sending Only.

![Connection Types](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/connection-types.png)





