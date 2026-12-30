# azure-storage-local-arc
Azure IoT Edge storage module combined with ARC Storage replication
![diagram](/image.png)

Documenting lab work based on idea proposed by Chris Coveyduck.

# Context

## Blob Storage at the Edge

- Azure Local does not support Blob endpoint on-prem.
- IoT Edge module allowed for Blob API to run locally https://hub.docker.com/r/microsoft/azure-blob-storage
- Doc: https://learn.microsoft.com/en-us/previous-versions/azure/iot-edge/how-to-store-data-blob#feedback

## ARC replicate storage

- To replicate the Blob volume to Cloud with native tooling there is Azure Container Storage enabled by Azure Arc
- https://learn.microsoft.com/en-us/azure/azure-arc/container-storage/howto-install-edge-volumes?tabs=single
- CloudIngest volumes allow onprem>Azure replication. (It is also possible to do the opposite in preview if you want onprem Cache for cloud data)

## Setup K3S on Ubuntu VM

- Follow this guide - https://learn.microsoft.com/en-us/azure/iot-operations/deploy-iot-ops/howto-prepare-cluster?tabs=ubuntu

## Setup IoT Edge module 

- https://learn.microsoft.com/en-us/previous-versions/azure/iot-edge/how-to-store-data-blob#feedback
- Note old API, use Storage Explorer in Stack mode per guide
- validate container push locally with file

## Setup ARC replicated storage

- https://learn.microsoft.com/en-us/azure/azure-arc/container-storage/howto-install-edge-volumes?tabs=single

## Bring it all together

- Setup local sync between IoT Edge module mount and CloudIngest volume, or mount AACS PVC inside IoT Edge Storage container

## Setup notes

### 1. Connect cluster to Azure Arc and install extensions

```bash
export CLUSTER_NAME="k3s"
export RESOURCE_GROUP="<resource-group>"
export LOCATION="northeurope"
export SUBSCRIPTION_ID="<subscription-id>"
export STORAGE_ACCOUNT_NAME="<storage-account-name>"

az connectedk8s connect \
  --name "$CLUSTER_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION"

az k8s-extension create \
  --cluster-name "$CLUSTER_NAME" \
  --name "k3s-certmgr" \
  --resource-group "$RESOURCE_GROUP" \
  --cluster-type connectedClusters \
  --extension-type microsoft.iotoperations.platform \
  --scope cluster \
  --release-namespace cert-manager \
  --release-train preview

az k8s-extension create \
  --resource-group "$RESOURCE_GROUP" \
  --cluster-name "$CLUSTER_NAME" \
  --cluster-type connectedClusters \
  --name azure-arc-containerstorage \
  --extension-type microsoft.arc.containerstorage
```

### 2. Grant Storage Blob Data Owner to the extension managed identity

```bash
export EXTENSION_TYPE="microsoft.arc.containerstorage"
PRINCIPAL_ID=$(az k8s-extension list \
  --cluster-name "$CLUSTER_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --cluster-type connectedClusters \
  | jq --arg extType "$EXTENSION_TYPE" 'map(select(.extensionType == $extType)) | .[] | .identity.principalId' -r)

az role assignment create \
  --assignee "$PRINCIPAL_ID" \
  --role "Storage Blob Data Owner" \
  --scope "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.Storage/storageAccounts/$STORAGE_ACCOUNT_NAME"
```

### 3. Example PVC and IngestSubvolume manifests

`cloudIngestPVC.yaml`:

```yaml
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  ### Create a name for your PVC ###
  name: cloudingest
  ### Use a namespace that matches your intended consuming pod, or "default" ###
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 2Gi
  storageClassName: cloud-backed-sc
```

`ingestSubvolume.yaml`:

```yaml
apiVersion: "arccontainerstorage.azure.net/v1"
kind: IngestSubvolume
metadata:
  name: subvol
spec:
  edgevolume: cloudingest
  path: ingestSubDir # Don't use a preceding slash
  authentication:
    authType: MANAGED_IDENTITY
  storageAccountEndpoint: "https://<storage-account-name>.blob.core.windows.net/"
  containerName: backup
  ingest:
    order: newest-first
    minDelaySec: 60
  eviction:
    order: unordered
    minDelaySec: 120
  onDelete: trigger-immediate-ingest












apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudingestsubvol-deployment ### This must be unique for each deployment you choose to create.
spec:
  replicas: 2
  selector:
    matchLabels:
      name: acsa-testclientdeployment
  template:
    metadata:
      name: acsa-testclientdeployment
      labels:
        name: acsa-testclientdeployment
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - acsa-testclientdeployment
            topologyKey: kubernetes.io/hostname
      containers:
        ### Specify the container in which to launch the busy box. ###
        - name: ingest-deployment-container
          image: mcr.microsoft.com/azure-cli:2.57.0@sha256:c7c8a97f2dec87539983f9ded34cd40397986dcbed23ddbb5964a18edae9cd09
          command:
            - "/bin/sh"
            - "-c"
            - "dd if=/dev/urandom of=/data/ingestSubDir/acsaingesttestfile count=16 bs=1M && while true; do ls /data &>/dev/null || break; sleep 1; done"
          volumeMounts:
            ### This name must match the volumes.name attribute below ###
            - name: acsa-volume
              ### This mountPath is where the PVC is attached to the pod's filesystem ###
              mountPath: "/data"
      volumes:
          ### User-defined 'name' that's used to link the volumeMounts. This name must match volumeMounts.name as previously specified. ###
        - name: acsa-volume
          persistentVolumeClaim:
            ### This claimName must refer to your PVC metadata.name (Line 5)
            claimName: cloudingest
```



