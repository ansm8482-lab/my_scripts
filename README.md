for i in {0..10}; do sudo ip link delete tun$i 2>/dev/null; done
#metaspoloit
sudo cp ~/Downloads/metasploitable-linux-2.0.0/Metasploitable2-Linux/Metasploitable.vmdk /tmp/metasploitable.vmdk
sudo chmod 666 /tmp/metasploitable.vmdk
