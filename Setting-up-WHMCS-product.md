### Adding an OnApp Server to WHMCS
Before you can create a product, you need to add an OnApp server to WHMCS. To do so:

1. Log in to your WHMCS Admin Area.
2. Go to **Setup > Product/Services > Servers**.
3. On the page that loads, click **Add New Server** link.
4. Fill in the form that appears:  
![Adding server](images/1.png)  
Where:
**Name** – the optional OnApp server name.  
**Hostname** – the hostname of the server you're adding. If you connect to the server using secure connection, fill in this field using an https:// prefix.  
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