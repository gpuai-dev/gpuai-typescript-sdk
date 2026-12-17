# @gpuai/sdk@0.5.12

A TypeScript SDK client for the api.gpu.ai API.

## Usage

First, install the SDK from npm.

```bash
npm install @gpuai/sdk --save
```

Next, try it out.


```ts
import {
  Configuration,
  AutolaunchApi,
} from '@gpuai/sdk';
import type { CreateAutolaunchRuleRequest } from '@gpuai/sdk';

async function example() {
  console.log("🚀 Testing @gpuai/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: bearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AutolaunchApi(config);

  const body = {
    // AutolaunchRuleCreate
    autolaunchRuleCreate: ...,
    // string (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies CreateAutolaunchRuleRequest;

  try {
    const data = await api.createAutolaunchRule(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```


## Documentation

### API Endpoints

All URIs are relative to *https://api.gpu.ai/v1*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*AutolaunchApi* | [**createAutolaunchRule**](docs/AutolaunchApi.md#createautolaunchrule) | **POST** /autolaunch-rules | Create an auto-launch rule (pre-approves a bounded, unattended spend)
*AutolaunchApi* | [**deleteAutolaunchRule**](docs/AutolaunchApi.md#deleteautolaunchrule) | **DELETE** /autolaunch-rules/{id} | Cancel an auto-launch rule
*AutolaunchApi* | [**disarmAutolaunchRule**](docs/AutolaunchApi.md#disarmautolaunchrule) | **PATCH** /autolaunch-rules/{id} | Disarm an auto-launch rule
*AutolaunchApi* | [**getAutolaunchRule**](docs/AutolaunchApi.md#getautolaunchrule) | **GET** /autolaunch-rules/{id} | Get an auto-launch rule
*AutolaunchApi* | [**listAutolaunchRules**](docs/AutolaunchApi.md#listautolaunchrules) | **GET** /autolaunch-rules | List auto-launch rules
*BillingApi* | [**createCardCheckout**](docs/BillingApi.md#createcardcheckoutoperation) | **POST** /billing/deposits/card/checkout | Top up the balance with Stripe Checkout
*BillingApi* | [**createCardDeposit**](docs/BillingApi.md#createcarddepositoperation) | **POST** /billing/deposits/card | Top up the balance by charging a saved card
*BillingApi* | [**createCryptoDeposit**](docs/BillingApi.md#createcryptodepositoperation) | **POST** /billing/deposits/crypto | Create a stablecoin deposit
*BillingApi* | [**downloadInvoicePdf**](docs/BillingApi.md#downloadinvoicepdf) | **GET** /billing/invoices/{id}/pdf | Download an invoice PDF
*BillingApi* | [**getBalance**](docs/BillingApi.md#getbalance) | **GET** /billing/balance | Get the org credit balance
*BillingApi* | [**getBillingDetails**](docs/BillingApi.md#getbillingdetails) | **GET** /billing/details | Get billing details
*BillingApi* | [**getCardDeposit**](docs/BillingApi.md#getcarddeposit) | **GET** /billing/deposits/card/{id} | Get a card deposit\&#39;s status
*BillingApi* | [**getDeposit**](docs/BillingApi.md#getdeposit) | **GET** /billing/deposits/{id} | Get one stablecoin deposit
*BillingApi* | [**getSpendingLimit**](docs/BillingApi.md#getspendinglimit) | **GET** /billing/spending-limit | Get the org spending limit
*BillingApi* | [**listDeposits**](docs/BillingApi.md#listdeposits) | **GET** /billing/deposits | List stablecoin deposits
*BillingApi* | [**listInvoices**](docs/BillingApi.md#listinvoices) | **GET** /billing/invoices | List invoices
*BillingApi* | [**listPaymentMethods**](docs/BillingApi.md#listpaymentmethods) | **GET** /billing/payment-methods | List saved cards
*BillingApi* | [**updateBillingDetails**](docs/BillingApi.md#updatebillingdetailsoperation) | **PATCH** /billing/details | Update billing details
*BillingApi* | [**updateSpendingLimit**](docs/BillingApi.md#updatespendinglimitoperation) | **PUT** /billing/spending-limit | Set the org spending limit
*ClustersApi* | [**createCluster**](docs/ClustersApi.md#createcluster) | **POST** /clusters | Create a cluster
*ClustersApi* | [**deleteCluster**](docs/ClustersApi.md#deletecluster) | **DELETE** /clusters/{id} | Delete a cluster
*ClustersApi* | [**deleteClusterQueue**](docs/ClustersApi.md#deleteclusterqueue) | **DELETE** /clusters/{id}/queues/{name} | Delete a scheduler queue
*ClustersApi* | [**getCluster**](docs/ClustersApi.md#getcluster) | **GET** /clusters/{id} | Get a cluster
*ClustersApi* | [**getClusterGPUMetrics**](docs/ClustersApi.md#getclustergpumetrics) | **GET** /clusters/{id}/gpu-metrics | Read the GPU metrics of a cluster
*ClustersApi* | [**getClusterKubeconfig**](docs/ClustersApi.md#getclusterkubeconfig) | **GET** /clusters/{id}/kubeconfig | Get a kubeconfig for a cluster
*ClustersApi* | [**getClusterTrial**](docs/ClustersApi.md#getclustertrial) | **GET** /clusters/trial | Whether this organization\&#39;s first Ray clusters are free
*ClustersApi* | [**kubernetesProxyGet**](docs/ClustersApi.md#kubernetesproxyget) | **GET** /clusters/{id}/kubernetes/{path} | Kubernetes API (GET)
*ClustersApi* | [**kubernetesProxyPost**](docs/ClustersApi.md#kubernetesproxypost) | **POST** /clusters/{id}/kubernetes/{path} | Kubernetes API (POST)
*ClustersApi* | [**listClusterGPUTypes**](docs/ClustersApi.md#listclustergputypes) | **GET** /clusters/gpu-types | List the machines clusters can start now
*ClustersApi* | [**listClusterQueues**](docs/ClustersApi.md#listclusterqueues) | **GET** /clusters/{id}/queues | List a cluster\&#39;s scheduler queues
*ClustersApi* | [**listClusters**](docs/ClustersApi.md#listclusters) | **GET** /clusters | List clusters
*ClustersApi* | [**rayProxyGet**](docs/ClustersApi.md#rayproxyget) | **GET** /clusters/{id}/ray/{path} | Ray dashboard and job API (GET)
*ClustersApi* | [**rayProxyPost**](docs/ClustersApi.md#rayproxypost) | **POST** /clusters/{id}/ray/{path} | Ray dashboard and job API (POST)
*ClustersApi* | [**resizeCluster**](docs/ClustersApi.md#resizecluster) | **PATCH** /clusters/{id} | Resize a cluster
*ClustersApi* | [**setClusterQueue**](docs/ClustersApi.md#setclusterqueue) | **PUT** /clusters/{id}/queues/{name} | Create or update a scheduler queue
*CommunityApi* | [**delistCommunityMachine**](docs/CommunityApi.md#delistcommunitymachine) | **POST** /community/machines/{id}/delist | Delist a Community Cloud machine
*CommunityApi* | [**enableCommunitySupplier**](docs/CommunityApi.md#enablecommunitysupplier) | **POST** /community/suppliers | Enable the Community Cloud supplier role
*CommunityApi* | [**getCommunitySupplierMe**](docs/CommunityApi.md#getcommunitysupplierme) | **GET** /community/suppliers/me | Get the caller\&#39;s Community Cloud supplier
*CommunityApi* | [**listCommunityMachines**](docs/CommunityApi.md#listcommunitymachines) | **GET** /community/machines | List your Community Cloud machines
*CommunityApi* | [**reclaimCommunityMachine**](docs/CommunityApi.md#reclaimcommunitymachine) | **POST** /community/machines/{id}/reclaim | Reclaim a spot-tier Community Cloud machine
*CommunityApi* | [**registerCommunityMachine**](docs/CommunityApi.md#registercommunitymachineoperation) | **POST** /community/machines | Register a Community Cloud machine
*EndpointsApi* | [**createEndpoint**](docs/EndpointsApi.md#createendpoint) | **POST** /endpoints | Create a model endpoint
*EndpointsApi* | [**createEndpointChatCompletion**](docs/EndpointsApi.md#createendpointchatcompletion) | **POST** /endpoints/{id}/openai/v1/chat/completions | Chat completion on a model endpoint (OpenAI-compatible)
*EndpointsApi* | [**createEndpointCompletion**](docs/EndpointsApi.md#createendpointcompletion) | **POST** /endpoints/{id}/openai/v1/completions | Text completion on a model endpoint (OpenAI-compatible)
*EndpointsApi* | [**deleteEndpoint**](docs/EndpointsApi.md#deleteendpoint) | **DELETE** /endpoints/{id} | Delete a model endpoint
*EndpointsApi* | [**getEndpoint**](docs/EndpointsApi.md#getendpoint) | **GET** /endpoints/{id} | Get a model endpoint
*EndpointsApi* | [**listEndpointModels**](docs/EndpointsApi.md#listendpointmodels) | **GET** /endpoints/{id}/openai/v1/models | List the model an endpoint serves (OpenAI-compatible)
*EndpointsApi* | [**listEndpoints**](docs/EndpointsApi.md#listendpoints) | **GET** /endpoints | List model endpoints
*EndpointsApi* | [**updateEndpoint**](docs/EndpointsApi.md#updateendpoint) | **PATCH** /endpoints/{id} | Change a model endpoint\&#39;s autoscaling settings
*EnvironmentsApi* | [**getEnvironments**](docs/EnvironmentsApi.md#getenvironments) | **GET** /environments | List launch environments (no auth required)
*FineTuningApi* | [**cancelFineTuningJob**](docs/FineTuningApi.md#cancelfinetuningjob) | **POST** /fine_tuning/jobs/{id}/cancel | Cancel a fine-tuning job (OpenAI-compatible)
*FineTuningApi* | [**createFile**](docs/FineTuningApi.md#createfile) | **POST** /files | Upload a fine-tuning dataset file (OpenAI-compatible)
*FineTuningApi* | [**createFineTuningJob**](docs/FineTuningApi.md#createfinetuningjoboperation) | **POST** /fine_tuning/jobs | Create a managed fine-tuning job (OpenAI-compatible)
*FineTuningApi* | [**getFineTuningJob**](docs/FineTuningApi.md#getfinetuningjob) | **GET** /fine_tuning/jobs/{id} | Retrieve a fine-tuning job (OpenAI-compatible)
*FineTuningApi* | [**listFineTuningJobEvents**](docs/FineTuningApi.md#listfinetuningjobevents) | **GET** /fine_tuning/jobs/{id}/events | List fine-tuning job events (OpenAI-compatible)
*FineTuningApi* | [**listFineTuningJobs**](docs/FineTuningApi.md#listfinetuningjobs) | **GET** /fine_tuning/jobs | List fine-tuning jobs (OpenAI-compatible)
*FineTuningApi* | [**retrieveFile**](docs/FineTuningApi.md#retrievefile) | **GET** /files/{id} | Retrieve a file (OpenAI-compatible)
*FunctionsApi* | [**activateFunctionVersion**](docs/FunctionsApi.md#activatefunctionversion) | **POST** /functions/{id}/versions/{version_id}/activate | Confirm a version\&#39;s upload and make it current
*FunctionsApi* | [**cancelFunctionRun**](docs/FunctionsApi.md#cancelfunctionrun) | **POST** /functions/{id}/runs/{run_id}/cancel | Cancel a run
*FunctionsApi* | [**createFunction**](docs/FunctionsApi.md#createfunctionoperation) | **POST** /functions | Get or create a function by name
*FunctionsApi* | [**createFunctionRun**](docs/FunctionsApi.md#createfunctionrunoperation) | **POST** /functions/{id}/runs | Call a function
*FunctionsApi* | [**createFunctionVersion**](docs/FunctionsApi.md#createfunctionversionoperation) | **POST** /functions/{id}/versions | Register a version of a function
*FunctionsApi* | [**deleteFunction**](docs/FunctionsApi.md#deletefunction) | **DELETE** /functions/{id} | Delete a function
*FunctionsApi* | [**getFunction**](docs/FunctionsApi.md#getfunction) | **GET** /functions/{id} | Get a function
*FunctionsApi* | [**getFunctionRun**](docs/FunctionsApi.md#getfunctionrun) | **GET** /functions/{id}/runs/{run_id} | Get a run
*FunctionsApi* | [**getFunctionRunLogs**](docs/FunctionsApi.md#getfunctionrunlogs) | **GET** /functions/{id}/runs/{run_id}/logs | Read a run\&#39;s output
*FunctionsApi* | [**getFunctionTrial**](docs/FunctionsApi.md#getfunctiontrial) | **GET** /functions/trial | Whether this organization\&#39;s first function runs are free
*FunctionsApi* | [**listFunctionRuns**](docs/FunctionsApi.md#listfunctionruns) | **GET** /functions/{id}/runs | List a function\&#39;s runs
*FunctionsApi* | [**listFunctions**](docs/FunctionsApi.md#listfunctions) | **GET** /functions | List functions
*GpuTypesApi* | [**listGpuTypes**](docs/GpuTypesApi.md#listgputypes) | **GET** /gpu-types | List available GPU types (no auth required)
*InferenceApi* | [**cancelVideo**](docs/InferenceApi.md#cancelvideo) | **POST** /videos/{id}/cancel | Cancel a video generation job
*InferenceApi* | [**createChatCompletion**](docs/InferenceApi.md#createchatcompletion) | **POST** /chat/completions | Create a chat completion (OpenAI-compatible)
*InferenceApi* | [**createEmbeddings**](docs/InferenceApi.md#createembeddings) | **POST** /embeddings | Create embeddings (OpenAI-compatible)
*InferenceApi* | [**createImage**](docs/InferenceApi.md#createimage) | **POST** /images/generations | Create image (OpenAI-compatible)
*InferenceApi* | [**createVideo**](docs/InferenceApi.md#createvideo) | **POST** /videos | Create a video generation job (async)
*InferenceApi* | [**getDataRetention**](docs/InferenceApi.md#getdataretention) | **GET** /organization/data-retention | Get the org zero data retention setting
*InferenceApi* | [**getModel**](docs/InferenceApi.md#getmodel) | **GET** /models/{id} | Get a specific model (OpenAI-compatible)
*InferenceApi* | [**getVideo**](docs/InferenceApi.md#getvideo) | **GET** /videos/{id} | Get a video generation job
*InferenceApi* | [**getVideoContent**](docs/InferenceApi.md#getvideocontent) | **GET** /videos/{id}/content | Download a completed video artifact
*InferenceApi* | [**listModels**](docs/InferenceApi.md#listmodels) | **GET** /models | List available models (OpenAI-compatible)
*InferenceApi* | [**listVideos**](docs/InferenceApi.md#listvideos) | **GET** /videos | List video generation jobs
*InferenceApi* | [**updateDataRetention**](docs/InferenceApi.md#updatedataretentionoperation) | **PUT** /organization/data-retention | Turn zero data retention on or off for the org
*InstancesApi* | [**createInstance**](docs/InstancesApi.md#createinstanceoperation) | **POST** /instances | Create an instance (async — returns 202 + Operation-Id header)
*InstancesApi* | [**deleteInstance**](docs/InstancesApi.md#deleteinstance) | **DELETE** /instances/{id} | Terminate an instance (idempotent)
*InstancesApi* | [**getDedicatedIpOffer**](docs/InstancesApi.md#getdedicatedipoffer) | **GET** /dedicated-ip | Get the dedicated public IP add-on offer
*InstancesApi* | [**getInstance**](docs/InstancesApi.md#getinstance) | **GET** /instances/{id} | Get an instance
*InstancesApi* | [**getInstanceGpuSuggestion**](docs/InstancesApi.md#getinstancegpusuggestion) | **GET** /instances/{id}/gpu-suggestion | Suggest a lower-priced GPU for an instance
*InstancesApi* | [**listInstances**](docs/InstancesApi.md#listinstances) | **GET** /instances | List instances
*InstancesApi* | [**updateInstance**](docs/InstancesApi.md#updateinstanceoperation) | **PATCH** /instances/{id} | Update an instance (name, and dedicated IP PROXY protocol)
*JobsApi* | [**cancelJob**](docs/JobsApi.md#canceljob) | **POST** /jobs/{id}/cancel | Cancel a job
*JobsApi* | [**createJob**](docs/JobsApi.md#createjob) | **POST** /jobs | Submit a job
*JobsApi* | [**createJobInput**](docs/JobsApi.md#createjobinput) | **POST** /jobs/inputs | Upload a file for a job to read
*JobsApi* | [**getJob**](docs/JobsApi.md#getjob) | **GET** /jobs/{id} | Get a job
*JobsApi* | [**getJobGPUMetrics**](docs/JobsApi.md#getjobgpumetrics) | **GET** /jobs/{id}/gpu-metrics | Read the GPU metrics of a job
*JobsApi* | [**getJobLogs**](docs/JobsApi.md#getjoblogs) | **GET** /jobs/{id}/logs | Read a job\&#39;s output
*JobsApi* | [**getJobOutputs**](docs/JobsApi.md#getjoboutputs) | **GET** /jobs/{id}/outputs | Download what a job wrote to /outputs
*JobsApi* | [**getJobTelemetry**](docs/JobsApi.md#getjobtelemetry) | **GET** /jobs/{id}/telemetry | Read a job\&#39;s GPU memory telemetry
*JobsApi* | [**getJobTrial**](docs/JobsApi.md#getjobtrial) | **GET** /jobs/trial | Whether this organization\&#39;s first jobs are free
*JobsApi* | [**listJobGpuTypes**](docs/JobsApi.md#listjobgputypes) | **GET** /jobs/gpu-types | List the GPU types a job can run on
*JobsApi* | [**listJobs**](docs/JobsApi.md#listjobs) | **GET** /jobs | List jobs
*JobsApi* | [**rerunJob**](docs/JobsApi.md#rerunjob) | **POST** /jobs/{id}/rerun | Run a job again
*MarketApi* | [**getMarketHistory**](docs/MarketApi.md#getmarkethistory) | **GET** /market-history | Get a GPU\&#39;s price and availability over time
*MetaApi* | [**getHealth**](docs/MetaApi.md#gethealth) | **GET** /health | Liveness probe
*MetaApi* | [**getOpenApiSpec**](docs/MetaApi.md#getopenapispec) | **GET** /openapi.json | OpenAPI 3.1 specification
*OperationsApi* | [**cancelOperation**](docs/OperationsApi.md#canceloperation) | **POST** /operations/{id}/cancel | Cancel a launch that has not created its instance yet
*OperationsApi* | [**getOperation**](docs/OperationsApi.md#getoperation) | **GET** /operations/{id} | Get an async operation status
*PricingApi* | [**listPricing**](docs/PricingApi.md#listpricing) | **GET** /pricing | List pricing per GPU type + region (no auth required)
*RegistryCredentialsApi* | [**createRegistryCredential**](docs/RegistryCredentialsApi.md#createregistrycredentialoperation) | **POST** /registry-credentials | Store a registry credential
*RegistryCredentialsApi* | [**deleteRegistryCredential**](docs/RegistryCredentialsApi.md#deleteregistrycredential) | **DELETE** /registry-credentials/{id} | Delete a registry credential
*RegistryCredentialsApi* | [**listRegistryCredentials**](docs/RegistryCredentialsApi.md#listregistrycredentials) | **GET** /registry-credentials | List registry credentials
*SandboxesApi* | [**cancelSandboxExec**](docs/SandboxesApi.md#cancelsandboxexec) | **POST** /sandboxes/{id}/execs/{exec_id}/cancel | Cancel a command
*SandboxesApi* | [**closeSandboxPort**](docs/SandboxesApi.md#closesandboxport) | **DELETE** /sandboxes/{id}/ports/{port} | Close a sandbox port
*SandboxesApi* | [**createSandbox**](docs/SandboxesApi.md#createsandbox) | **POST** /sandboxes | Create a sandbox
*SandboxesApi* | [**downloadSandboxFile**](docs/SandboxesApi.md#downloadsandboxfile) | **GET** /sandboxes/{id}/files/content | Download a file from a sandbox
*SandboxesApi* | [**execSandbox**](docs/SandboxesApi.md#execsandbox) | **POST** /sandboxes/{id}/exec | Run a command or Python code
*SandboxesApi* | [**getSandbox**](docs/SandboxesApi.md#getsandbox) | **GET** /sandboxes/{id} | Get a sandbox
*SandboxesApi* | [**getSandboxExec**](docs/SandboxesApi.md#getsandboxexec) | **GET** /sandboxes/{id}/execs/{exec_id} | Get a command
*SandboxesApi* | [**getSandboxExecOutput**](docs/SandboxesApi.md#getsandboxexecoutput) | **GET** /sandboxes/{id}/execs/{exec_id}/output | Read a command\&#39;s output
*SandboxesApi* | [**getSandboxLimits**](docs/SandboxesApi.md#getsandboxlimits) | **GET** /sandboxes/limits | Get sandbox limits
*SandboxesApi* | [**getSandboxTrial**](docs/SandboxesApi.md#getsandboxtrial) | **GET** /sandboxes/trial | Whether this organization\&#39;s first sandboxes are free
*SandboxesApi* | [**listSandboxExecs**](docs/SandboxesApi.md#listsandboxexecs) | **GET** /sandboxes/{id}/execs | List a sandbox\&#39;s commands
*SandboxesApi* | [**listSandboxFiles**](docs/SandboxesApi.md#listsandboxfiles) | **GET** /sandboxes/{id}/files | List files in a sandbox
*SandboxesApi* | [**listSandboxGPUTypes**](docs/SandboxesApi.md#listsandboxgputypes) | **GET** /sandboxes/gpu-types | List GPU types for sandboxes
*SandboxesApi* | [**listSandboxPorts**](docs/SandboxesApi.md#listsandboxports) | **GET** /sandboxes/{id}/ports | List a sandbox\&#39;s open ports
*SandboxesApi* | [**listSandboxes**](docs/SandboxesApi.md#listsandboxes) | **GET** /sandboxes | List sandboxes
*SandboxesApi* | [**openSandboxPort**](docs/SandboxesApi.md#opensandboxport) | **POST** /sandboxes/{id}/ports | Open a port as a private link
*SandboxesApi* | [**terminateSandbox**](docs/SandboxesApi.md#terminatesandbox) | **DELETE** /sandboxes/{id} | Terminate a sandbox
*SandboxesApi* | [**uploadSandboxFile**](docs/SandboxesApi.md#uploadsandboxfile) | **PUT** /sandboxes/{id}/files/content | Upload a file to a sandbox
*SecretsApi* | [**createSecret**](docs/SecretsApi.md#createsecret) | **POST** /secrets | Create a secret
*SecretsApi* | [**deleteSecret**](docs/SecretsApi.md#deletesecret) | **DELETE** /secrets/{name} | Delete a secret
*SecretsApi* | [**getSecret**](docs/SecretsApi.md#getsecret) | **GET** /secrets/{name} | Get a secret\&#39;s metadata
*SecretsApi* | [**importSecrets**](docs/SecretsApi.md#importsecrets) | **POST** /secrets/import | Import secrets
*SecretsApi* | [**listSecrets**](docs/SecretsApi.md#listsecrets) | **GET** /secrets | List secrets
*SecretsApi* | [**putSecret**](docs/SecretsApi.md#putsecret) | **PUT** /secrets/{name} | Create or replace a secret
*SshKeysApi* | [**createSshKey**](docs/SshKeysApi.md#createsshkeyoperation) | **POST** /ssh-keys | Create an SSH key
*SshKeysApi* | [**deleteSshKey**](docs/SshKeysApi.md#deletesshkey) | **DELETE** /ssh-keys/{id} | Delete an SSH key (idempotent — 404 on already-gone per D-07)
*SshKeysApi* | [**getSshKey**](docs/SshKeysApi.md#getsshkey) | **GET** /ssh-keys/{id} | Get an SSH key
*SshKeysApi* | [**listSshKeys**](docs/SshKeysApi.md#listsshkeys) | **GET** /ssh-keys | List SSH keys
*StorageApi* | [**createStorageBucket**](docs/StorageApi.md#createstoragebucketoperation) | **POST** /storage/buckets | Create a bucket
*StorageApi* | [**createStorageKey**](docs/StorageApi.md#createstoragekey) | **POST** /storage/keys | Create an access key
*StorageApi* | [**createStorageMount**](docs/StorageApi.md#createstoragemountoperation) | **POST** /storage/mounts | Mount a bucket as a shared folder
*StorageApi* | [**deleteStorageBucket**](docs/StorageApi.md#deletestoragebucket) | **DELETE** /storage/buckets/{name} | Delete a bucket
*StorageApi* | [**deleteStorageMount**](docs/StorageApi.md#deletestoragemount) | **DELETE** /storage/mounts/{id} | Detach a shared folder
*StorageApi* | [**getStorage**](docs/StorageApi.md#getstorage) | **GET** /storage | Get the storage endpoint, prices, and usage
*StorageApi* | [**getStorageBucket**](docs/StorageApi.md#getstoragebucket) | **GET** /storage/buckets/{name} | Get a bucket
*StorageApi* | [**getStorageMountScript**](docs/StorageApi.md#getstoragemountscript) | **GET** /storage/mount-script | Fetch the shared folder install script (machine side)
*StorageApi* | [**getStorageTrial**](docs/StorageApi.md#getstoragetrial) | **GET** /storage/trial | Whether this organization\&#39;s first storage is free
*StorageApi* | [**getStorageUsage**](docs/StorageApi.md#getstorageusage) | **GET** /storage/usage | Get storage usage and charges
*StorageApi* | [**listStorageBuckets**](docs/StorageApi.md#liststoragebuckets) | **GET** /storage/buckets | List buckets
*StorageApi* | [**listStorageKeys**](docs/StorageApi.md#liststoragekeys) | **GET** /storage/keys | List access keys
*StorageApi* | [**listStorageMounts**](docs/StorageApi.md#liststoragemounts) | **GET** /storage/mounts | List shared folders
*StorageApi* | [**revokeStorageKey**](docs/StorageApi.md#revokestoragekey) | **DELETE** /storage/keys/{id} | Revoke an access key
*StorageApi* | [**shareStorageObject**](docs/StorageApi.md#sharestorageobject) | **POST** /storage/buckets/{name}/share | Create a download link that expires
*TemplatesApi* | [**getTemplate**](docs/TemplatesApi.md#gettemplate) | **GET** /templates/{id} | Get one deployable application template
*TemplatesApi* | [**listTemplates**](docs/TemplatesApi.md#listtemplates) | **GET** /templates | List deployable application templates
*UsageApi* | [**listUsage**](docs/UsageApi.md#listusage) | **GET** /usage | Time-bucketed usage
*WatchApi* | [**createWatchRule**](docs/WatchApi.md#createwatchrule) | **POST** /watch-rules | Create a watch rule
*WatchApi* | [**deleteWatchRule**](docs/WatchApi.md#deletewatchrule) | **DELETE** /watch-rules/{id} | Delete a watch rule
*WatchApi* | [**getWatchRule**](docs/WatchApi.md#getwatchrule) | **GET** /watch-rules/{id} | Get a watch rule
*WatchApi* | [**listWatchRules**](docs/WatchApi.md#listwatchrules) | **GET** /watch-rules | List watch rules
*WatchApi* | [**updateWatchRule**](docs/WatchApi.md#updatewatchrule) | **PATCH** /watch-rules/{id} | Update a watch rule
*WebhooksApi* | [**createWebhookEndpoint**](docs/WebhooksApi.md#createwebhookendpointoperation) | **POST** /webhook-endpoints | Create a webhook endpoint
*WebhooksApi* | [**deleteWebhookEndpoint**](docs/WebhooksApi.md#deletewebhookendpoint) | **DELETE** /webhook-endpoints/{id} | Delete a webhook endpoint
*WebhooksApi* | [**getWebhookEndpoint**](docs/WebhooksApi.md#getwebhookendpoint) | **GET** /webhook-endpoints/{id} | Get a webhook endpoint
*WebhooksApi* | [**listWebhookEndpoints**](docs/WebhooksApi.md#listwebhookendpoints) | **GET** /webhook-endpoints | List webhook endpoints
*WorkspacesApi* | [**createWorkspace**](docs/WorkspacesApi.md#createworkspace) | **POST** /workspaces | Create a workspace
*WorkspacesApi* | [**deleteWorkspace**](docs/WorkspacesApi.md#deleteworkspace) | **DELETE** /workspaces/{id} | Delete a workspace
*WorkspacesApi* | [**getWorkspace**](docs/WorkspacesApi.md#getworkspace) | **GET** /workspaces/{id} | Get a workspace
*WorkspacesApi* | [**getWorkspaceTrial**](docs/WorkspacesApi.md#getworkspacetrial) | **GET** /workspaces/trial | Whether this organization\&#39;s first Cloud IDE sessions are free
*WorkspacesApi* | [**listWorkspaceGPUTypes**](docs/WorkspacesApi.md#listworkspacegputypes) | **GET** /workspaces/gpu-types | List the GPUs workspaces can start on now
*WorkspacesApi* | [**listWorkspaceTemplates**](docs/WorkspacesApi.md#listworkspacetemplates) | **GET** /workspace-templates | List workspace templates
*WorkspacesApi* | [**listWorkspaces**](docs/WorkspacesApi.md#listworkspaces) | **GET** /workspaces | List workspaces
*WorkspacesApi* | [**openWorkspace**](docs/WorkspacesApi.md#openworkspace) | **POST** /workspaces/{id}/open | Open a workspace or an app link
*WorkspacesApi* | [**startWorkspace**](docs/WorkspacesApi.md#startworkspace) | **POST** /workspaces/{id}/start | Start a workspace
*WorkspacesApi* | [**stopWorkspace**](docs/WorkspacesApi.md#stopworkspace) | **POST** /workspaces/{id}/stop | Stop a workspace
*WorkspacesApi* | [**updateWorkspace**](docs/WorkspacesApi.md#updateworkspace) | **PATCH** /workspaces/{id} | Change a workspace\&#39;s idle period


### Models

- [AutolaunchRule](docs/AutolaunchRule.md)
- [AutolaunchRuleCreate](docs/AutolaunchRuleCreate.md)
- [AutolaunchRuleDisarm](docs/AutolaunchRuleDisarm.md)
- [AutolaunchRulePage](docs/AutolaunchRulePage.md)
- [Balance](docs/Balance.md)
- [BillingDetails](docs/BillingDetails.md)
- [CardDeposit](docs/CardDeposit.md)
- [CardDepositStatus](docs/CardDepositStatus.md)
- [CardDepositStatusMatch](docs/CardDepositStatusMatch.md)
- [ChatChoice](docs/ChatChoice.md)
- [ChatCompletionRequest](docs/ChatCompletionRequest.md)
- [ChatCompletionRequestToolChoice](docs/ChatCompletionRequestToolChoice.md)
- [ChatCompletionResponse](docs/ChatCompletionResponse.md)
- [ChatJSONSchemaFormat](docs/ChatJSONSchemaFormat.md)
- [ChatMessage](docs/ChatMessage.md)
- [ChatNamedToolChoice](docs/ChatNamedToolChoice.md)
- [ChatNamedToolChoiceFunction](docs/ChatNamedToolChoiceFunction.md)
- [ChatResponseFormat](docs/ChatResponseFormat.md)
- [ChatTool](docs/ChatTool.md)
- [ChatToolCall](docs/ChatToolCall.md)
- [ChatToolCallFunction](docs/ChatToolCallFunction.md)
- [ChatToolFunction](docs/ChatToolFunction.md)
- [Cluster](docs/Cluster.md)
- [ClusterCreate](docs/ClusterCreate.md)
- [ClusterK8sNode](docs/ClusterK8sNode.md)
- [ClusterList](docs/ClusterList.md)
- [ClusterMachine](docs/ClusterMachine.md)
- [ClusterNodeCounts](docs/ClusterNodeCounts.md)
- [ClusterQueue](docs/ClusterQueue.md)
- [ClusterQueueList](docs/ClusterQueueList.md)
- [ClusterQueueSet](docs/ClusterQueueSet.md)
- [ClusterReport](docs/ClusterReport.md)
- [ClusterResize](docs/ClusterResize.md)
- [ClusterWorkload](docs/ClusterWorkload.md)
- [CommunityMachine](docs/CommunityMachine.md)
- [CommunityMachineDelistResult](docs/CommunityMachineDelistResult.md)
- [CommunityMachineRegistration](docs/CommunityMachineRegistration.md)
- [CommunitySupplier](docs/CommunitySupplier.md)
- [CreateCardCheckoutRequest](docs/CreateCardCheckoutRequest.md)
- [CreateCardDepositRequest](docs/CreateCardDepositRequest.md)
- [CreateCryptoDepositRequest](docs/CreateCryptoDepositRequest.md)
- [CreateFineTuningJobRequest](docs/CreateFineTuningJobRequest.md)
- [CreateFineTuningJobRequestGpuai](docs/CreateFineTuningJobRequestGpuai.md)
- [CreateFineTuningJobRequestMethod](docs/CreateFineTuningJobRequestMethod.md)
- [CreateFineTuningJobRequestMethodLora](docs/CreateFineTuningJobRequestMethodLora.md)
- [CreateFunctionRequest](docs/CreateFunctionRequest.md)
- [CreateFunctionRunRequest](docs/CreateFunctionRunRequest.md)
- [CreateFunctionVersionRequest](docs/CreateFunctionVersionRequest.md)
- [CreateInstanceRequest](docs/CreateInstanceRequest.md)
- [CreateInstanceRequestPortsInner](docs/CreateInstanceRequestPortsInner.md)
- [CreateRegistryCredentialRequest](docs/CreateRegistryCredentialRequest.md)
- [CreateSshKeyRequest](docs/CreateSshKeyRequest.md)
- [CreateStorageAccessKeyRequest](docs/CreateStorageAccessKeyRequest.md)
- [CreateStorageBucketRequest](docs/CreateStorageBucketRequest.md)
- [CreateStorageMountRequest](docs/CreateStorageMountRequest.md)
- [CreateWebhookEndpointRequest](docs/CreateWebhookEndpointRequest.md)
- [CreatedStorageAccessKey](docs/CreatedStorageAccessKey.md)
- [CreatedStorageMount](docs/CreatedStorageMount.md)
- [CryptoDeposit](docs/CryptoDeposit.md)
- [DataRetention](docs/DataRetention.md)
- [DedicatedIPOffer](docs/DedicatedIPOffer.md)
- [DedicatedIPRequest](docs/DedicatedIPRequest.md)
- [DedicatedIPUpdate](docs/DedicatedIPUpdate.md)
- [Embedding](docs/Embedding.md)
- [EmbeddingsRequest](docs/EmbeddingsRequest.md)
- [EmbeddingsRequestInput](docs/EmbeddingsRequestInput.md)
- [EmbeddingsResponse](docs/EmbeddingsResponse.md)
- [EmbeddingsUsage](docs/EmbeddingsUsage.md)
- [Endpoint](docs/Endpoint.md)
- [EndpointCreate](docs/EndpointCreate.md)
- [EndpointList](docs/EndpointList.md)
- [EndpointMachine](docs/EndpointMachine.md)
- [EndpointReplicaCounts](docs/EndpointReplicaCounts.md)
- [EndpointUpdate](docs/EndpointUpdate.md)
- [Environments](docs/Environments.md)
- [FileObject](docs/FileObject.md)
- [FineTuningJob](docs/FineTuningJob.md)
- [FineTuningJobError](docs/FineTuningJobError.md)
- [FineTuningJobEvent](docs/FineTuningJobEvent.md)
- [FineTuningJobEventList](docs/FineTuningJobEventList.md)
- [FineTuningJobList](docs/FineTuningJobList.md)
- [FineTuningJobMethod](docs/FineTuningJobMethod.md)
- [FrameworkVersion](docs/FrameworkVersion.md)
- [Function](docs/Function.md)
- [FunctionList](docs/FunctionList.md)
- [FunctionReplicaCounts](docs/FunctionReplicaCounts.md)
- [FunctionRun](docs/FunctionRun.md)
- [FunctionRunError](docs/FunctionRunError.md)
- [FunctionRunList](docs/FunctionRunList.md)
- [FunctionRunLogChunk](docs/FunctionRunLogChunk.md)
- [FunctionRunLogs](docs/FunctionRunLogs.md)
- [FunctionUpload](docs/FunctionUpload.md)
- [FunctionVersion](docs/FunctionVersion.md)
- [GPUMetrics](docs/GPUMetrics.md)
- [GPUMetricsChartsInner](docs/GPUMetricsChartsInner.md)
- [GPUMetricsChartsInnerSeriesInner](docs/GPUMetricsChartsInnerSeriesInner.md)
- [GPUStockList](docs/GPUStockList.md)
- [GPUStockType](docs/GPUStockType.md)
- [GPUType](docs/GPUType.md)
- [GPUTypePage](docs/GPUTypePage.md)
- [GetHealth200Response](docs/GetHealth200Response.md)
- [GpuSuggestion](docs/GpuSuggestion.md)
- [GpuSuggestionCheaper](docs/GpuSuggestionCheaper.md)
- [GpuSuggestionGpu](docs/GpuSuggestionGpu.md)
- [ImagesGenerationsRequest](docs/ImagesGenerationsRequest.md)
- [ImagesResponse](docs/ImagesResponse.md)
- [ImagesResponseDataInner](docs/ImagesResponseDataInner.md)
- [ImagesResponseUsage](docs/ImagesResponseUsage.md)
- [IncludeItem](docs/IncludeItem.md)
- [Instance](docs/Instance.md)
- [InstanceConnection](docs/InstanceConnection.md)
- [InstanceDedicatedIP](docs/InstanceDedicatedIP.md)
- [InstanceGpuMemory](docs/InstanceGpuMemory.md)
- [InstancePage](docs/InstancePage.md)
- [Invoice](docs/Invoice.md)
- [InvoiceList](docs/InvoiceList.md)
- [Job](docs/Job.md)
- [JobAttempt](docs/JobAttempt.md)
- [JobCreate](docs/JobCreate.md)
- [JobCreateRepo](docs/JobCreateRepo.md)
- [JobGpuTypes](docs/JobGpuTypes.md)
- [JobGpuTypesDataInner](docs/JobGpuTypesDataInner.md)
- [JobInput](docs/JobInput.md)
- [JobInputCreate](docs/JobInputCreate.md)
- [JobLogChunk](docs/JobLogChunk.md)
- [JobLogs](docs/JobLogs.md)
- [JobOutputFile](docs/JobOutputFile.md)
- [JobOutputs](docs/JobOutputs.md)
- [JobPage](docs/JobPage.md)
- [JobSharingHint](docs/JobSharingHint.md)
- [JobTelemetry](docs/JobTelemetry.md)
- [JobTelemetryPoint](docs/JobTelemetryPoint.md)
- [JobTrial](docs/JobTrial.md)
- [ListCommunityMachines200Response](docs/ListCommunityMachines200Response.md)
- [ListDeposits200Response](docs/ListDeposits200Response.md)
- [ListPaymentMethods200Response](docs/ListPaymentMethods200Response.md)
- [ListRegistryCredentials200Response](docs/ListRegistryCredentials200Response.md)
- [MarketHistoryPoint](docs/MarketHistoryPoint.md)
- [MarketHistoryResponse](docs/MarketHistoryResponse.md)
- [Model](docs/Model.md)
- [ModelList](docs/ModelList.md)
- [ModelParametersInner](docs/ModelParametersInner.md)
- [ModelPricing](docs/ModelPricing.md)
- [ModelRate](docs/ModelRate.md)
- [OfferingAlternative](docs/OfferingAlternative.md)
- [OpenAIErrorEnvelope](docs/OpenAIErrorEnvelope.md)
- [OpenAIErrorEnvelopeError](docs/OpenAIErrorEnvelopeError.md)
- [Operation](docs/Operation.md)
- [OperationError](docs/OperationError.md)
- [OperationResult](docs/OperationResult.md)
- [PeakWindow](docs/PeakWindow.md)
- [Pricing](docs/Pricing.md)
- [PricingPage](docs/PricingPage.md)
- [Problem](docs/Problem.md)
- [RegisterCommunityMachineRequest](docs/RegisterCommunityMachineRequest.md)
- [RegistryCredential](docs/RegistryCredential.md)
- [SSHKey](docs/SSHKey.md)
- [SSHKeyPage](docs/SSHKeyPage.md)
- [Sandbox](docs/Sandbox.md)
- [SandboxCreate](docs/SandboxCreate.md)
- [SandboxExec](docs/SandboxExec.md)
- [SandboxExecList](docs/SandboxExecList.md)
- [SandboxExecOutput](docs/SandboxExecOutput.md)
- [SandboxExecRequest](docs/SandboxExecRequest.md)
- [SandboxFileEntry](docs/SandboxFileEntry.md)
- [SandboxFileList](docs/SandboxFileList.md)
- [SandboxFileWritten](docs/SandboxFileWritten.md)
- [SandboxLimits](docs/SandboxLimits.md)
- [SandboxList](docs/SandboxList.md)
- [SandboxMount](docs/SandboxMount.md)
- [SandboxOutputChunk](docs/SandboxOutputChunk.md)
- [SandboxPort](docs/SandboxPort.md)
- [SandboxPortList](docs/SandboxPortList.md)
- [SandboxPortOpen](docs/SandboxPortOpen.md)
- [SavedCard](docs/SavedCard.md)
- [Secret](docs/Secret.md)
- [SecretCreate](docs/SecretCreate.md)
- [SecretImportItem](docs/SecretImportItem.md)
- [SecretImportRequest](docs/SecretImportRequest.md)
- [SecretImportResult](docs/SecretImportResult.md)
- [SecretList](docs/SecretList.md)
- [SecretPut](docs/SecretPut.md)
- [SoftwareTrial](docs/SoftwareTrial.md)
- [SpendingLimit](docs/SpendingLimit.md)
- [StorageAccessKey](docs/StorageAccessKey.md)
- [StorageAccessKeyList](docs/StorageAccessKeyList.md)
- [StorageBucket](docs/StorageBucket.md)
- [StorageBucketList](docs/StorageBucketList.md)
- [StorageInfo](docs/StorageInfo.md)
- [StorageMount](docs/StorageMount.md)
- [StorageMountList](docs/StorageMountList.md)
- [StorageMountSpec](docs/StorageMountSpec.md)
- [StorageShareLink](docs/StorageShareLink.md)
- [StorageShareRequest](docs/StorageShareRequest.md)
- [StorageUsage](docs/StorageUsage.md)
- [StorageUsageBucket](docs/StorageUsageBucket.md)
- [StreamOptions](docs/StreamOptions.md)
- [SupplierMachineView](docs/SupplierMachineView.md)
- [Template](docs/Template.md)
- [TemplateEnvInner](docs/TemplateEnvInner.md)
- [TemplateList](docs/TemplateList.md)
- [TemplatePortsInner](docs/TemplatePortsInner.md)
- [UpdateBillingDetailsRequest](docs/UpdateBillingDetailsRequest.md)
- [UpdateDataRetentionRequest](docs/UpdateDataRetentionRequest.md)
- [UpdateInstanceRequest](docs/UpdateInstanceRequest.md)
- [UpdateSpendingLimitRequest](docs/UpdateSpendingLimitRequest.md)
- [Usage](docs/Usage.md)
- [UsageBucket](docs/UsageBucket.md)
- [UsagePage](docs/UsagePage.md)
- [VMImage](docs/VMImage.md)
- [VideoCreateRequest](docs/VideoCreateRequest.md)
- [VideoJob](docs/VideoJob.md)
- [VideoList](docs/VideoList.md)
- [WatchRule](docs/WatchRule.md)
- [WatchRuleCreate](docs/WatchRuleCreate.md)
- [WatchRulePage](docs/WatchRulePage.md)
- [WatchRuleUpdate](docs/WatchRuleUpdate.md)
- [WebhookEndpoint](docs/WebhookEndpoint.md)
- [WebhookEndpointPage](docs/WebhookEndpointPage.md)
- [Workspace](docs/Workspace.md)
- [WorkspaceCreate](docs/WorkspaceCreate.md)
- [WorkspaceList](docs/WorkspaceList.md)
- [WorkspaceMachine](docs/WorkspaceMachine.md)
- [WorkspaceOpen](docs/WorkspaceOpen.md)
- [WorkspaceOpenLink](docs/WorkspaceOpenLink.md)
- [WorkspaceStart](docs/WorkspaceStart.md)
- [WorkspaceTemplate](docs/WorkspaceTemplate.md)
- [WorkspaceTemplateApp](docs/WorkspaceTemplateApp.md)
- [WorkspaceTemplateList](docs/WorkspaceTemplateList.md)
- [WorkspaceUpdate](docs/WorkspaceUpdate.md)

### Authorization


Authentication schemes defined for the API:
<a id="bearerAuth"></a>
#### bearerAuth


- **Type**: HTTP Bearer Token authentication (gpuai_live_<24-base62>)

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/)
and is automatically generated by the
[OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
- Package version: `0.5.12`
- Generator version: `7.24.0`
- Build package: `org.openapitools.codegen.languages.TypeScriptFetchClientCodegen`

The generated npm module supports the following:

- Environments
  * Node.js
  * Webpack
  * Browserify
- Language levels
  * ES5 - you must have a Promises/A+ library installed
  * ES6
- Module systems
  * CommonJS
  * ES6 module system


## Development

### Building

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

### Publishing

Once you've built the package, you can publish it to npm:

```bash
npm publish
```

## License

[Apache-2.0]()
