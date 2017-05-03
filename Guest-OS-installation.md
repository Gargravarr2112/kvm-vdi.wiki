**On Windows**
  
Ensure, that you have installed `spice-guest-tools` from http://www.spice-space.org/download.html
Afterwards, use this guide, to install oVirt related binaries: https://github.com/Seitanas/kvm-vdi/tree/master/guest_agent
  


### Thin client installation

**On Debian based systems:**

    apt-get install python python-requests virt-viewer python-qt4 python-webkit python-urllib3 python-gtk2

Copy files from `thin_clients/` folder to your clients `/usr/local/VDI-client/` folder.  
Edit `/usr/local/VDI-client/config` file to fit your configuration.  

  
run /usr/local/VDI-client/kvm-vdi-client
  
