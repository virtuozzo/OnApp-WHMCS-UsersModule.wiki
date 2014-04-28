### Adding an OnApp Server to WHMCS
Before you can create a product, you need to add an OnApp server to WHMCS. To do so:

1. Log in to your WHMCS Admin Area.
2. Go to **Setup > Product/Services > Servers**.
3. On the page that loads, click **Add New Server** link.
4. Fill in the form that appears:  
![Adding server](images/1.png)  
Where:
**Name** – the optional OnApp server name.  
**Hostname** – the hostname of the server you're adding. If you connect to the server using secure connection, fill in this field using an _https://_ prefix.  
**IP Address** – the IP address of the OnApp server. 
**Enable/disable** – tick the box to disable the server.

  You may leave other fields blank. Also leave this form blank:  
![Adding server](images/2.png)
5. Specify server details:  
![Adding server](images/3.jpg)  
**Type** – choose Onappuser from the drop-down box.  
**Username** – fill in the username which will be used to log in to your OnApp server to create virtual machines.  
**Password** – the password for the specified username.  
**Secure** – tick to use SSL for connections.
6. Click **Save Changes** to add the server to WHMCS.


### Creating a Server Group
You can also place your servers into a particular server group. This is optional – but it means you will be able to assign products to the whole server group, not just a particular server, and you'll be able to rotate new orders between servers in the group.

To create a server group:

1. Log in to your WHMCS Admin Area.
2. Go to **Setup > Product/Services > Servers**.
3. On the page that loads, click **Create New Group** link.
4. Fill in the form that appears:  
 1. Give a name to a server group.
 2. Choose how the new orders will be rotated.
 3. Specify the servers which should be placed into a group.
5. Click **Save Changes** to add the new server group to WHMCS.