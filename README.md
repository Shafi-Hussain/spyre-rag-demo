# Spyre & RHOAI Operator Prerequisites
Apply the machine configs [README.md](spyre-setup-yamls/README.md)

Operators to Install:
- cert-manager Operator for Red Hat OpenShift
- Node Feature Discovery Operator
- Secondary Scheduler Operator for Red Hat OpenShift
- IBM Spyre Operator
- RedHat OpenShift AI Operator

Initialization:
- `NFD Operator` &rarr; Create the NFD instance
- `Spyre Operator` &rarr; Create the SpyreClusterPolicy (remove `externalDeviceReservation` from spec)
- `RHOAI Operator` &rarr; Create a DataScienceCluster (enable: `dashboard`, `kserve`, `workbenches`)

|Model|Usage|CPU|Mem(Gi)|Spyre|
|-|-|-|-|-|
|[granite-embedding-30m-english](https://huggingface.co/ibm-granite/granite-embedding-30m-english)|Embedding|8|32|1|
|[granite-3.3-8b-instruct](https://huggingface.co/ibm-granite/granite-3.3-8b-instruct)|Entity Extraction|16|128|1|
|[bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)|Reranker|8|128|1|
|[granite-3.3-8b-instruct](https://huggingface.co/ibm-granite/granite-3.3-8b-instruct)|RAG LLM|32|512|4|
---

### Demo

Create a new project `rhoai-spyre`. The examples are namespaced to `rhoai-spyre`.

```shell
cd example/

# create hardwareprofiles to allocate spyre resources
ls *-profile.yaml | xargs -I {} oc apply -f {}

# deploy the models
# NOTE: sleep for 2s to avoid crashing inferenceservice.kserve-webhook-server.validator
ls *-isvc.yaml | xargs -I {} sh -c "oc apply -f {}; sleep 2"

# deploy neo4j
NEO4J_IMAGE="" # set ppc64le neo4j image
DOMAIN=$(oc get ingress.config.openshift.io cluster -o jsonpath='{.spec.domain}')
sed -i "s#<DOMAIN>#${DOMAIN}#g; s#<NEO4J_IMAGE>#${NEO4J_IMAGE}#g" 5-neo4j-deploy.yaml
oc apply -f 5-neo4j-deploy.yaml

# create role binding for jupyter user to access kubernetes resources
oc apply -f 7-role-binding-jupyter.yaml
```

Run the notebook in workbenches