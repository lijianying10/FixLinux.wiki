```
export MASTER_IP=10.61.157.101
export FLANNEL_IFACE=eth0
export FLANNEL_IPMASQ=true

flanneld \
        --ip-masq=${FLANNEL_IPMASQ} \
        --etcd-endpoints=http://${MASTER_IP}:4001 \
        --iface=${FLANNEL_IFACE}


cat /run/flannel/subnet.env >> /etc/default/docker

echo DOCKER_OPTS=\"--bip=\${FLANNEL_SUBNET} --mtu=\${FLANNEL_MTU}\" >> /etc/default/docker

sudo /sbin/ifconfig docker0 down
sudo brctl delbr docker0

service docker start

docker pull index.alauda.cn/googlecontainer/hyperkube-amd64:v1.2.4
docker pull index.alauda.cn/googlecontainer/pause:2.0
docker tag index.alauda.cn/googlecontainer/hyperkube-amd64:v1.2.4 gcr.io/google_containers/hyperkube-amd64:v1.2.4
docker tag index.alauda.cn/googlecontainer/pause:2.0 gcr.io/google_containers/pause:2.0
docker rmi index.alauda.cn/googlecontainer/hyperkube-amd64:v1.2.4
docker rmi index.alauda.cn/googlecontainer/pause:2.0


sudo docker run \
    --volume=/:/rootfs:ro \
    --volume=/sys:/sys:ro \
    --volume=/dev:/dev \
    --volume=/var/lib/docker/:/var/lib/docker:rw \
    --volume=/var/lib/kubelet/:/var/lib/kubelet:rw \
    --volume=/var/run:/var/run:rw \
    --net=host \
    --privileged=true \
    --pid=host \
    -d \
    gcr.io/google_containers/hyperkube-amd64:v1.2.4 \
    /hyperkube kubelet \
        --allow-privileged=true \
        --api-servers=http://${MASTER_IP}:8080 \
        --v=2 \
        --address=0.0.0.0 \
        --enable-server \
        --containerized \
        --cluster-dns=10.0.0.10 \
        --cluster-domain=cluster.local

sudo docker run -d \
    --net=host \
    --privileged \
    gcr.io/google_containers/hyperkube-amd64:v1.2.4 \
    /hyperkube proxy \
        --master=http://${MASTER_IP}:8080 \
        --v=2
```