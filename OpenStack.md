# KVM-VDI OpenStack backend  
  
Aim of this module is to provide fully functional VDI solution by  
using OpenStack cluster.
  
VDI VMs are created using cinder volume snapshots. This means,  that Glance and Cinder should use Ceph or another copy-on-write capable storage.