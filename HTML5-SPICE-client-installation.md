KVM-VDI uses eyeOS HTML5 client to provide web-based access to virtual machines.  
For this to work, you need to have websockify server running on dashboard server.  

    git clone https://github.com/kanaka/websockify
    cd websockify
    ./run --token-plugin TokenFile --token-source /tmp/kvm-vdi 5959 --daemon

If dashboard is accessed from https, you need to add ssl certificates to websockify:  

    ./run --token-plugin TokenFile --token-source /tmp/kvm-vdi 5959 --cert=CERTFILE --key=KEYFILE --daemon
  
  
You will have to edit `spice_html5/run.js` file:  
https://github.com/Seitanas/kvm-vdi/blob/master/spice_html5/run.js#L215  
Put `ws` if you are using HTTP or `wss` if you are using HTTPS.  
  

Make sure, that there is no firewall rules blocking connections from websockify server to hypervisor ports 59xx.  
Also, if certificates are self-signed, SPICE console will not be available on Mozilla Firefox browser.  
If you are using HTTPS to serve your dashboard, then you must use SSL-enabled websockets. Please manually edit `spice_html5/run.js`  
And change line `213` from `'protocol': getURLParameter('protocol') || 'ws',` to `'protocol': getURLParameter('protocol') || 'wss',`  
You should create client login. `Clients>add client`. Then add client to atleast one VM pool (`Add clients to pool`).  
If you are using AD/LDAP users, you must create at least one group for that user and add it to pool (`Add AD group`, `Add AD group to pool`).  
After these steps you should get HTML5 console if you visit http://YOUR_DASHBOARD/kvm-vdi/client_index.php`  
If apache mod_rewrite is enabled, you can access HTML5 console via: http://YOUR_DASHBOARD/kvm-vdi/client`  


