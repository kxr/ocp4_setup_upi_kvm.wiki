### Add new nodes to the cluster with additional storage
cd into the `setup-dir` of the cluster where you want to install OCS 4 and add three new nodes to the cluster with 10 and 100 GB additional disks on each:
~~~
./add_node.sh --cpu 4 --memory 16000 --add-disk 10 --add-disk 100 --name storage-1
~~~
~~~
./add_node.sh --cpu 4 --memory 16000 --add-disk 10 --add-disk 100 --name storage-2
~~~
~~~
./add_node.sh --cpu 4 --memory 16000 --add-disk 10 --add-disk 100 --name storage-3
~~~
Wait for the nodes CSR and approve them:
~~~
while true; do
  for x in $(oc get csr | grep Pending | awk '{print $1}'); do
    oc adm certificate approve $x;
  done;
  sleep 5;
done
~~~
Wait for the new nodes to become ready:
~~~
watch oc get nodes
~~~


### Setup Local Storage Operator

~~~
oc new-project local-storage
~~~

~~~
cat <<EOF | oc create -f -
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: local-storage-opg
  namespace: local-storage
spec:
  targetNamespaces:
  - local-storage
EOF
~~~

~~~
cat <<EOF | oc create -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: local-storage-operator
  namespace: local-storage 
spec:
  channel: "4.4"
  name: local-storage-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
~~~

Wait for the operator be installed:
~~~
watch oc get csv -n local-storage
~~~

### Creat Local Volumes
Load the env file (we only need the `CLUSTER_NAME` and `BASE_DOM` variable to form the new node names)
~~~
source ./env
~~~

~~~
cat <<EOF | oc create -f -
apiVersion: "local.storage.openshift.io/v1"
kind: "LocalVolume"
metadata:
  name: "local-disks-fs"
  namespace: "local-storage"
spec:
  nodeSelector:
    nodeSelectorTerms:
    - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - storage-1.ocp45.lab.kxr.me
          - storage-2.ocp45.lab.kxr.me
          - storage-3.ocp45.lab.kxr.me
  storageClassDevices:
    - storageClassName: "local-sc"
      volumeMode: Filesystem
      devicePaths:
        - /dev/vdb
EOF
~~~

~~~
cat <<EOF | oc create -f -
apiVersion: "local.storage.openshift.io/v1"
kind: "LocalVolume"
metadata:
  name: "local-disks"
  namespace: "local-storage"
spec:
  nodeSelector:
    nodeSelectorTerms:
    - matchExpressions:
        - key: kubernetes.io/hostname
          operator: In
          values:
          - storage-1.ocp45.lab.kxr.me
          - storage-2.ocp45.lab.kxr.me
          - storage-3.ocp45.lab.kxr.me
  storageClassDevices:
    - storageClassName: "localblock-sc"
      volumeMode: Block
      devicePaths:
        - /dev/vdc
EOF
~~~



