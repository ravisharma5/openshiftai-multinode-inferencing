# Multi-Node Inferencing on OpenShift AI

This repository contains files and instructions to deploy a model for multiple nodes that can have different types of GPUs. Manifests are for deploying multi-node inference using vLLM runtime on OpenShift AI.

## Overview

This setup deploys the IBM Granite 3.3 8B Instruct model using vLLM with pipeline parallelism across multiple GPU nodes. Multi-node inferencing allows you to handle large models, such as large language models (LLMs), by distributing the model across multiple nodes.

The configuration uses:
- **Runtime**: `vllm-multinode-runtime` - A custom runtime that uses the same image as the vLLM NVIDIA GPU ServingRuntime for KServe and includes information necessary for multi-GPU inferencing
- **Pipeline Parallelism**: 2 nodes (model layers split across 2 pods)
- **Tensor Parallelism**: 1 (no tensor parallelism within each node)
- **Model**: IBM Granite 3.3 8B Instruct
- **Storage**: PersistentVolumeClaim with ReadWriteMany access mode

**Note**: You can deploy models from a PersistentVolumeClaim (PVC) or from an Open Container Initiative (OCI) container image. This example uses a PVC-based deployment.

## Prerequisites

1. **OpenShift Cluster** with Red Hat OpenShift AI Self-Managed (RHOAI) installed
2. **KServe** installed and configured on the cluster
3. **vLLM Multi-Node Runtime Template** - The `vllm-multinode-runtime-template` must be available in the `redhat-ods-applications` namespace (or equivalent). This template is used to create the ServingRuntime in your target namespace.
4. **Storage Class** (`efs-sc-rwx`) configured for ReadWriteMany access mode (required for multi-node access)
5. **GPU Nodes** - Multiple GPU nodes available in your cluster to distribute the model workload
6. **Namespace** `kserve-demo` (or modify the namespace in all manifests)
7. **OpenShift CLI** (`oc`) installed and configured
8. **Cluster Admin** or appropriate permissions to create PVCs, Pods, ServingRuntimes, and InferenceServices

## Deployment Steps

### Step 1: Create the Namespace (if it doesn't exist)
```bash
oc new-project kserve-demo
```

### Step 2: Create the PersistentVolumeClaim

Create a PVC to store the model files. This PVC uses ReadWriteMany access mode to allow multiple pods to access the model simultaneously. **ReadWriteMany access mode is required** for multi-node inferencing because multiple pods need to access the same model files concurrently.

**Important**: Ensure your storage class supports ReadWriteMany access mode. Common options include:
- **EFS (Elastic File System)** - AWS EFS CSI driver
- **NFS** - Network File System
- **CephFS** - Ceph File System
- **EBS with ReadWriteMany** - Requires additional configuration

**Note**: In this example, we use `efs-sc-rwx` storage class. If using a different storage class, update the `storageClassName` in `model-pvc.yaml`.

```bash
oc apply -f model-pvc.yaml
```

Verify the PVC is created and bound:

```bash
oc get pvc granite-8b-instruct
```

The PVC should show status as `Bound`. If it remains in `Pending` state, check your storage class configuration.

### Step 3: Download the Model

Deploy a Pod to download the model from HuggingFace to the PVC:

```bash
oc apply -f download_model.yaml
```

Monitor the download progress:

```bash
# Watch the pod status
oc get pod hf-download-granite-3-3-8b-model -w

# Check logs
oc logs -f hf-download-granite-3-3-8b-model -c download-model
```

**Note**: The download may take 15-30 minutes depending on your network speed and cluster resources. The model is approximately 16GB.

Wait for the pod to complete successfully:

```bash
oc get pod hf-download-granite-3-3-8b-model
# Should show Status: Completed
```

### Step 4: Create the vLLM Multi-Node Runtime

Before deploying the InferenceService, you must create the `vllm-multinode-runtime` ServingRuntime in your namespace. This runtime is required for multi-node inferencing.

The runtime template is typically available in the `redhat-ods-applications` namespace. Create it in your target namespace:

```bash
oc process vllm-multinode-runtime-template -n redhat-ods-applications | oc apply -n kserve-demo -f -
```

**Note**: If the template is in a different namespace, adjust the namespace accordingly. You can check available templates:

```bash
oc get templates -n redhat-ods-applications | grep vllm
```

Verify the ServingRuntime was created:

```bash
oc get servingruntime vllm-multinode-runtime -n kserve-demo

# Check detailed configuration
oc describe servingruntime vllm-multinode-runtime -n kserve-demo
```

The ServingRuntime should show as `Ready` or `Available`. This runtime provides the necessary configuration for vLLM multi-node inferencing.

### Step 5: Deploy the InferenceService

Once the model download is complete and the ServingRuntime is created, deploy the InferenceService:

```bash
oc apply -f InferenceService.yaml
```

**Key Configuration Notes**:
- The InferenceService uses `vllm-multinode-runtime` which is specifically designed for multi-node inferencing
- `pipelineParallelSize: 2` creates 2 pods, each handling a portion of the model layers
- `tensorParallelSize: 1` means no tensor parallelism within each node (each pod uses a single GPU)
- `RawDeployment` mode is used for direct pod deployment without autoscaling
- The `storageUri` uses the `pvc://` scheme to reference the model from the PVC

Monitor the deployment:

```bash
# Check InferenceService status
oc get inferenceservice multi-node-granite3-3-8b-instruct

# Check pods created by the InferenceService
oc get pods -l serving.kserve.io/inferenceservice=multi-node-granite3-3-8b-instruct

# Watch for all pods to be ready
oc get pods -l serving.kserve.io/inferenceservice=multi-node-granite3-3-8b-instruct -w

# Check detailed status
oc describe inferenceservice multi-node-granite3-3-8b-instruct
```

The InferenceService will create multiple pods (one per pipeline stage). With `pipelineParallelSize: 2`, you should see 2 pods running. Each pod will be scheduled on a different node if node selectors or anti-affinity rules are configured.

**Note**: For large models or when using node autoscaling, the deployment may take longer than the default 10-minute timeout. If needed, you can increase the timeout by adding the following annotation to the InferenceService:

```yaml
spec:
  predictor:
    annotations:
      serving.knative.dev/progress-deadline: 30m
```

### Step 6: Verify the Deployment

1. **Check InferenceService Status**:
   ```bash
   oc get inferenceservice multi-node-granite3-3-8b-instruct -o yaml
   ```

2. **Get the Service URL**:
   ```bash
   oc get inferenceservice multi-node-granite3-3-8b-instruct -o jsonpath='{.status.url}'
   ```

3. **Test the Inference Endpoint**:
   ```bash
   # Get the service URL
   SERVICE_URL=$(oc get inferenceservice multi-node-granite3-3-8b-instruct -o jsonpath='{.status.url}')
   
   # Test with a sample request
   curl -X POST "$SERVICE_URL/v1/completions" \
     -H "Content-Type: application/json" \
     -d '{
       "prompt": "What is artificial intelligence?",
       "max_tokens": 100
     }'
   ```

## Configuration Details

### InferenceService Configuration

The InferenceService is configured for multi-node inferencing using the vLLM framework:

- **Deployment Mode**: `RawDeployment` - Direct pod deployment without autoscaling. This is required for multi-node deployments.
- **Autoscaler**: Disabled (`autoscalerClass: none`) - Autoscaling is not supported with multi-node inferencing
- **Runtime**: `vllm-multinode-runtime` - Custom runtime for multi-node inferencing. This runtime uses the same image as the vLLM NVIDIA GPU ServingRuntime for KServe but includes additional configuration for multi-GPU inferencing.
- **Model Format**: `vLLM` - Specifies the model serving framework
- **Pipeline Parallelism**: `pipelineParallelSize: 2` - Splits the model across 2 nodes/pods. Each pod handles a portion of the model layers sequentially.
- **Tensor Parallelism**: `tensorParallelSize: 1` - No tensor parallelism within each node. Each pod uses a single GPU. Increase this value if you want to use multiple GPUs per node (requires GPUs with NVLink or similar high-speed interconnects).
- **Storage URI**: `pvc://granite-8b-instruct/ibm-granite/granite-3.3-8b-instruct` - References the model from the PVC using the `pvc://` scheme. The format is `pvc://<pvc-name>/<path-to-model>`
- **Visibility**: `exposed` - Makes the service accessible from outside the cluster
- **Dashboard**: Enabled (`opendatahub.io/dashboard: 'true'`) - Makes the service visible in the OpenShift AI dashboard

### Storage Configuration

- **PVC Name**: `granite-8b-instruct`
- **Size**: 60Gi (sufficient for the model and additional files)
- **Access Mode**: ReadWriteMany (required for multi-node access)
- **Storage Class**: `efs-sc-rwx` (EFS-based storage)

## Troubleshooting

### PVC Not Binding

If the PVC remains in `Pending` state:
- Verify the storage class exists: `oc get storageclass efs-sc-rwx`
- Check if your cluster has available storage
- Review PVC events: `oc describe pvc granite-8b-instruct`

### Model Download Fails

If the download pod fails:
- Check pod logs: `oc logs hf-download-granite-3-3-8b-model -c download-model`
- Verify network connectivity to HuggingFace
- Ensure the PVC is bound before starting the download
- Check if the init container completed successfully

### InferenceService Pods Not Starting

If pods are not becoming ready:
- **Verify the ServingRuntime exists**: `oc get servingruntime vllm-multinode-runtime -n kserve-demo` - The runtime must be created before deploying the InferenceService
- Check pod logs: `oc logs <pod-name>` (check logs for each pod in the pipeline)
- Verify the model path exists in the PVC: `oc exec -it <pod-name> -- ls -la /mnt/models/`
- Check resource quotas: `oc describe quota -n kserve-demo`
- Verify the vLLM multi-node runtime is available and ready: `oc get servingruntimes -n kserve-demo` (look for `vllm-multinode-runtime`)
- Check if GPU resources are available: `oc describe node | grep -i gpu`
- Verify node selectors and tolerations if configured
- Check for scheduling issues: `oc describe pod <pod-name>` and look for events
- Ensure multiple GPU nodes are available if using node anti-affinity
- Check if the runtime template exists: `oc get templates -n redhat-ods-applications | grep vllm-multinode`

### Access Issues

If you cannot access the inference endpoint:
- Verify the service is exposed: Check `networking.kserve.io/visibility: exposed` label
- Check network policies: `oc get networkpolicies -n kserve-demo`
- Verify the route/ingress is created: `oc get routes` or `oc get ingress`

## Cleanup

To remove all resources:

```bash
# Delete InferenceService
oc delete inferenceservice multi-node-granite3-3-8b-instruct

# Delete download pod (if still exists)
oc delete pod hf-download-granite-3-3-8b-model

# Delete PVC (this will delete the model data)
oc delete pvc granite-8b-instruct

# Optional: Delete namespace
oc delete namespace kserve-demo
```

## Customization

### Changing the Model

To use a different model:
1. Update the model path in `InferenceService.yaml` (`storageUri`)
2. Update the HuggingFace model ID in `download_model.yaml` (args)
3. Update the PVC size in `model-pvc.yaml` if needed

### Adjusting Parallelism

**Pipeline Parallelism** (`pipelineParallelSize`):
- Controls how many nodes/pods the model is split across
- Each pod handles a sequential portion of the model layers
- Increase this value to distribute larger models across more nodes
- Ensure you have enough GPU nodes available in your cluster
- Example: `pipelineParallelSize: 4` splits the model across 4 nodes

**Tensor Parallelism** (`tensorParallelSize`):
- Controls how many GPUs are used within each node/pod
- Requires GPUs with high-speed interconnects (NVLink, InfiniBand, etc.)
- Increase this value to use multiple GPUs per node
- Example: `tensorParallelSize: 2` uses 2 GPUs per pod
- **Note**: Total GPUs needed = `pipelineParallelSize × tensorParallelSize`

**Example Configuration**:
- 4 nodes, 2 GPUs each: `pipelineParallelSize: 4`, `tensorParallelSize: 2` (8 total GPUs)
- 2 nodes, 1 GPU each: `pipelineParallelSize: 2`, `tensorParallelSize: 1` (2 total GPUs - current configuration)

### Using a Different Namespace

Update the `namespace` field in:
- `model-pvc.yaml`
- `download_model.yaml`

The InferenceService will use the namespace where it's applied.

## Additional Configuration Options

### Deploying from OCI Container Image

Instead of using a PVC, you can deploy models from an OCI container image. Update the `storageUri` in the InferenceService:

```yaml
spec:
  predictor:
    model:
      storageUri: oci://<registry>/<repository>:<tag>
```

### Node Selection and Affinity

To ensure pods are scheduled on specific GPU nodes, you can add node selectors or affinity rules to the InferenceService. This is particularly important for multi-node deployments to ensure pods are distributed across different nodes.

### Timeout Configuration

For large models or slow storage, increase the deployment timeout:

```yaml
spec:
  predictor:
    annotations:
      serving.knative.dev/progress-deadline: 30m  # or higher
```

## References

- [Red Hat OpenShift AI - Deploying Models Using Multiple GPU Nodes](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/2.25/html/managing_and_monitoring_models/managing_and_monitoring_models_on_the_single_model_serving_platform#deploying-models-using-multiple-gpu-nodes_cluster-admin)
- [KServe Documentation](https://kserve.github.io/website/)
- [vLLM Documentation](https://docs.vllm.ai/)
- [OpenShift AI Documentation](https://access.redhat.com/documentation/en-us/red_hat_openshift_ai/)
