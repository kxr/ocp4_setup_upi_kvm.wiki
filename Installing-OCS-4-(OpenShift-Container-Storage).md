### Add new nodes to the cluster with additional storage
cd into the `setup-dir` of the cluster where you want to setup OCS 4
~~~
./add_node.sh --cpu 4 --memory 16000 --add-disk 20 --add-disk 500 --name storage-1
~~~
~~~
./add_node.sh --cpu 4 --memory 16000 --add-disk 20 --add-disk 500 --name storage-2
~~~
~~~
./add_node.sh --cpu 4 --memory 16000 --add-disk 20 --add-disk 500 --name storage-3
~~~
### Setup Local Storage Operator
~~~
oc new-project local-storage
~~~

