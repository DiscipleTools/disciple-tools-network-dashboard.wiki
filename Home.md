![header](https://raw.githubusercontent.com/DiscipleTools/disciple-tools-network-dashboard/master/documentation/network-dashboard-icon.png)

The Network Dashboard creates report data sharing between multiple Disciple.Tools systems. It seeks to facilitate solidarity, saturation, data safety, and prayer guidance.

It offers an "out of the box" dashboard of activity and movement progress that can be shared safely between Disciple.Tools partner sites.

__The Network Dashboard is a Disciple.Tools power tool!__

***

## Documentation Contents

**Installation**
* [Installation Instructions](Installing)

**Big Picture**
* [Network Building Concepts](Concepts)
* [Security](Security)
* [User Permissions](Permissions)
* [Terms and Types of Data Shared](Terms-and-Types-of-Data-Shared)

**Admin Panel**
* [Profile Tab](Profile-Tab)
* [Incoming Tabs](Incoming-Tabs)
* [Outgoing Tab](Outgoing-Tab)
* [System Tab](System-Tab)

**Activity Log**
* [Adding New Log Items](Activity-Log-Extension)
* [Classification (Categories and Actions)](Classification-(Categories-and-Actions))
* [Collection Strategy](Collection-Strategy)

***


## Version 2.0 - Walk-through

[![Alt text](https://img.youtube.com/vi/Gjt2UvkR13A/0.jpg)](https://www.youtube.com/watch?v=Gjt2UvkR13A)


***
# Concepts

### Hierarchical Network

The Network Dashboard can be set up in a hierarchical configuration where you can have a number of Disciple.Tools sites sending metric information to a single top Dashboard. The hierarchy network can be built with a multisite or series of single site environments or a combination of both.  Below is an illustration of a hierarchical network.

![Hierarchy Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/hierarchy.png)

One of the great uses of the hierarchical network design is leadership oversight and stewardship, while protecting the individual nodes from each other. Some movement environments require the separation of nodes but with the need for leadership to understand activity of the movement at a higher level. 

This structure can also be useful for a multi-org or multi-leadership dashboard. It allows the ability to combine data between different networks into an actionable dashboard.

A final application for this kind of topology is as a resource for extraordinary prayer for a movement. Specifically, using the movement activity log as a way of feeding a prayer network live prayer points in near real time. See [https://zume.vision/maps](https://zume.vision/maps) as an example.

![Zume Last 100 Hours](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/last-100-hours-example.jpg)

### Organic or Flat Network

The Network Dashboard can be set up in a flat network where each node is receiving and sharing dashboard metrics. In this configuration both sides of the site link connection would select the “Network Dashboard Transfer Both Ways” connection type.

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/flat-network.png)

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/flat-network-icons.png)

One of the great values of the flat network is solidarity. When you have communities of movement practitioners working in the same city or country, you can combine dashboards for solidarity and movement insight, yet without sharing the same Disciple.Tools site. This allows for independence in priorities and efforts, while encouraging a shared dashboard.

### Multisite Network

The Multisite Network implementation is less about the topology of the network and more about managing a large number of Disciple.Tools systems and efficiently collecting those sites' activity into a single dashboard summary of multiple individual dashboards. See the section in Installation labeled “Advanced Multisite Configuration Steps” for technical details on setting up a multisite.

The Multisite Network offers special advantages for: organizations with many teams, collective efforts where you have a limited amount of technical support and one technical team is willing to serve many field teams, or you are planning a Dashboard for more than 50-100 sites. (The site link system begins to feel the server to server collection strain at around 50 sites and collection success rate will be unstable after 100 sites).

In the Multisite Network you get an additional tab and a few additional sections in the Administrative area. It will also change the “Incoming” tab to “Remote Incoming”. 

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/multisite-tab-example.jpg)

Who sees what is in the multisite setup? Not every site in the multisite has permission to see all sites. Permission is granted by the “Disciple.Tools - Multisite” which is installed by the Super Admin for the multisite. Only sites enabled by the Super Admin can see the sites in the multisite server. A single site in the multisite server can still use the Network Dashboard to connect to other sites, even sites on the same multisite server, but the special multisite tabs and tools only appear when the Super Admin enables the Network Dashboard in the “Disciple Tools - Multisite” plugin.