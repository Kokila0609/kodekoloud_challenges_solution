# Requirement

The Nautilus DevOps team is working on a Kubernetes template to deploy a web application on the cluster. There are some requirements to create/use persistent volumes to store the application code, and the template needs to be designed accordingly. Please find more details below:

Create a PersistentVolume named as pv-datacenter. Configure the spec as storage class should be manual, set capacity to 5Gi, set access mode to ReadWriteOnce, volume type should be hostPath and set path to /mnt/dba (this directory is already created, you might not be able to access it directly, so you need not to worry about it).

Create a PersistentVolumeClaim named as pvc-datacenter. Configure the spec as storage class should be manual, request 1Gi of the storage, set access mode to ReadWriteOnce.

Create a pod named as pod-datacenter, mount the persistent volume you created with claim name pvc-datacenter at document root of the web server, the container within the pod should be named as container-datacenter using image nginx with latest tag only (remember to mention the tag i.e nginx:latest).

Create a node port type service named web-datacenter using node port 30008 to expose the web server running within the pod.

Note: The kubectl utility on the jump-host has been configured to work with the Kubernetes cluster.


# Kubernetes Persistent Storage & Nginx Deployment

This document outlines the steps to provision a static `PersistentVolume` (PV), bind it via a `PersistentVolumeClaim` (PVC), and expose an Nginx `Pod` mounting that storage through a `NodePort` service.

---

## 1. Create the PersistentVolume (`pv-datacenter`)

Create `pvc-datacenter.yaml` to define a 5Gi `hostPath` volume pointing to `/mnt/itadmin`:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-datacenter
spec:
  storageClassName: manual
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/itadmin
```

Apply the manifest:

```bash
kubectl apply -f pvc-datacenter.yaml
```

**Output:**
```text
persistentvolume/pv-datacenter created
```

---

## 2. Create the PersistentVolumeClaim (`pvc-datacenter`)

Create `pvc-datacenterclaim.yaml` requesting 2Gi of storage using the `manual` storage class:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-datacenter
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
```

Apply the manifest:

```bash
kubectl apply -f pvc-datacenterclaim.yaml
```

**Output:**
```text
persistentvolumeclaim/pvc-datacenter created
```

### Verify PV & PVC Binding

```bash
kubectl get pv
```

**Output:**
```text
NAME            CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                    STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
pv-datacenter   5Gi        RWO            Retain           Bound    default/pvc-datacenter   manual         <unset>                          3m52s
```

```bash
kubectl get pvc
```

**Output:**
```text
NAME             STATUS   VOLUME          CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
pvc-datacenter   Bound    pv-datacenter   5Gi        RWO            manual         <unset>                 25s
```

---

## 3. Deploy the Pod & NodePort Service

Create `pod-datacenter.yaml` containing both the `web-datacenter` NodePort service (port `30008`) and `pod-datacenter` mounting `pvc-datacenter` at `/usr/share/nginx/html`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-datacenter
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
---
apiVersion: v1
kind: Pod
metadata:
  name: pod-datacenter
  labels:
    app: nginx
spec:
  containers:
    - name: container-datacenter
      image: nginx:latest
      ports:
        - containerPort: 80
      volumeMounts:
        - name: datacenter-storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: datacenter-storage
      persistentVolumeClaim:
        claimName: pvc-datacenter
```

Apply the manifest:

```bash
kubectl apply -f pod-datacenter.yaml
```

**Output:**
```text
service/web-datacenter created
pod/pod-datacenter created
```

---

## 4. Verify Deployment & Connectivity

Check the Pod and Service statuses:

```bash
kubectl get po
```

**Output:**
```text
NAME             READY   STATUS    RESTARTS   AGE
pod-datacenter   1/1     Running   0          50s
```

```bash
kubectl get svc
```

**Output:**
```text
NAME             TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
kubernetes       ClusterIP   10.43.0.1     <none>        443/TCP        64m
web-datacenter   NodePort    10.43.162.5   <none>        80:30008/TCP   56s
```

Test HTTP connectivity against the service ClusterIP:

```bash
curl -I http://10.43.162.5
```

**Output:**
```http
HTTP/1.1 403 Forbidden
Server: nginx/1.31.10
Date: Thu, 26 Nov 2026 16:10:02 GMT
Content-Type: text/html
Content-Length: 154
Connection: keep-alive
```

> **Note:** A `403 Forbidden` response from Nginx confirms the service is routing traffic to the container and the empty `/mnt/itadmin` volume is mounted at `/usr/share/nginx/html`.
