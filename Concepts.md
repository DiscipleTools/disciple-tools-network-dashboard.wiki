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

![3 Kinds of Networks](https://github.com/DiscipleTools/disciple-tools-network-dashboard/raw/master/documentation/files/images/3-kinds-of-networks.png)

