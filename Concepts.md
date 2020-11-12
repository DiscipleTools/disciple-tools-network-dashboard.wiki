Implementing the Network Dashboard requires some consideration on the design and security requirements of your network. These issues are covered in the section called “Designing Your Network”. This section is highly recommended to help assist in planning for your network.

Additionally, issues of security, types of data shared, link building, server options, and background tasks that do the network synchronization are covered in the sections below.

## Designing Your Network

There are a couple basic network designs that the Network Dashboard plugin supports, and since you can have multiple Network Dashboard connections you can achieve a combination of all the following without conflict.

Design decisions to consider:

1. What security challenges and vulnerabilities do you face?
1. How much trust is in your network between partners? 
1. Are you connecting just a few sites (<25), or will you expect over 100?
1. What is the goal of sharing?

### Single Disciple Tools Server Connections

The basic connection between two on Disciple Tools sites with a Network Dashboard plugin install is setup through the Site Links system. In this case, any Disciple Tools site can connect to any other Disciple Tools site using three kinds of connection types: (1) Network Dashboard Transfer Both Ways, (2) Network Dashboard Receiving Only and (3) Network Dashboard Sending Only.

![Connection Types](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/connection-types.png)

## 3 Kinds of Supported Networks

![3 Kinds of Networks](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/3-kinds-of-networks.png)

### Hierarchical Network

The Network Dashboard can be set up in a hierarchical configuration where you can have a number of Disciple Tools sites sending metric information to a single top Dashboard. The hierarchy network can be built with a multisite or series of single site environments or a combination of both.  Below is an illustration of a hierarchical network.

![Hierarchy Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/hierarchy.png)

One of the great uses of the hierarchical network design is leadership oversight and stewardship, while protecting the individual nodes from each other. Some movement environments require the separation of nodes but with the need for leadership to understand activity of the movement at a higher level. 

This structure can also be useful for a multi-org or multi-leadership dashboard. It allows the ability to combine data between different networks into an actionable dashboard.

A final application for this kind of topology is as a combined source for a prayer movement. Specifically using the movement activity log as a way of feeding a prayer network live prayer points in near real time. See [https://zume.vision/maps](https://zume.vision/maps) as an example.

![Zume Last 100 Hours](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/last-100-hours-example.png)

### Organic or Flat Network

The Network Dashboard can be set up in a flat network where each node is receiving and sharing dashboard metrics. In this configuration both sides of the site link connection would select the “Network Dashboard Transfer Both Ways” connection type.

![Flat Network](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/flat-network.png)




