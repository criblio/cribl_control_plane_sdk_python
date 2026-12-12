# Destinations

## Overview

Actions related to Destinations

### Available Operations

* [list](#list) - List all Destinations
* [create](#create) - Create a Destination
* [get](#get) - Get a Destination
* [update](#update) - Update a Destination
* [delete](#delete) - Delete a Destination

## list

Get a list of all Destinations.

### Example Usage: OutputResponseExamplesS3Destination

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesS3Destination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesS3Destination2

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesS3Destination2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesSnowflakeStreamingDestination

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesSnowflakeStreamingDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesSnowflakeStreamingDestination2

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesSnowflakeStreamingDestination2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesSplunkHecDestination

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesSplunkHecDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesSplunkHecDestination2

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesSplunkHecDestination2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesSyslogDestination

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesSyslogDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```
### Example Usage: OutputResponseExamplesSyslogDestination2

<!-- UsageSnippet language="python" operationID="getOutput" method="get" path="/system/outputs" example="OutputResponseExamplesSyslogDestination2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.list()

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                                                                        | Type                                                                                                                                                             | Required                                                                                                                                                         | Description                                                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`                                                                                                                                                           | [Optional[models.DestinationType]](../../models/destinationtype.md)                                                                                              | :heavy_minus_sign:                                                                                                                                               | Type of Destination to include in the results. Each request can include only one <code>type</code> parameter; multiple parameters per request are not supported. |
| `offset`                                                                                                                                                         | *Optional[int]*                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                               | Pagination offset                                                                                                                                                |
| `limit`                                                                                                                                                          | *Optional[int]*                                                                                                                                                  | :heavy_minus_sign:                                                                                                                                               | Maximum number of items to return                                                                                                                                |
| `retries`                                                                                                                                                        | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                                                 | :heavy_minus_sign:                                                                                                                                               | Configuration to override the default retry behavior of the client.                                                                                              |

### Response

**[models.GetOutputResponse](../../models/getoutputresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| errors.Error     | 401              | application/json |
| errors.Error     | 500              | application/json |
| errors.APIError  | 4XX, 5XX         | \*/\*            |

## create

Create a new Destination.

### Example Usage: OutputCreateExamplesAlphasocS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesAlphasocS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "alphasoc-s3-output",
        "type": models.CreateOutputOutputAlphasocS3Type.ALPHASOC_S3,
        "bucket": "events",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.alphasoc.net",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAmazonManagedPrometheus

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesAmazonManagedPrometheus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "amazon-managed-prometheus-output",
        "type": models.CreateOutputOutputAmazonManagedPrometheusType.AMAZON_MANAGED_PROMETHEUS,
        "url": "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-example/api/v1/remote_write",
        "aws_authentication_method": models.AuthenticationMethodOptionsAutoSecret.AUTO,
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureBlob

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesAzureBlob" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "azure-blob-output",
        "type": models.TypeOptionsAzureblob.AZURE_BLOB,
        "container_name": "my-container",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureDataExplorer

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesAzureDataExplorer" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "azure-data-explorer-output",
        "type": models.CreateOutputOutputAzureDataExplorerType.AZURE_DATA_EXPLORER,
        "cluster_url": "https://mycluster.kusto.windows.net",
        "database": "mydatabase",
        "table": "mytable",
        "ingest_mode": models.CreateOutputIngestionMode.STREAMING,
        "oauth_endpoint": models.MicrosoftEntraIDAuthenticationEndpointOptionsSasl.HTTPS_LOGIN_MICROSOFTONLINE_COM,
        "tenant_id": "tenant-id",
        "client_id": "client-id",
        "scope": "https://mycluster.kusto.windows.net/.default",
        "oauth_type": models.CreateOutputOutputAzureDataExplorerAuthenticationMethod.CLIENT_SECRET,
        "client_secret": "client-secret",
        "format_": models.DataFormatOptions.JSON,
        "compress": models.CompressionOptionsHTTP.GZIP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureEventhub

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesAzureEventhub" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "azure-eventhub-output",
        "type": models.CreateOutputOutputAzureEventhubType.AZURE_EVENTHUB,
        "brokers": [
            "myeventhub.servicebus.windows.net:9093",
        ],
        "topic": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureLogs

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesAzureLogs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "azure-logs-output",
        "type": models.CreateOutputOutputAzureLogsType.AZURE_LOGS,
        "log_type": "Cribl",
        "auth_type": models.CreateOutputOutputAzureLogsAuthenticationMethod.MANUAL,
        "workspace_id": "workspace-id",
        "workspace_key": "workspace-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesBackblazeB2

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesBackblazeB2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "backblaze-b2-output",
        "type": models.CreateOutputOutputBackblazeB2Type.BACKBLAZE_B2,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-west-004.backblazeb2.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesChronicle

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesChronicle" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "chronicle-output",
        "type": models.CreateOutputOutputChronicleType.CHRONICLE,
        "region": "us",
        "log_type": "UNKNOWN",
        "gcp_project_id": "my-project",
        "gcp_instance": "customer-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesClickHouse

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesClickHouse" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "clickhouse-output",
        "type": models.CreateOutputOutputClickHouseType.CLICK_HOUSE,
        "url": "http://localhost:8123/",
        "database": "mydb",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCloudChangeEnrichment

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCloudChangeEnrichment" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cloud-change-events",
        "type": models.CreateOutputOutputCloudChangeEnrichmentType.CLOUD_CHANGE_ENRICHMENT,
        "dataset": "cloud_changes",
        "inventory": {
            "enabled": True,
        },
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCloudflareR2

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCloudflareR2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cloudflare-r2-output",
        "type": models.CreateOutputOutputCloudflareR2Type.CLOUDFLARE_R2,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://account-id.r2.cloudflarestorage.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCloudwatch

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCloudwatch" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cloudwatch-output",
        "type": models.CreateOutputOutputCloudwatchType.CLOUDWATCH,
        "log_group_name": "my-log-group",
        "log_stream_name": "my-log-stream",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesConfluentCloud

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesConfluentCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request=models.CreateOutputOutputConfluentCloud(
        id="confluent-cloud-output",
        type=models.TypeOptionsConfluentcloud.CONFLUENT_CLOUD,
        brokers=[
            "pkc-xxxxx.us-east-1.aws.confluent.cloud:9092",
        ],
        topic="logs",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblHttp

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCriblHttp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cribl-http-output",
        "type": models.CreateOutputOutputCriblHTTPType.CRIBL_HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblLake

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCriblLake" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cribl-lake-output",
        "type": models.CreateOutputOutputCriblLakeType.CRIBL_LAKE,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblSearchEngine

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCriblSearchEngine" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cribl-search-engine-output",
        "type": models.CreateOutputOutputCriblSearchEngineType.CRIBL_SEARCH_ENGINE,
        "system_fields": [
            "cribl_pipe",
        ],
        "streamtags": [],
        "load_balanced": False,
        "tls": {
            "disabled": True,
        },
        "token_ttl_minutes": 60.0,
        "exclude_fields": [
            "__kube_*",
            "__metadata",
            "__winEvent",
        ],
        "compression": models.CompressionOptionsGzipNone.GZIP,
        "concurrency": 5.0,
        "max_payload_size_kb": 4096.0,
        "max_payload_events": 0.0,
        "reject_unauthorized": True,
        "timeout_sec": 30.0,
        "flush_period_sec": 1.0,
        "failed_request_logging_mode": models.FailedRequestLoggingModeOptions.NONE,
        "safe_headers": [],
        "throttle_rate_per_sec": "0",
        "response_retry_settings": [
            {
                "http_status": 401.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 20000.0,
            },
            {
                "http_status": 403.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 20000.0,
            },
            {
                "http_status": 408.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 429.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 500.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 502.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 503.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 504.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 509.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
        ],
        "timeout_retry_settings": {
            "timeout_retry": False,
        },
        "response_honor_retry_after_header": True,
        "on_backpressure": models.BackpressureBehaviorOptions.BLOCK,
        "use_round_robin_dns": True,
        "url": "https://0.0.0.0:10200",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblTcp

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCriblTcp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cribl-tcp-output",
        "type": models.TypeOptionsCribltcp.CRIBL_TCP,
        "host": "localhost",
        "port": 10090.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCrowdstrikeNextGenSiem

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCrowdstrikeNextGenSiem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "crowdstrike-next-gen-siem-output",
        "type": models.CreateOutputOutputCrowdstrikeNextGenSiemType.CROWDSTRIKE_NEXT_GEN_SIEM,
        "url": "https://ingest.us.crowdstrike.com/api/ingest/hec/connection-id/v1/services/collector",
        "format_": models.RequestFormatOptions.JSON,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCubbitS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCubbitS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cubbit-s3-output",
        "type": models.CreateOutputOutputCubbitS3Type.CUBBIT_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.cubbit.eu",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCustomerMetricsStorage

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesCustomerMetricsStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "customer-metrics-storage-output",
        "type": models.CreateOutputOutputCustomerMetricsStorageType.CUSTOMER_METRICS_STORAGE,
        "url": "http://localhost:8123/",
        "database": "default",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDatabricks

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDatabricks" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "databricks-output",
        "type": models.CreateOutputOutputDatabricksType.DATABRICKS,
        "workspace_id": "your-workspace-id",
        "scope": "all-apis",
        "client_id": "your-client-id",
        "catalog": "main",
        "schema_": "external",
        "events_volume_name": "events",
        "client_text_secret": "your-client-secret",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDatabricksZerobus

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDatabricksZerobus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "databricks-zerobus-output",
        "type": models.CreateOutputOutputDatabricksZerobusType.DATABRICKS_ZEROBUS,
        "workspace_url": "https://dbc-1234abcd-5e6f.cloud.databricks.com",
        "workspace_id": "your-workspace-id",
        "zerobus_endpoint": "1234567890.zerobus.us-west-2.cloud.databricks.com",
        "client_id": "your-client-id",
        "client_text_secret": "your-client-secret",
        "table_name": "main.external.events",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDatadog

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDatadog" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "datadog-output",
        "type": models.CreateOutputOutputDatadogType.DATADOG,
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDataset

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDataset" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "dataset-output",
        "type": models.CreateOutputOutputDatasetType.DATASET,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDiskSpool

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDiskSpool" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "disk-spool-output",
        "type": models.CreateOutputOutputDiskSpoolType.DISK_SPOOL,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDlS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDlS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "dl-s3-output",
        "type": models.CreateOutputOutputDlS3Type.DL_S3,
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDynatraceHttp

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDynatraceHttp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "dynatrace-http-output",
        "type": models.CreateOutputOutputDynatraceHTTPType.DYNATRACE_HTTP,
        "auth_type": models.CreateOutputOutputDynatraceHTTPAuthenticationType.TOKEN,
        "format_": models.CreateOutputOutputDynatraceHTTPFormat.JSON_ARRAY,
        "endpoint": models.CreateOutputOutputDynatraceHTTPEndpoint.CLOUD,
        "telemetry_type": models.CreateOutputTelemetryType.LOGS,
        "token": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDynatraceOtlp

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesDynatraceOtlp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "dynatrace-otlp-output",
        "type": models.CreateOutputOutputDynatraceOtlpType.DYNATRACE_OTLP,
        "protocol": models.CreateOutputOutputDynatraceOtlpProtocol.HTTP,
        "endpoint": "https://your-environment.live.dynatrace.com/api/v2/otlp",
        "otlp_version": models.OtlpVersionOptions.ONE_DOT_3_DOT_1,
        "endpoint_type": models.CreateOutputEndpointType.SAAS,
        "token_secret": "your-token-secret",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesElastic

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesElastic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "elastic-output",
        "type": models.CreateOutputOutputElasticType.ELASTIC,
        "index": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesElasticCloud

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesElasticCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "elastic-cloud-output",
        "type": models.CreateOutputOutputElasticCloudType.ELASTIC_CLOUD,
        "url": "my-cloud-id",
        "index": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesElasticServerless

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesElasticServerless" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "elastic-serverless-output",
        "type": models.CreateOutputOutputElasticServerlessType.ELASTIC_SERVERLESS,
        "connection_mode": models.CreateOutputConnectionMode.MANUAL,
        "index": "logs",
        "text_secret": "elastic-api-key-secret",
        "project_name": "my-project",
        "project_id": "c3bc65a1b2c3d4e5",
        "cloud_provider": "gcp",
        "region": "us-central1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesEverpureFlashbladeS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesEverpureFlashbladeS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "everpure-flashblade-s3-output",
        "type": models.CreateOutputOutputEverpureFlashbladeS3Type.EVERPURE_FLASHBLADE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://flashblade-vip.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesExabeam

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesExabeam" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "exabeam-output",
        "type": models.CreateOutputOutputExabeamType.EXABEAM,
        "bucket": "my-bucket",
        "region": "us-east1",
        "stage_path": "/tmp/staging",
        "endpoint": "https://storage.googleapis.com",
        "collector_instance_id": "11112222-3333-4444-5555-666677778888",
        "aws_authentication_method": models.CreateOutputOutputExabeamAuthenticationMethod.SECRET,
        "aws_secret": "my-secret-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesFileOutDev

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesFileOutDev" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "file-out-dev-output",
        "type": models.CreateOutputOutputFileOutDevType.FILE_OUT_DEV,
        "dest_path": "/data/output",
        "compress": "gzip",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesFilesystem

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesFilesystem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "filesystem-output",
        "type": models.CreateOutputOutputFilesystemType.FILESYSTEM,
        "dest_path": "/var/log/output",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesFortiSIEM

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesFortiSIEM" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "fortisiem-output",
        "type": models.CreateOutputOutputFortisiemType.FORTISIEM,
        "auth_type": models.CreateOutputOutputFortisiemAuthenticationType.CREDENTIALS_SECRET,
        "tls": {
            "disabled": False,
        },
        "fortisiem_url": "https://fortisiem.example",
        "vendor": "Fortinet",
        "model": "FortiGate",
        "rept_ip": "192.0.2.10",
        "rept_name": "cribl-stream",
        "credentials_secret": "fortisiem-basic-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleBigQuery

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGoogleBigQuery" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "google-bigquery-output",
        "type": models.CreateOutputOutputGoogleBigqueryType.GOOGLE_BIGQUERY,
        "project_id": "my-project",
        "dataset_id": "my-dataset",
        "table_id": "my-table",
        "google_auth_method": models.CreateOutputOutputGoogleBigqueryGoogleAuthenticationMethod.AUTO,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleChronicle

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGoogleChronicle" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "google-chronicle-output",
        "type": models.CreateOutputOutputGoogleChronicleType.GOOGLE_CHRONICLE,
        "log_format_type": models.CreateOutputSendEventsAs.UNSTRUCTURED,
        "region": "us",
        "customer_id": "customer-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleCloudLogging

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGoogleCloudLogging" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "google-cloud-logging-output",
        "type": models.CreateOutputOutputGoogleCloudLoggingType.GOOGLE_CLOUD_LOGGING,
        "log_location_type": models.CreateOutputLogLocationType.PROJECT,
        "log_name_expression": "my-log",
        "log_location_expression": "my-project",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleCloudObservability

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGoogleCloudObservability" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "google-cloud-observability-output",
        "type": models.CreateOutputOutputGoogleCloudObservabilityType.GOOGLE_CLOUD_OBSERVABILITY,
        "google_auth_method": models.CreateOutputOutputGoogleCloudObservabilityGoogleAuthenticationMethod.AUTO,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleCloudStorage

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGoogleCloudStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "google-cloud-storage-output",
        "type": models.CreateOutputOutputGoogleCloudStorageType.GOOGLE_CLOUD_STORAGE,
        "bucket": "my-bucket",
        "region": "us-east1",
        "endpoint": "https://storage.googleapis.com",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGooglePubsub

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGooglePubsub" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "google-pubsub-output",
        "type": models.TypeOptionsGooglepubsub.GOOGLE_PUBSUB,
        "topic_name": "my-topic",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGrafanaCloud

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGrafanaCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request=models.CreateOutputOutputGrafanaCloudGrafanaCloud1(
        id="grafana-cloud-output",
        type=models.CreateOutputOutputGrafanaCloudType1.GRAFANA_CLOUD,
        loki_url="https://logs-prod-us-central1.grafana.net",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGraphite

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesGraphite" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "graphite-output",
        "type": models.CreateOutputOutputGraphiteType.GRAPHITE,
        "protocol": models.DestinationProtocolOptions.TCP,
        "host": "localhost",
        "port": 2003.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesHoneycomb

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesHoneycomb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "honeycomb-output",
        "type": models.CreateOutputOutputHoneycombType.HONEYCOMB,
        "dataset": "my-dataset",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesHpeAlletraStorageMpX10000S3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesHpeAlletraStorageMpX10000S3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "hpe-alletra-storage-mp-x10000-s3-output",
        "type": models.CreateOutputOutputHpeAlletraStorageMpX10000S3Type.HPE_ALLETRA_STORAGE_MP_X10000_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.cluster-1.example.com",
        "aws_secret": "my-secret-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesHumioHec

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesHumioHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "humio-hec-output",
        "type": models.CreateOutputOutputHumioHecType.HUMIO_HEC,
        "url": "https://cloud.us.humio.com/api/v1/ingest/hec",
        "format_": models.RequestFormatOptions.JSON,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesIdriveE2S3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesIdriveE2S3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "idrive-e2-s3-output",
        "type": models.CreateOutputOutputIdriveE2S3Type.IDRIVE_E2_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-1.idrivee2.com",
        "aws_secret": "my-idrive-e2-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesInfinidatS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesInfinidatS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "infinidat-s3-output",
        "type": models.CreateOutputOutputInfinidatS3Type.INFINIDAT_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://infinibox-s3.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesInfluxdb

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesInfluxdb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "influxdb-output",
        "type": models.CreateOutputOutputInfluxdbType.INFLUXDB,
        "url": "http://localhost:8086",
        "database": "mydb",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesKafka

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesKafka" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request=models.CreateOutputOutputKafka(
        id="kafka-output",
        type=models.TypeOptions.KAFKA,
        brokers=[
            "localhost:9092",
        ],
        topic="logs",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesKinesis

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesKinesis" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "kinesis-output",
        "type": models.TypeOptionsKinesis.KINESIS,
        "stream_name": "my-stream",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesLocalSearchStorage

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesLocalSearchStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "local-search-storage-output",
        "type": models.CreateOutputOutputLocalSearchStorageType.LOCAL_SEARCH_STORAGE,
        "url": "http://localhost:8123/",
        "database": "default",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesLoki

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesLoki" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "loki-output",
        "type": models.CreateOutputOutputLokiType.LOKI,
        "url": "http://localhost:3100/loki/api/v1/push",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesMicrosoftFabric

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesMicrosoftFabric" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "microsoft-fabric-output",
        "type": models.CreateOutputOutputMicrosoftFabricType.MICROSOFT_FABRIC,
        "topic": "logs",
        "bootstrap_server": "myeventstream.servicebus.windows.net:9093",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesMinio

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesMinio" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "minio-output",
        "type": models.CreateOutputOutputMinioType.MINIO,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "http://localhost:9000",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesMsk

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesMsk" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request=models.CreateOutputOutputMsk(
        id="msk-output",
        type=models.TypeOptionsMsk.MSK,
        brokers=[
            "b-1.example.xxxxx.c2.kafka.us-east-1.amazonaws.com:9092",
        ],
        topic="logs",
        aws_authentication_method=models.AuthenticationMethodOptionsS3CollectorConf.AUTO,
        region="us-east-1",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNetappOntapS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesNetappOntapS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "netapp-ontap-s3-output",
        "type": models.CreateOutputOutputNetappOntapS3Type.NETAPP_ONTAP_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://ontap-s3.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNetflow

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesNetflow" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "netflow-output",
        "type": models.TypeOptionsNetflow.NETFLOW,
        "hosts": [
            {
                "host": "localhost",
                "port": 2055.0,
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNewrelic

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesNewrelic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "newrelic-output",
        "type": models.CreateOutputOutputNewrelicType.NEWRELIC,
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNewrelicEvents

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesNewrelicEvents" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "newrelic-events-output",
        "type": models.CreateOutputOutputNewrelicEventsType.NEWRELIC_EVENTS,
        "account_id": "123456",
        "event_type": "CriblEvent",
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNutanixObjects

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesNutanixObjects" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "nutanix-objects-output",
        "type": models.CreateOutputOutputNutanixObjectsType.NUTANIX_OBJECTS,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://nutanix-objects.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesOpenTelemetry

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesOpenTelemetry" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "opentelemetry-output",
        "type": models.CreateOutputOutputOpenTelemetryType.OPEN_TELEMETRY,
        "endpoint": "http://localhost:4317",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesPrometheus

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesPrometheus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "prometheus-output",
        "type": models.TypeOptionsPrometheus.PROMETHEUS,
        "url": "http://localhost:9091/api/v1/write",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesQuantumActivescaleS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesQuantumActivescaleS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "quantum-activescale-s3-output",
        "type": models.CreateOutputOutputQuantumActivescaleS3Type.QUANTUM_ACTIVESCALE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://activescale.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesRing

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesRing" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "ring-output",
        "type": models.CreateOutputOutputRingType.RING,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesRouter

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesRouter" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "router-output",
        "type": models.CreateOutputOutputRouterType.ROUTER,
        "rules": [
            {
                "filter_": "true",
                "output": "my-output",
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "s3-output",
        "type": models.TypeOptionsS3.S3,
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSeagateLyveCloudS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSeagateLyveCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "seagate-lyve-cloud-s3-output",
        "type": models.CreateOutputOutputSeagateLyveCloudS3Type.SEAGATE_LYVE_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-1.lyvecloud.seagate.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSecurityLake

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSecurityLake" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "security-lake-output",
        "type": models.TypeOptionsSecuritylake.SECURITY_LAKE,
        "assume_role_arn": "arn:aws:iam::123456789012:role/my-role",
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
        "account_id": "123456789012",
        "custom_source": "my-custom-source",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSecuronix

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSecuronix" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "securonix-output",
        "type": models.CreateOutputOutputSecuronixType.SECURONIX,
        "auth_type": models.CreateOutputOutputSecuronixAuthenticationType.TEXT_SECRET,
        "tls": {
            "disabled": False,
        },
        "http_receiver_endpoint": "https://acme.securonix.net/http-event-receiver/cribl-stream",
        "text_secret": "securonix-api-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSentinel

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSentinel" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "sentinel-output",
        "type": models.CreateOutputOutputSentinelType.SENTINEL,
        "login_url": "https://login.microsoftonline.com",
        "secret": "client-secret",
        "client_id": "client-id",
        "endpoint_url_configuration": models.CreateOutputEndpointConfiguration.URL,
        "url": "https://your-workspace.ingest.monitor.azure.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSentinelOneAiSiem

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSentinelOneAiSiem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "sentinel-one-ai-siem-output",
        "type": models.CreateOutputOutputSentinelOneAiSiemType.SENTINEL_ONE_AI_SIEM,
        "region": models.CreateOutputRegion.US,
        "endpoint": models.CreateOutputAISIEMEndpointPath.ROOT_SERVICES_COLLECTOR_EVENT,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesServiceNow

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesServiceNow" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "servicenow-output",
        "type": models.CreateOutputOutputServiceNowType.SERVICE_NOW,
        "endpoint": "ingest.lightstep.com:443",
        "token_secret": "your-token-secret",
        "otlp_version": models.OtlpVersionOptions.ONE_DOT_3_DOT_1,
        "protocol": models.ProtocolOptions.HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSignalfx

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSignalfx" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "signalfx-output",
        "type": models.CreateOutputOutputSignalfxType.SIGNALFX,
        "realm": "us0",
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSnmp

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSnmp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "snmp-output",
        "type": models.TypeOptionsSnmp.SNMP,
        "hosts": [
            {
                "host": "192.168.1.1",
                "port": 161.0,
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSnowflakeStreaming

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSnowflakeStreaming" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "snowflake-streaming-output",
        "type": models.CreateOutputOutputSnowflakeStreamingType.SNOWFLAKE_STREAMING,
        "account_identifier": "MYORG-MYACCOUNT",
        "user": "STREAMING_USER",
        "pem": {
            "key_name": "my-snowflake-private-key",
        },
        "database": "EVENTS_DB",
        "schema_": "PUBLIC",
        "table": "RAW_EVENTS",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSns

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSns" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "sns-output",
        "type": models.CreateOutputOutputSnsType.SNS,
        "topic_arn": "arn:aws:sns:us-east-1:123456789012:my-topic",
        "message_group_id": "my-message-group",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSplunk

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSplunk" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "splunk-output",
        "type": models.TypeOptionsSplunk.SPLUNK,
        "host": "localhost",
        "port": 9997.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSplunkHec

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSplunkHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "splunk-hec-output",
        "type": models.CreateOutputOutputSplunkHecType.SPLUNK_HEC,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSplunkLb

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSplunkLb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request=models.CreateOutputOutputSplunkLb(
        id="splunk-lb-output",
        type=models.CreateOutputOutputSplunkLbType.SPLUNK_LB,
        hosts=[
            models.HostConfOutputSyslog(
                host="localhost",
                port=9997.0,
            ),
        ],
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSqs

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSqs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "sqs-output",
        "type": models.TypeOptionsSqs.SQS,
        "queue_name": "my-queue",
        "queue_type": models.CreateOutputQueueType.STANDARD,
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesStatsd

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesStatsd" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "statsd-output",
        "type": models.CreateOutputOutputStatsdType.STATSD,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "localhost",
        "port": 8125.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesStatsdExt

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesStatsdExt" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "statsd-ext-output",
        "type": models.CreateOutputOutputStatsdExtType.STATSD_EXT,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "localhost",
        "port": 8125.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesStorjS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesStorjS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "storj-s3-output",
        "type": models.CreateOutputOutputStorjS3Type.STORJ_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://gateway.storjshare.io",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSumoLogic

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSumoLogic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "sumo-logic-output",
        "type": models.CreateOutputOutputSumoLogicType.SUMO_LOGIC,
        "url": "https://endpoint1.collection.us2.sumologic.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSyslog

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesSyslog" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "syslog-output",
        "type": models.TypeOptionsSyslog.SYSLOG,
        "host": "localhost",
        "port": 514.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesTcpjson

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesTcpjson" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "tcpjson-output",
        "type": models.TypeOptionsTcpjson.TCPJSON,
        "host": "localhost",
        "port": 10090.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesTraversalOtlp

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesTraversalOtlp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "traversal-output",
        "type": models.CreateOutputOutputTraversalOtlpType.TRAVERSAL_OTLP,
        "endpoint": "http://traversal-processor:3000",
        "protocol": models.ProtocolOptions.HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesVastS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesVastS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "vast-s3-output",
        "type": models.CreateOutputOutputVastS3Type.VAST_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://vast-cluster.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWavefront

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesWavefront" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "wavefront-output",
        "type": models.CreateOutputOutputWavefrontType.WAVEFRONT,
        "domain": "longboard",
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWebhook

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesWebhook" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "webhook-output",
        "type": models.CreateOutputOutputWebhookType1.WEBHOOK,
        "url": "https://example.com/webhook",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWizHec

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesWizHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "wiz-hec-output",
        "type": models.CreateOutputOutputWizHecType.WIZ_HEC,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "wiz_connector_id": "00000000-0000-0000-0000-000000000000",
        "wiz_environment": "test",
        "data_center": "us1",
        "wiz_sourcetype": models.CreateOutputWizDefendSourceType.AWS_CLOUDTRAIL,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWizHecVpcFlowLogs

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesWizHecVpcFlowLogs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "wiz-hec-vpc-flow-logs-output",
        "type": models.CreateOutputOutputWizHecType.WIZ_HEC,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "wiz_connector_id": "00000000-0000-0000-0000-000000000000",
        "wiz_environment": "test",
        "data_center": "us1",
        "wiz_sourcetype": models.CreateOutputWizDefendSourceType.AWS_VPC_FLOW_LOGS,
        "wiz_vpc_event_format": models.CreateOutputEventFormat.CSV_ROW,
        "wiz_vpc_flow_log_format": "${version} ${account-id} ${interface-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${protocol} ${packets} ${bytes} ${start} ${end} ${action} ${log-status}",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesXsiam

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesXsiam" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "xsiam-output",
        "type": models.CreateOutputOutputXsiamType.XSIAM,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesXskyXeosS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesXskyXeosS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "xsky-xeos-s3-output",
        "type": models.CreateOutputOutputXskyXeosS3Type.XSKY_XEOS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://xeos.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesZadaraS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesZadaraS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "zadara-s3-output",
        "type": models.CreateOutputOutputZadaraS3Type.ZADARA_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://vsa-00000001-cloud-01.zadara.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesakamaiObjectStorageS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesakamaiObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "akamai-object-storage-output",
        "type": models.CreateOutputOutputAkamaiObjectStorageS3Type.AKAMAI_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://us-east-1.linodeobjects.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesalibabaCloudS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesalibabaCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "alibaba-oss-output",
        "type": models.CreateOutputOutputAlibabaCloudS3Type.ALIBABA_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.oss-cn-hangzhou.aliyuncs.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplescephS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplescephS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "ceph-s3-output",
        "type": models.CreateOutputOutputCephS3Type.CEPH_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://rgw.example.com",
        "aws_secret": "my-ceph-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplescloudianS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplescloudianS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "cloudian-s3-output",
        "type": models.CreateOutputOutputCloudianS3Type.CLOUDIAN_S3,
        "endpoint": "https://s3.hyperstore.example.com",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesdatacoreSwarmS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesdatacoreSwarmS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "datacore-swarm-output",
        "type": models.CreateOutputOutputDatacoreSwarmS3Type.DATACORE_SWARM_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://swarm.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesdellS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesdellS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "dell-s3-output",
        "type": models.CreateOutputOutputDellS3Type.DELL_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://powerscale.example.com:9021",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesdigitaloceanSpacesS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesdigitaloceanSpacesS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "digitalocean-spaces-output",
        "type": models.CreateOutputOutputDigitaloceanSpacesS3Type.DIGITALOCEAN_SPACES_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://nyc3.digitaloceanspaces.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesdreamobjectsS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesdreamobjectsS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "dreamobjects-output",
        "type": models.CreateOutputOutputDreamobjectsS3Type.DREAMOBJECTS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-005.dream.io",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesexoscaleSosS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesexoscaleSosS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "exoscale-sos-output",
        "type": models.CreateOutputOutputExoscaleSosS3Type.EXOSCALE_SOS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://sos-ch-gva-2.exo.io",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesfastlyObjectStorageS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesfastlyObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "fastly-object-storage-output",
        "type": models.CreateOutputOutputFastlyObjectStorageS3Type.FASTLY_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://us-east-1.object.fastlystorage.app",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesfilebaseS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesfilebaseS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "filebase-output",
        "type": models.CreateOutputOutputFilebaseS3Type.FILEBASE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.filebase.io",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesfujitsuEternusS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesfujitsuEternusS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "fujitsu-eternus-s3-output",
        "type": models.CreateOutputOutputFujitsuEternusS3Type.FUJITSU_ETERNUS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://eternus-coss.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExampleshetznerObjectStorageS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExampleshetznerObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "hetzner-object-storage-s3-output",
        "type": models.CreateOutputOutputHetznerObjectStorageS3Type.HETZNER_OBJECT_STORAGE_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://fsn1.your-objectstorage.com",
        "aws_secret": "my-hetzner-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExampleshitachiContentPlatformS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExampleshitachiContentPlatformS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "hitachi-content-platform-s3-output",
        "type": models.CreateOutputOutputHitachiContentPlatformS3Type.HITACHI_CONTENT_PLATFORM_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://hcp.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExampleshitachiVspOneObjectS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExampleshitachiVspOneObjectS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "hitachi-vsp-one-object-s3-output",
        "type": models.CreateOutputOutputHitachiVspOneObjectS3Type.HITACHI_VSP_ONE_OBJECT_S3,
        "endpoint": "https://vsp-one-object.example.com",
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExampleshuaweiCloudObsS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExampleshuaweiCloudObsS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "huawei-cloud-obs-output",
        "type": models.CreateOutputOutputHuaweiCloudObsS3Type.HUAWEI_CLOUD_OBS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://obs.ap-southeast-1.myhuaweicloud.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesibmCloudS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesibmCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "ibm-cloud-s3-output",
        "type": models.CreateOutputOutputIbmCloudS3Type.IBM_CLOUD_S3,
        "endpoint": "https://s3.us-south.cloud-object-storage.appdomain.cloud",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesimpossibleCloudS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesimpossibleCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "impossible-cloud-output",
        "type": models.CreateOutputOutputImpossibleCloudS3Type.IMPOSSIBLE_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://eu-central-2.storage.impossibleapi.net",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesionosS3ObjectStorage

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesionosS3ObjectStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "ionos-s3-object-storage-output",
        "type": models.CreateOutputOutputIonosS3ObjectStorageType.IONOS_S3_OBJECT_STORAGE,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.eu-central-2.ionoscloud.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesnetappStoragegridS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesnetappStoragegridS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "netapp-storagegrid-output",
        "type": models.CreateOutputOutputNetappStoragegridS3Type.NETAPP_STORAGEGRID_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.storagegrid.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesopenTelekomCloudObsS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesopenTelekomCloudObsS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "open-telekom-cloud-obs-output",
        "type": models.CreateOutputOutputOpenTelekomCloudObsS3Type.OPEN_TELEKOM_CLOUD_OBS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://obs.eu-de.otc.t-systems.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesoracleCloudS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesoracleCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "oracle-cloud-s3-output",
        "type": models.CreateOutputOutputOracleCloudS3Type.ORACLE_CLOUD_S3,
        "endpoint": "https://mynamespace.compat.objectstorage.us-ashburn-1.oraclecloud.com",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesovhcloudObjectStorageS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesovhcloudObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "ovhcloud-object-storage-output",
        "type": models.CreateOutputOutputOvhcloudObjectStorageS3Type.OVHCLOUD_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.gra.io.cloud.ovh.net",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesqumuloS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesqumuloS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "qumulo-output",
        "type": models.CreateOutputOutputQumuloS3Type.QUMULO_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://qumulo.example.com:9000",
        "aws_secret": "my-secret-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesscalewayObjectStorageS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesscalewayObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "scaleway-object-storage-output",
        "type": models.CreateOutputOutputScalewayObjectStorageS3Type.SCALEWAY_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.fr-par.scw.cloud",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesscalityS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesscalityS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "scality-s3-output",
        "type": models.CreateOutputOutputScalityS3Type.SCALITY_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.scality.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesspectraBlackpearlS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesspectraBlackpearlS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "spectra-blackpearl-s3-output",
        "type": models.CreateOutputOutputSpectraBlackpearlS3Type.SPECTRA_BLACKPEARL_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://blackpearl.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplestencentCloudCosS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplestencentCloudCosS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "tencent-cloud-cos-output",
        "type": models.CreateOutputOutputTencentCloudCosS3Type.TENCENT_CLOUD_COS_S3,
        "bucket": "my-bucket-1250000000",
        "stage_path": "/tmp/staging",
        "endpoint": "https://cos.ap-guangzhou.myqcloud.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesvultrObjectStorageS3

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExamplesvultrObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "vultr-object-storage-output",
        "type": models.CreateOutputOutputVultrObjectStorageS3Type.VULTR_OBJECT_STORAGE_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://ewr1.vultrobjects.com",
        "aws_secret": "my-vultr-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExampleswasabi

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputCreateExampleswasabi" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "wasabi-output",
        "type": models.CreateOutputOutputWasabiType.WASABI,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-1.wasabisys.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesS3Destination

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputResponseExamplesS3Destination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "<id>",
        "type": models.CreateOutputOutputGoogleChronicleType.GOOGLE_CHRONICLE,
        "log_format_type": models.CreateOutputSendEventsAs.UDM,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSnowflakeStreamingDestination

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputResponseExamplesSnowflakeStreamingDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "<id>",
        "type": models.CreateOutputOutputStatsdType.STATSD,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "probable-rationale.com",
        "port": 7475.71,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSplunkHecDestination

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputResponseExamplesSplunkHecDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "<id>",
        "type": models.CreateOutputOutputMinioType.MINIO,
        "bucket": "<value>",
        "stage_path": "<value>",
        "endpoint": "<value>",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSyslogDestination

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="OutputResponseExamplesSyslogDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "<id>",
        "type": models.TypeOptionsSecuritylake.SECURITY_LAKE,
        "assume_role_arn": "<value>",
        "bucket": "<value>",
        "region": "<value>",
        "stage_path": "<value>",
        "account_id": "<id>",
        "custom_source": "<value>",
    })

    # Handle response
    print(res)

```
### Example Usage: authenticationFailed

<!-- UsageSnippet language="python" operationID="createOutput" method="post" path="/system/outputs" example="authenticationFailed" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.create(request={
        "id": "<id>",
        "type": models.CreateOutputOutputStatsdType.STATSD,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "probable-rationale.com",
        "port": 7475.71,
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `request`                                                           | [models.CreateOutputOutput](../../models/createoutputoutput.md)     | :heavy_check_mark:                                                  | The request object to use for the request.                          |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CountedOutputResponse](../../models/countedoutputresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| errors.Error     | 401              | application/json |
| errors.Error     | 500              | application/json |
| errors.APIError  | 4XX, 5XX         | \*/\*            |

## get

Get the specified Destination.

### Example Usage: OutputResponseExamplesS3Destination

<!-- UsageSnippet language="python" operationID="getOutputById" method="get" path="/system/outputs/{id}" example="OutputResponseExamplesS3Destination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.get(id="<id>")

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSnowflakeStreamingDestination

<!-- UsageSnippet language="python" operationID="getOutputById" method="get" path="/system/outputs/{id}" example="OutputResponseExamplesSnowflakeStreamingDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.get(id="<id>")

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSplunkHecDestination

<!-- UsageSnippet language="python" operationID="getOutputById" method="get" path="/system/outputs/{id}" example="OutputResponseExamplesSplunkHecDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.get(id="<id>")

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSyslogDestination

<!-- UsageSnippet language="python" operationID="getOutputById" method="get" path="/system/outputs/{id}" example="OutputResponseExamplesSyslogDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.get(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The <code>id</code> of the Destination to get.                      |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CountedOutputResponse](../../models/countedoutputresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| errors.Error     | 401              | application/json |
| errors.Error     | 500              | application/json |
| errors.APIError  | 4XX, 5XX         | \*/\*            |

## update

Update the specified Destination.<br/><br/>Provide a complete representation of the Destination that you want to update in the request body. This endpoint does not support partial updates. Cribl removes any omitted fields when updating the Destination.<br/><br/>Confirm that the configuration in your request body is correct before sending the request. If the configuration is incorrect, the updated Destination might not function as expected.

### Example Usage: OutputCreateExamplesAlphasocS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesAlphasocS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "alphasoc-s3-output",
        "type": models.OutputAlphasocS3Type.ALPHASOC_S3,
        "bucket": "events",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.alphasoc.net",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureBlob

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesAzureBlob" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-blob-output",
        "type": models.TypeOptionsAzureblob.AZURE_BLOB,
        "container_name": "my-container",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureDataExplorer

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesAzureDataExplorer" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-data-explorer-output",
        "type": models.OutputAzureDataExplorerType.AZURE_DATA_EXPLORER,
        "cluster_url": "https://mycluster.kusto.windows.net",
        "database": "mydatabase",
        "table": "mytable",
        "ingest_mode": models.IngestionMode.STREAMING,
        "oauth_endpoint": models.MicrosoftEntraIDAuthenticationEndpointOptionsSasl.HTTPS_LOGIN_MICROSOFTONLINE_COM,
        "tenant_id": "tenant-id",
        "client_id": "client-id",
        "scope": "https://mycluster.kusto.windows.net/.default",
        "oauth_type": models.OutputAzureDataExplorerAuthenticationMethod.CLIENT_SECRET,
        "client_secret": "client-secret",
        "format_": models.DataFormatOptions.JSON,
        "compress": models.CompressionOptionsHTTP.GZIP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureEventhub

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesAzureEventhub" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-eventhub-output",
        "type": models.OutputAzureEventhubType.AZURE_EVENTHUB,
        "brokers": [
            "myeventhub.servicebus.windows.net:9093",
        ],
        "topic": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesAzureLogs

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesAzureLogs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-logs-output",
        "type": models.OutputAzureLogsType.AZURE_LOGS,
        "log_type": "Cribl",
        "auth_type": models.OutputAzureLogsAuthenticationMethod.MANUAL,
        "workspace_id": "workspace-id",
        "workspace_key": "workspace-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesChronicle

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesChronicle" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "chronicle-output",
        "type": models.OutputChronicleType.CHRONICLE,
        "region": "us",
        "log_type": "UNKNOWN",
        "gcp_project_id": "my-project",
        "gcp_instance": "customer-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesClickHouse

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesClickHouse" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "clickhouse-output",
        "type": models.OutputClickHouseType.CLICK_HOUSE,
        "url": "http://localhost:8123/",
        "database": "mydb",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCloudflareR2

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCloudflareR2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloudflare-r2-output",
        "type": models.OutputCloudflareR2Type.CLOUDFLARE_R2,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://account-id.r2.cloudflarestorage.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCloudwatch

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCloudwatch" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloudwatch-output",
        "type": models.OutputCloudwatchType.CLOUDWATCH,
        "log_group_name": "my-log-group",
        "log_stream_name": "my-log-stream",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesConfluentCloud

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesConfluentCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputConfluentCloud(
        id="confluent-cloud-output",
        type=models.TypeOptionsConfluentcloud.CONFLUENT_CLOUD,
        brokers=[
            "pkc-xxxxx.us-east-1.aws.confluent.cloud:9092",
        ],
        topic="logs",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblHttp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCriblHttp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-http-output",
        "type": models.OutputCriblHTTPType.CRIBL_HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblLake

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCriblLake" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-lake-output",
        "type": models.OutputCriblLakeType.CRIBL_LAKE,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblSearchEngine

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCriblSearchEngine" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-search-engine-output",
        "type": models.OutputCriblSearchEngineType.CRIBL_SEARCH_ENGINE,
        "system_fields": [
            "cribl_pipe",
        ],
        "streamtags": [],
        "load_balanced": False,
        "tls": {
            "disabled": True,
        },
        "token_ttl_minutes": 60.0,
        "exclude_fields": [
            "__kube_*",
            "__metadata",
            "__winEvent",
        ],
        "compression": models.CompressionOptionsGzipNone.GZIP,
        "concurrency": 5.0,
        "max_payload_size_kb": 4096.0,
        "max_payload_events": 0.0,
        "reject_unauthorized": True,
        "timeout_sec": 30.0,
        "flush_period_sec": 1.0,
        "failed_request_logging_mode": models.FailedRequestLoggingModeOptions.NONE,
        "safe_headers": [],
        "throttle_rate_per_sec": "0",
        "response_retry_settings": [
            {
                "http_status": 401.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 20000.0,
            },
            {
                "http_status": 403.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 20000.0,
            },
            {
                "http_status": 408.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 429.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 500.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 502.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 503.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 504.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 509.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
        ],
        "timeout_retry_settings": {
            "timeout_retry": False,
        },
        "response_honor_retry_after_header": True,
        "on_backpressure": models.BackpressureBehaviorOptions.BLOCK,
        "use_round_robin_dns": True,
        "url": "https://0.0.0.0:10200",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCriblTcp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCriblTcp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-tcp-output",
        "type": models.TypeOptionsCribltcp.CRIBL_TCP,
        "host": "localhost",
        "port": 10090.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCrowdstrikeNextGenSiem

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCrowdstrikeNextGenSiem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "crowdstrike-next-gen-siem-output",
        "type": models.OutputCrowdstrikeNextGenSiemType.CROWDSTRIKE_NEXT_GEN_SIEM,
        "url": "https://ingest.us.crowdstrike.com/api/ingest/hec/connection-id/v1/services/collector",
        "format_": models.RequestFormatOptions.JSON,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesCustomerMetricsStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesCustomerMetricsStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "customer-metrics-storage-output",
        "type": models.OutputCustomerMetricsStorageType.CUSTOMER_METRICS_STORAGE,
        "url": "http://localhost:8123/",
        "database": "default",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDatabricks

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDatabricks" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "databricks-output",
        "type": models.OutputDatabricksType.DATABRICKS,
        "workspace_id": "your-workspace-id",
        "scope": "all-apis",
        "client_id": "your-client-id",
        "catalog": "main",
        "schema_": "external",
        "events_volume_name": "events",
        "client_text_secret": "your-client-secret",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDatadog

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDatadog" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "datadog-output",
        "type": models.OutputDatadogType.DATADOG,
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDataset

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDataset" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dataset-output",
        "type": models.OutputDatasetType.DATASET,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDiskSpool

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDiskSpool" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "disk-spool-output",
        "type": models.OutputDiskSpoolType.DISK_SPOOL,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDlS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDlS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dl-s3-output",
        "type": models.OutputDlS3Type.DL_S3,
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDynatraceHttp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDynatraceHttp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dynatrace-http-output",
        "type": models.OutputDynatraceHTTPType.DYNATRACE_HTTP,
        "auth_type": models.OutputDynatraceHTTPAuthenticationType.TOKEN,
        "format_": models.OutputDynatraceHTTPFormat.JSON_ARRAY,
        "endpoint": models.OutputDynatraceHTTPEndpoint.CLOUD,
        "telemetry_type": models.TelemetryType.LOGS,
        "token": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesDynatraceOtlp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesDynatraceOtlp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dynatrace-otlp-output",
        "type": models.OutputDynatraceOtlpType.DYNATRACE_OTLP,
        "protocol": models.OutputDynatraceOtlpProtocol.HTTP,
        "endpoint": "https://your-environment.live.dynatrace.com/api/v2/otlp",
        "otlp_version": models.OtlpVersionOptions.ONE_DOT_3_DOT_1,
        "endpoint_type": models.EndpointType.SAAS,
        "token_secret": "your-token-secret",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesElastic

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesElastic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "elastic-output",
        "type": models.OutputElasticType.ELASTIC,
        "index": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesElasticCloud

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesElasticCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "elastic-cloud-output",
        "type": models.OutputElasticCloudType.ELASTIC_CLOUD,
        "url": "my-cloud-id",
        "index": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesExabeam

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesExabeam" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "exabeam-output",
        "type": models.OutputExabeamType.EXABEAM,
        "bucket": "my-bucket",
        "region": "us-east1",
        "stage_path": "/tmp/staging",
        "endpoint": "https://storage.googleapis.com",
        "collector_instance_id": "11112222-3333-4444-5555-666677778888",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesFilesystem

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesFilesystem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "filesystem-output",
        "type": models.OutputFilesystemType.FILESYSTEM,
        "dest_path": "/var/log/output",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleChronicle

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesGoogleChronicle" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-chronicle-output",
        "type": models.OutputGoogleChronicleType.GOOGLE_CHRONICLE,
        "log_format_type": models.SendEventsAs.UNSTRUCTURED,
        "region": "us",
        "customer_id": "customer-id",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleCloudLogging

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesGoogleCloudLogging" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-cloud-logging-output",
        "type": models.OutputGoogleCloudLoggingType.GOOGLE_CLOUD_LOGGING,
        "log_location_type": models.LogLocationType.PROJECT,
        "log_name_expression": "my-log",
        "log_location_expression": "my-project",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGoogleCloudStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesGoogleCloudStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-cloud-storage-output",
        "type": models.OutputGoogleCloudStorageType.GOOGLE_CLOUD_STORAGE,
        "bucket": "my-bucket",
        "region": "us-east1",
        "endpoint": "https://storage.googleapis.com",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGooglePubsub

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesGooglePubsub" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-pubsub-output",
        "type": models.TypeOptionsGooglepubsub.GOOGLE_PUBSUB,
        "topic_name": "my-topic",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGrafanaCloud

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesGrafanaCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputGrafanaCloudGrafanaCloud1(
        id="grafana-cloud-output",
        type=models.OutputGrafanaCloudType1.GRAFANA_CLOUD,
        loki_url="https://logs-prod-us-central1.grafana.net",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesGraphite

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesGraphite" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "graphite-output",
        "type": models.OutputGraphiteType.GRAPHITE,
        "protocol": models.DestinationProtocolOptions.TCP,
        "host": "localhost",
        "port": 2003.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesHoneycomb

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesHoneycomb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "honeycomb-output",
        "type": models.OutputHoneycombType.HONEYCOMB,
        "dataset": "my-dataset",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesHumioHec

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesHumioHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "humio-hec-output",
        "type": models.OutputHumioHecType.HUMIO_HEC,
        "url": "https://cloud.us.humio.com/api/v1/ingest/hec",
        "format_": models.RequestFormatOptions.JSON,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesInfluxdb

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesInfluxdb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "influxdb-output",
        "type": models.OutputInfluxdbType.INFLUXDB,
        "url": "http://localhost:8086",
        "database": "mydb",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesKafka

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesKafka" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputKafka(
        id="kafka-output",
        type=models.TypeOptions.KAFKA,
        brokers=[
            "localhost:9092",
        ],
        topic="logs",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesKinesis

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesKinesis" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "kinesis-output",
        "type": models.TypeOptionsKinesis.KINESIS,
        "stream_name": "my-stream",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesLocalSearchStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesLocalSearchStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "local-search-storage-output",
        "type": models.OutputLocalSearchStorageType.LOCAL_SEARCH_STORAGE,
        "url": "http://localhost:8123/",
        "database": "default",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesLoki

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesLoki" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "loki-output",
        "type": models.OutputLokiType.LOKI,
        "url": "http://localhost:3100/loki/api/v1/push",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesMicrosoftFabric

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesMicrosoftFabric" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "microsoft-fabric-output",
        "type": models.OutputMicrosoftFabricType.MICROSOFT_FABRIC,
        "topic": "logs",
        "bootstrap_server": "myeventstream.servicebus.windows.net:9093",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesMinio

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesMinio" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "minio-output",
        "type": models.OutputMinioType.MINIO,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "http://localhost:9000",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesMsk

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesMsk" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputMsk(
        id="msk-output",
        type=models.TypeOptionsMsk.MSK,
        brokers=[
            "b-1.example.xxxxx.c2.kafka.us-east-1.amazonaws.com:9092",
        ],
        topic="logs",
        aws_authentication_method=models.AuthenticationMethodOptionsS3CollectorConf.AUTO,
        region="us-east-1",
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNetflow

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesNetflow" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "netflow-output",
        "type": models.TypeOptionsNetflow.NETFLOW,
        "hosts": [
            {
                "host": "localhost",
                "port": 2055.0,
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNewrelic

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesNewrelic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "newrelic-output",
        "type": models.OutputNewrelicType.NEWRELIC,
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNewrelicEvents

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesNewrelicEvents" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "newrelic-events-output",
        "type": models.OutputNewrelicEventsType.NEWRELIC_EVENTS,
        "account_id": "123456",
        "event_type": "CriblEvent",
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesNutanixObjects

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesNutanixObjects" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "nutanix-objects-output",
        "type": models.OutputNutanixObjectsType.NUTANIX_OBJECTS,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://nutanix-objects.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesOpenTelemetry

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesOpenTelemetry" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "opentelemetry-output",
        "type": models.OutputOpenTelemetryType.OPEN_TELEMETRY,
        "endpoint": "http://localhost:4317",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesPrometheus

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesPrometheus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "prometheus-output",
        "type": models.TypeOptionsPrometheus.PROMETHEUS,
        "url": "http://localhost:9091/api/v1/write",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesRing

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesRing" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "ring-output",
        "type": models.OutputRingType.RING,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesRouter

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesRouter" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "router-output",
        "type": models.OutputRouterType.ROUTER,
        "rules": [
            {
                "filter_": "true",
                "output": "my-output",
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "s3-output",
        "type": models.TypeOptionsS3.S3,
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSecurityLake

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSecurityLake" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "security-lake-output",
        "type": models.TypeOptionsSecuritylake.SECURITY_LAKE,
        "assume_role_arn": "arn:aws:iam::123456789012:role/my-role",
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
        "account_id": "123456789012",
        "custom_source": "my-custom-source",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSentinel

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSentinel" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sentinel-output",
        "type": models.OutputSentinelType.SENTINEL,
        "login_url": "https://login.microsoftonline.com",
        "secret": "client-secret",
        "client_id": "client-id",
        "endpoint_url_configuration": models.EndpointConfiguration.URL,
        "url": "https://your-workspace.ingest.monitor.azure.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSentinelOneAiSiem

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSentinelOneAiSiem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sentinel-one-ai-siem-output",
        "type": models.OutputSentinelOneAiSiemType.SENTINEL_ONE_AI_SIEM,
        "region": models.Region.US,
        "endpoint": models.AISIEMEndpointPath.ROOT_SERVICES_COLLECTOR_EVENT,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesServiceNow

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesServiceNow" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "servicenow-output",
        "type": models.OutputServiceNowType.SERVICE_NOW,
        "endpoint": "ingest.lightstep.com:443",
        "token_secret": "your-token-secret",
        "otlp_version": models.OtlpVersionOptions.ONE_DOT_3_DOT_1,
        "protocol": models.ProtocolOptions.HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSignalfx

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSignalfx" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "signalfx-output",
        "type": models.OutputSignalfxType.SIGNALFX,
        "realm": "us0",
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSnmp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSnmp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "snmp-output",
        "type": models.TypeOptionsSnmp.SNMP,
        "hosts": [
            {
                "host": "192.168.1.1",
                "port": 161.0,
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSns

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSns" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sns-output",
        "type": models.OutputSnsType.SNS,
        "topic_arn": "arn:aws:sns:us-east-1:123456789012:my-topic",
        "message_group_id": "my-message-group",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSplunk

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSplunk" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "splunk-output",
        "type": models.TypeOptionsSplunk.SPLUNK,
        "host": "localhost",
        "port": 9997.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSplunkHec

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSplunkHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "splunk-hec-output",
        "type": models.OutputSplunkHecType.SPLUNK_HEC,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSplunkLb

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSplunkLb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputSplunkLb(
        id="splunk-lb-output",
        type=models.OutputSplunkLbType.SPLUNK_LB,
        hosts=[
            models.HostConfOutputSyslog(
                host="localhost",
                port=9997.0,
            ),
        ],
    ))

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSqs

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSqs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sqs-output",
        "type": models.TypeOptionsSqs.SQS,
        "queue_name": "my-queue",
        "queue_type": models.OutputSqsQueueType.STANDARD,
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesStatsd

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesStatsd" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "statsd-output",
        "type": models.OutputStatsdType.STATSD,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "localhost",
        "port": 8125.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesStatsdExt

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesStatsdExt" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "statsd-ext-output",
        "type": models.OutputStatsdExtType.STATSD_EXT,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "localhost",
        "port": 8125.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesStorjS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesStorjS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "storj-s3-output",
        "type": models.OutputStorjS3Type.STORJ_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://gateway.storjshare.io",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSumoLogic

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSumoLogic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sumo-logic-output",
        "type": models.OutputSumoLogicType.SUMO_LOGIC,
        "url": "https://endpoint1.collection.us2.sumologic.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesSyslog

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesSyslog" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "syslog-output",
        "type": models.TypeOptionsSyslog.SYSLOG,
        "host": "localhost",
        "port": 514.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesTcpjson

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesTcpjson" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "tcpjson-output",
        "type": models.TypeOptionsTcpjson.TCPJSON,
        "host": "localhost",
        "port": 10090.0,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWavefront

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesWavefront" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "wavefront-output",
        "type": models.OutputWavefrontType.WAVEFRONT,
        "domain": "longboard",
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWebhook

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesWebhook" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "webhook-output",
        "type": models.OutputWebhookType1.WEBHOOK,
        "url": "https://example.com/webhook",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesWizHec

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesWizHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "wiz-hec-output",
        "type": models.OutputWizHecType.WIZ_HEC,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "wiz_connector_id": "00000000-0000-0000-0000-000000000000",
        "wiz_environment": "test",
        "data_center": "us1",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesXsiam

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesXsiam" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "xsiam-output",
        "type": models.OutputXsiamType.XSIAM,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesalibabaCloudS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesalibabaCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "alibaba-oss-output",
        "type": models.OutputAlibabaCloudS3Type.ALIBABA_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.oss-cn-hangzhou.aliyuncs.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplescloudianS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplescloudianS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloudian-s3-output",
        "type": models.OutputCloudianS3Type.CLOUDIAN_S3,
        "endpoint": "https://s3.hyperstore.example.com",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesdellS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesdellS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dell-s3-output",
        "type": models.OutputDellS3Type.DELL_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://powerscale.example.com:9021",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputCreateExamplesscalityS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputCreateExamplesscalityS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "scality-s3-output",
        "type": models.OutputScalityS3Type.SCALITY_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.scality.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputExamplesDefault

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputExamplesDefault" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "default-output",
        "type": models.OutputDefaultType.DEFAULT,
        "default_id": "my-default-output",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesS3Destination

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputResponseExamplesS3Destination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "type": models.OutputDatasetType.DATASET,
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSnowflakeStreamingDestination

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputResponseExamplesSnowflakeStreamingDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "type": models.TypeOptionsAzureblob.AZURE_BLOB,
        "container_name": "<value>",
        "stage_path": "<value>",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSplunkHecDestination

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputResponseExamplesSplunkHecDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "type": models.TypeOptionsS3.S3,
        "bucket": "<value>",
        "stage_path": "<value>",
    })

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSyslogDestination

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="OutputResponseExamplesSyslogDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputSplunkLb(
        type=models.OutputSplunkLbType.SPLUNK_LB,
        hosts=[],
    ))

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesAlphasocS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesAlphasocS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "alphasoc-s3-output",
        "type": models.OutputAlphasocS3Type.ALPHASOC_S3,
        "bucket": "events",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.alphasoc.net",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesAmazonManagedPrometheus

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesAmazonManagedPrometheus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "amazon-managed-prometheus-output",
        "type": models.OutputAmazonManagedPrometheusType.AMAZON_MANAGED_PROMETHEUS,
        "url": "https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-example/api/v1/remote_write",
        "aws_authentication_method": models.AuthenticationMethodOptionsAutoSecret.AUTO,
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesAzureBlob

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesAzureBlob" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-blob-output",
        "type": models.TypeOptionsAzureblob.AZURE_BLOB,
        "container_name": "my-container",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesAzureDataExplorer

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesAzureDataExplorer" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-data-explorer-output",
        "type": models.OutputAzureDataExplorerType.AZURE_DATA_EXPLORER,
        "cluster_url": "https://mycluster.kusto.windows.net",
        "database": "mydatabase",
        "table": "mytable",
        "ingest_mode": models.IngestionMode.STREAMING,
        "oauth_endpoint": models.MicrosoftEntraIDAuthenticationEndpointOptionsSasl.HTTPS_LOGIN_MICROSOFTONLINE_COM,
        "tenant_id": "tenant-id",
        "client_id": "client-id",
        "scope": "https://mycluster.kusto.windows.net/.default",
        "oauth_type": models.OutputAzureDataExplorerAuthenticationMethod.CLIENT_SECRET,
        "client_secret": "client-secret",
        "format_": models.DataFormatOptions.JSON,
        "compress": models.CompressionOptionsHTTP.GZIP,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesAzureEventhub

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesAzureEventhub" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-eventhub-output",
        "type": models.OutputAzureEventhubType.AZURE_EVENTHUB,
        "brokers": [
            "myeventhub.servicebus.windows.net:9093",
        ],
        "topic": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesAzureLogs

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesAzureLogs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "azure-logs-output",
        "type": models.OutputAzureLogsType.AZURE_LOGS,
        "log_type": "Cribl",
        "auth_type": models.OutputAzureLogsAuthenticationMethod.MANUAL,
        "workspace_id": "workspace-id",
        "workspace_key": "workspace-key",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesBackblazeB2

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesBackblazeB2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "backblaze-b2-output",
        "type": models.OutputBackblazeB2Type.BACKBLAZE_B2,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-west-004.backblazeb2.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesChronicle

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesChronicle" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "chronicle-output",
        "type": models.OutputChronicleType.CHRONICLE,
        "region": "us",
        "log_type": "UNKNOWN",
        "gcp_project_id": "my-project",
        "gcp_instance": "customer-id",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesClickHouse

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesClickHouse" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "clickhouse-output",
        "type": models.OutputClickHouseType.CLICK_HOUSE,
        "url": "http://localhost:8123/",
        "database": "mydb",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCloudChangeEnrichment

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCloudChangeEnrichment" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloud-change-events",
        "type": models.OutputCloudChangeEnrichmentType.CLOUD_CHANGE_ENRICHMENT,
        "dataset": "cloud_changes",
        "inventory": {
            "enabled": True,
        },
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCloudflareR2

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCloudflareR2" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloudflare-r2-output",
        "type": models.OutputCloudflareR2Type.CLOUDFLARE_R2,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://account-id.r2.cloudflarestorage.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCloudwatch

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCloudwatch" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloudwatch-output",
        "type": models.OutputCloudwatchType.CLOUDWATCH,
        "log_group_name": "my-log-group",
        "log_stream_name": "my-log-stream",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesConfluentCloud

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesConfluentCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputConfluentCloud(
        id="confluent-cloud-output",
        type=models.TypeOptionsConfluentcloud.CONFLUENT_CLOUD,
        brokers=[
            "pkc-xxxxx.us-east-1.aws.confluent.cloud:9092",
        ],
        topic="logs",
    ))

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCriblHttp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCriblHttp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-http-output",
        "type": models.OutputCriblHTTPType.CRIBL_HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCriblLake

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCriblLake" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-lake-output",
        "type": models.OutputCriblLakeType.CRIBL_LAKE,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCriblSearchEngine

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCriblSearchEngine" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-search-engine-output",
        "type": models.OutputCriblSearchEngineType.CRIBL_SEARCH_ENGINE,
        "system_fields": [
            "cribl_pipe",
        ],
        "streamtags": [],
        "load_balanced": False,
        "tls": {
            "disabled": True,
        },
        "token_ttl_minutes": 60.0,
        "exclude_fields": [
            "__kube_*",
            "__metadata",
            "__winEvent",
        ],
        "compression": models.CompressionOptionsGzipNone.GZIP,
        "concurrency": 5.0,
        "max_payload_size_kb": 4096.0,
        "max_payload_events": 0.0,
        "reject_unauthorized": True,
        "timeout_sec": 30.0,
        "flush_period_sec": 1.0,
        "failed_request_logging_mode": models.FailedRequestLoggingModeOptions.NONE,
        "safe_headers": [],
        "throttle_rate_per_sec": "0",
        "response_retry_settings": [
            {
                "http_status": 401.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 20000.0,
            },
            {
                "http_status": 403.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 20000.0,
            },
            {
                "http_status": 408.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 429.0,
                "initial_backoff": 1000.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 500.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 502.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 503.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 504.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
            {
                "http_status": 509.0,
                "initial_backoff": 250.0,
                "backoff_rate": 2.0,
                "max_backoff": 10000.0,
            },
        ],
        "timeout_retry_settings": {
            "timeout_retry": False,
        },
        "response_honor_retry_after_header": True,
        "on_backpressure": models.BackpressureBehaviorOptions.BLOCK,
        "use_round_robin_dns": True,
        "url": "https://0.0.0.0:10200",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCriblTcp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCriblTcp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cribl-tcp-output",
        "type": models.TypeOptionsCribltcp.CRIBL_TCP,
        "host": "localhost",
        "port": 10090.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCrowdstrikeNextGenSiem

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCrowdstrikeNextGenSiem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "crowdstrike-next-gen-siem-output",
        "type": models.OutputCrowdstrikeNextGenSiemType.CROWDSTRIKE_NEXT_GEN_SIEM,
        "url": "https://ingest.us.crowdstrike.com/api/ingest/hec/connection-id/v1/services/collector",
        "format_": models.RequestFormatOptions.JSON,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCubbitS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCubbitS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cubbit-s3-output",
        "type": models.OutputCubbitS3Type.CUBBIT_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.cubbit.eu",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesCustomerMetricsStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesCustomerMetricsStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "customer-metrics-storage-output",
        "type": models.OutputCustomerMetricsStorageType.CUSTOMER_METRICS_STORAGE,
        "url": "http://localhost:8123/",
        "database": "default",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDatabricks

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDatabricks" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "databricks-output",
        "type": models.OutputDatabricksType.DATABRICKS,
        "workspace_id": "your-workspace-id",
        "scope": "all-apis",
        "client_id": "your-client-id",
        "catalog": "main",
        "schema_": "external",
        "events_volume_name": "events",
        "client_text_secret": "your-client-secret",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDatabricksZerobus

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDatabricksZerobus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "databricks-zerobus-output",
        "type": models.OutputDatabricksZerobusType.DATABRICKS_ZEROBUS,
        "workspace_url": "https://dbc-1234abcd-5e6f.cloud.databricks.com",
        "workspace_id": "your-workspace-id",
        "zerobus_endpoint": "1234567890.zerobus.us-west-2.cloud.databricks.com",
        "client_id": "your-client-id",
        "client_text_secret": "your-client-secret",
        "table_name": "main.external.events",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDatadog

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDatadog" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "datadog-output",
        "type": models.OutputDatadogType.DATADOG,
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDataset

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDataset" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dataset-output",
        "type": models.OutputDatasetType.DATASET,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDefault

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDefault" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "default-output",
        "type": models.OutputDefaultType.DEFAULT,
        "default_id": "my-default-output",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDiskSpool

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDiskSpool" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "disk-spool-output",
        "type": models.OutputDiskSpoolType.DISK_SPOOL,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDlS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDlS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dl-s3-output",
        "type": models.OutputDlS3Type.DL_S3,
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDynatraceHttp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDynatraceHttp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dynatrace-http-output",
        "type": models.OutputDynatraceHTTPType.DYNATRACE_HTTP,
        "auth_type": models.OutputDynatraceHTTPAuthenticationType.TOKEN,
        "format_": models.OutputDynatraceHTTPFormat.JSON_ARRAY,
        "endpoint": models.OutputDynatraceHTTPEndpoint.CLOUD,
        "telemetry_type": models.TelemetryType.LOGS,
        "token": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesDynatraceOtlp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesDynatraceOtlp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dynatrace-otlp-output",
        "type": models.OutputDynatraceOtlpType.DYNATRACE_OTLP,
        "protocol": models.OutputDynatraceOtlpProtocol.HTTP,
        "endpoint": "https://your-environment.live.dynatrace.com/api/v2/otlp",
        "otlp_version": models.OtlpVersionOptions.ONE_DOT_3_DOT_1,
        "endpoint_type": models.EndpointType.SAAS,
        "token_secret": "your-token-secret",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesElastic

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesElastic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "elastic-output",
        "type": models.OutputElasticType.ELASTIC,
        "index": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesElasticCloud

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesElasticCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "elastic-cloud-output",
        "type": models.OutputElasticCloudType.ELASTIC_CLOUD,
        "url": "my-cloud-id",
        "index": "logs",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesElasticServerless

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesElasticServerless" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "elastic-serverless-output",
        "type": models.OutputElasticServerlessType.ELASTIC_SERVERLESS,
        "connection_mode": models.ConnectionMode.MANUAL,
        "index": "logs",
        "text_secret": "elastic-api-key-secret",
        "project_name": "my-project",
        "project_id": "c3bc65a1b2c3d4e5",
        "cloud_provider": "gcp",
        "region": "us-central1",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesEverpureFlashbladeS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesEverpureFlashbladeS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "everpure-flashblade-s3-output",
        "type": models.OutputEverpureFlashbladeS3Type.EVERPURE_FLASHBLADE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://flashblade-vip.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesExabeam

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesExabeam" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "exabeam-output",
        "type": models.OutputExabeamType.EXABEAM,
        "bucket": "my-bucket",
        "region": "us-east1",
        "stage_path": "/tmp/staging",
        "endpoint": "https://storage.googleapis.com",
        "collector_instance_id": "11112222-3333-4444-5555-666677778888",
        "aws_authentication_method": models.OutputExabeamAuthenticationMethod.SECRET,
        "aws_secret": "my-secret-id",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesFileOutDev

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesFileOutDev" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "file-out-dev-output",
        "type": models.OutputFileOutDevType.FILE_OUT_DEV,
        "dest_path": "/data/output",
        "compress": "gzip",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesFilesystem

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesFilesystem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "filesystem-output",
        "type": models.OutputFilesystemType.FILESYSTEM,
        "dest_path": "/var/log/output",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesFortiSIEM

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesFortiSIEM" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "fortisiem-output",
        "type": models.OutputFortisiemType.FORTISIEM,
        "auth_type": models.OutputFortisiemAuthenticationType.CREDENTIALS_SECRET,
        "tls": {
            "disabled": False,
        },
        "fortisiem_url": "https://fortisiem.example",
        "vendor": "Fortinet",
        "model": "FortiGate",
        "rept_ip": "192.0.2.10",
        "rept_name": "cribl-stream",
        "credentials_secret": "fortisiem-basic-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGoogleBigQuery

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGoogleBigQuery" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-bigquery-output",
        "type": models.OutputGoogleBigqueryType.GOOGLE_BIGQUERY,
        "project_id": "my-project",
        "dataset_id": "my-dataset",
        "table_id": "my-table",
        "google_auth_method": models.OutputGoogleBigqueryGoogleAuthenticationMethod.AUTO,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGoogleChronicle

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGoogleChronicle" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-chronicle-output",
        "type": models.OutputGoogleChronicleType.GOOGLE_CHRONICLE,
        "log_format_type": models.SendEventsAs.UNSTRUCTURED,
        "region": "us",
        "customer_id": "customer-id",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGoogleCloudLogging

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGoogleCloudLogging" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-cloud-logging-output",
        "type": models.OutputGoogleCloudLoggingType.GOOGLE_CLOUD_LOGGING,
        "log_location_type": models.LogLocationType.PROJECT,
        "log_name_expression": "my-log",
        "log_location_expression": "my-project",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGoogleCloudObservability

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGoogleCloudObservability" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-cloud-observability-output",
        "type": models.OutputGoogleCloudObservabilityType.GOOGLE_CLOUD_OBSERVABILITY,
        "google_auth_method": models.OutputGoogleCloudObservabilityGoogleAuthenticationMethod.AUTO,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGoogleCloudStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGoogleCloudStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-cloud-storage-output",
        "type": models.OutputGoogleCloudStorageType.GOOGLE_CLOUD_STORAGE,
        "bucket": "my-bucket",
        "region": "us-east1",
        "endpoint": "https://storage.googleapis.com",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGooglePubsub

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGooglePubsub" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "google-pubsub-output",
        "type": models.TypeOptionsGooglepubsub.GOOGLE_PUBSUB,
        "topic_name": "my-topic",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGrafanaCloud

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGrafanaCloud" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputGrafanaCloudGrafanaCloud1(
        id="grafana-cloud-output",
        type=models.OutputGrafanaCloudType1.GRAFANA_CLOUD,
        loki_url="https://logs-prod-us-central1.grafana.net",
    ))

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesGraphite

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesGraphite" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "graphite-output",
        "type": models.OutputGraphiteType.GRAPHITE,
        "protocol": models.DestinationProtocolOptions.TCP,
        "host": "localhost",
        "port": 2003.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesHoneycomb

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesHoneycomb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "honeycomb-output",
        "type": models.OutputHoneycombType.HONEYCOMB,
        "dataset": "my-dataset",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesHpeAlletraStorageMpX10000S3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesHpeAlletraStorageMpX10000S3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "hpe-alletra-storage-mp-x10000-s3-output",
        "type": models.OutputHpeAlletraStorageMpX10000S3Type.HPE_ALLETRA_STORAGE_MP_X10000_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.cluster-1.example.com",
        "aws_secret": "my-secret-id",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesHumioHec

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesHumioHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "humio-hec-output",
        "type": models.OutputHumioHecType.HUMIO_HEC,
        "url": "https://cloud.us.humio.com/api/v1/ingest/hec",
        "format_": models.RequestFormatOptions.JSON,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesIdriveE2S3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesIdriveE2S3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "idrive-e2-s3-output",
        "type": models.OutputIdriveE2S3Type.IDRIVE_E2_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-1.idrivee2.com",
        "aws_secret": "my-idrive-e2-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesInfinidatS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesInfinidatS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "infinidat-s3-output",
        "type": models.OutputInfinidatS3Type.INFINIDAT_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://infinibox-s3.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesInfluxdb

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesInfluxdb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "influxdb-output",
        "type": models.OutputInfluxdbType.INFLUXDB,
        "url": "http://localhost:8086",
        "database": "mydb",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesKafka

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesKafka" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputKafka(
        id="kafka-output",
        type=models.TypeOptions.KAFKA,
        brokers=[
            "localhost:9092",
        ],
        topic="logs",
    ))

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesKinesis

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesKinesis" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "kinesis-output",
        "type": models.TypeOptionsKinesis.KINESIS,
        "stream_name": "my-stream",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesLocalSearchStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesLocalSearchStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "local-search-storage-output",
        "type": models.OutputLocalSearchStorageType.LOCAL_SEARCH_STORAGE,
        "url": "http://localhost:8123/",
        "database": "default",
        "table_name": "mytable",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesLoki

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesLoki" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "loki-output",
        "type": models.OutputLokiType.LOKI,
        "url": "http://localhost:3100/loki/api/v1/push",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesMicrosoftFabric

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesMicrosoftFabric" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "microsoft-fabric-output",
        "type": models.OutputMicrosoftFabricType.MICROSOFT_FABRIC,
        "topic": "logs",
        "bootstrap_server": "myeventstream.servicebus.windows.net:9093",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesMinio

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesMinio" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "minio-output",
        "type": models.OutputMinioType.MINIO,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "http://localhost:9000",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesMsk

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesMsk" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputMsk(
        id="msk-output",
        type=models.TypeOptionsMsk.MSK,
        brokers=[
            "b-1.example.xxxxx.c2.kafka.us-east-1.amazonaws.com:9092",
        ],
        topic="logs",
        aws_authentication_method=models.AuthenticationMethodOptionsS3CollectorConf.AUTO,
        region="us-east-1",
    ))

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesNetappOntapS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesNetappOntapS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "netapp-ontap-s3-output",
        "type": models.OutputNetappOntapS3Type.NETAPP_ONTAP_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://ontap-s3.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesNetflow

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesNetflow" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "netflow-output",
        "type": models.TypeOptionsNetflow.NETFLOW,
        "hosts": [
            {
                "host": "localhost",
                "port": 2055.0,
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesNewrelic

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesNewrelic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "newrelic-output",
        "type": models.OutputNewrelicType.NEWRELIC,
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesNewrelicEvents

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesNewrelicEvents" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "newrelic-events-output",
        "type": models.OutputNewrelicEventsType.NEWRELIC_EVENTS,
        "account_id": "123456",
        "event_type": "CriblEvent",
        "api_key": "your-api-key",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesNutanixObjects

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesNutanixObjects" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "nutanix-objects-output",
        "type": models.OutputNutanixObjectsType.NUTANIX_OBJECTS,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://nutanix-objects.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesOpenTelemetry

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesOpenTelemetry" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "opentelemetry-output",
        "type": models.OutputOpenTelemetryType.OPEN_TELEMETRY,
        "endpoint": "http://localhost:4317",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesPrometheus

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesPrometheus" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "prometheus-output",
        "type": models.TypeOptionsPrometheus.PROMETHEUS,
        "url": "http://localhost:9091/api/v1/write",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesQuantumActivescaleS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesQuantumActivescaleS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "quantum-activescale-s3-output",
        "type": models.OutputQuantumActivescaleS3Type.QUANTUM_ACTIVESCALE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://activescale.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesRing

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesRing" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "ring-output",
        "type": models.OutputRingType.RING,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesRouter

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesRouter" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "router-output",
        "type": models.OutputRouterType.ROUTER,
        "rules": [
            {
                "filter_": "true",
                "output": "my-output",
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "s3-output",
        "type": models.TypeOptionsS3.S3,
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSeagateLyveCloudS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSeagateLyveCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "seagate-lyve-cloud-s3-output",
        "type": models.OutputSeagateLyveCloudS3Type.SEAGATE_LYVE_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-1.lyvecloud.seagate.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSecurityLake

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSecurityLake" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "security-lake-output",
        "type": models.TypeOptionsSecuritylake.SECURITY_LAKE,
        "assume_role_arn": "arn:aws:iam::123456789012:role/my-role",
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
        "account_id": "123456789012",
        "custom_source": "my-custom-source",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSecuronix

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSecuronix" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "securonix-output",
        "type": models.OutputSecuronixType.SECURONIX,
        "auth_type": models.OutputSecuronixAuthenticationType.TEXT_SECRET,
        "tls": {
            "disabled": False,
        },
        "http_receiver_endpoint": "https://acme.securonix.net/http-event-receiver/cribl-stream",
        "text_secret": "securonix-api-token",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSentinel

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSentinel" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sentinel-output",
        "type": models.OutputSentinelType.SENTINEL,
        "login_url": "https://login.microsoftonline.com",
        "secret": "client-secret",
        "client_id": "client-id",
        "endpoint_url_configuration": models.EndpointConfiguration.URL,
        "url": "https://your-workspace.ingest.monitor.azure.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSentinelOneAiSiem

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSentinelOneAiSiem" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sentinel-one-ai-siem-output",
        "type": models.OutputSentinelOneAiSiemType.SENTINEL_ONE_AI_SIEM,
        "region": models.Region.US,
        "endpoint": models.AISIEMEndpointPath.ROOT_SERVICES_COLLECTOR_EVENT,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesServiceNow

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesServiceNow" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "servicenow-output",
        "type": models.OutputServiceNowType.SERVICE_NOW,
        "endpoint": "ingest.lightstep.com:443",
        "token_secret": "your-token-secret",
        "otlp_version": models.OtlpVersionOptions.ONE_DOT_3_DOT_1,
        "protocol": models.ProtocolOptions.HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSignalfx

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSignalfx" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "signalfx-output",
        "type": models.OutputSignalfxType.SIGNALFX,
        "realm": "us0",
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSnmp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSnmp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "snmp-output",
        "type": models.TypeOptionsSnmp.SNMP,
        "hosts": [
            {
                "host": "192.168.1.1",
                "port": 161.0,
            },
        ],
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSnowflakeStreaming

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSnowflakeStreaming" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "snowflake-streaming-output",
        "type": models.OutputSnowflakeStreamingType.SNOWFLAKE_STREAMING,
        "account_identifier": "MYORG-MYACCOUNT",
        "user": "STREAMING_USER",
        "pem": {
            "key_name": "my-snowflake-private-key",
        },
        "database": "EVENTS_DB",
        "schema_": "PUBLIC",
        "table": "RAW_EVENTS",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSns

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSns" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sns-output",
        "type": models.OutputSnsType.SNS,
        "topic_arn": "arn:aws:sns:us-east-1:123456789012:my-topic",
        "message_group_id": "my-message-group",
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSplunk

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSplunk" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "splunk-output",
        "type": models.TypeOptionsSplunk.SPLUNK,
        "host": "localhost",
        "port": 9997.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSplunkHec

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSplunkHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "splunk-hec-output",
        "type": models.OutputSplunkHecType.SPLUNK_HEC,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSplunkLb

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSplunkLb" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output=models.OutputSplunkLb(
        id="splunk-lb-output",
        type=models.OutputSplunkLbType.SPLUNK_LB,
        hosts=[
            models.HostConfOutputSyslog(
                host="localhost",
                port=9997.0,
            ),
        ],
    ))

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSqs

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSqs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sqs-output",
        "type": models.TypeOptionsSqs.SQS,
        "queue_name": "my-queue",
        "queue_type": models.OutputSqsQueueType.STANDARD,
        "region": "us-east-1",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesStatsd

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesStatsd" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "statsd-output",
        "type": models.OutputStatsdType.STATSD,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "localhost",
        "port": 8125.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesStatsdExt

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesStatsdExt" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "statsd-ext-output",
        "type": models.OutputStatsdExtType.STATSD_EXT,
        "protocol": models.DestinationProtocolOptions.UDP,
        "host": "localhost",
        "port": 8125.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesStorjS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesStorjS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "storj-s3-output",
        "type": models.OutputStorjS3Type.STORJ_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://gateway.storjshare.io",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSumoLogic

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSumoLogic" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "sumo-logic-output",
        "type": models.OutputSumoLogicType.SUMO_LOGIC,
        "url": "https://endpoint1.collection.us2.sumologic.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesSyslog

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesSyslog" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "syslog-output",
        "type": models.TypeOptionsSyslog.SYSLOG,
        "host": "localhost",
        "port": 514.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesTcpjson

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesTcpjson" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "tcpjson-output",
        "type": models.TypeOptionsTcpjson.TCPJSON,
        "host": "localhost",
        "port": 10090.0,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesTraversalOtlp

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesTraversalOtlp" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "traversal-output",
        "type": models.OutputTraversalOtlpType.TRAVERSAL_OTLP,
        "endpoint": "http://traversal-processor:3000",
        "protocol": models.ProtocolOptions.HTTP,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesVastS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesVastS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "vast-s3-output",
        "type": models.OutputVastS3Type.VAST_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://vast-cluster.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesWavefront

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesWavefront" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "wavefront-output",
        "type": models.OutputWavefrontType.WAVEFRONT,
        "domain": "longboard",
        "token": "your-token",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesWebhook

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesWebhook" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "webhook-output",
        "type": models.OutputWebhookType1.WEBHOOK,
        "url": "https://example.com/webhook",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesWizHec

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesWizHec" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "wiz-hec-output",
        "type": models.OutputWizHecType.WIZ_HEC,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "wiz_connector_id": "00000000-0000-0000-0000-000000000000",
        "wiz_environment": "test",
        "data_center": "us1",
        "wiz_sourcetype": models.WizDefendSourceType.AWS_CLOUDTRAIL,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesWizHecVpcFlowLogs

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesWizHecVpcFlowLogs" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "wiz-hec-vpc-flow-logs-output",
        "type": models.OutputWizHecType.WIZ_HEC,
        "auth_type": models.AuthenticationMethodOptionsAuthTokensExtItems.MANUAL,
        "wiz_connector_id": "00000000-0000-0000-0000-000000000000",
        "wiz_environment": "test",
        "data_center": "us1",
        "wiz_sourcetype": models.WizDefendSourceType.AWS_VPC_FLOW_LOGS,
        "wiz_vpc_event_format": models.OutputWizHecEventFormat.CSV_ROW,
        "wiz_vpc_flow_log_format": "${version} ${account-id} ${interface-id} ${srcaddr} ${dstaddr} ${srcport} ${dstport} ${protocol} ${packets} ${bytes} ${start} ${end} ${action} ${log-status}",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesXsiam

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesXsiam" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "xsiam-output",
        "type": models.OutputXsiamType.XSIAM,
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesXskyXeosS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesXskyXeosS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "xsky-xeos-s3-output",
        "type": models.OutputXskyXeosS3Type.XSKY_XEOS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://xeos.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesZadaraS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesZadaraS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "zadara-s3-output",
        "type": models.OutputZadaraS3Type.ZADARA_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://vsa-00000001-cloud-01.zadara.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesakamaiObjectStorageS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesakamaiObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "akamai-object-storage-output",
        "type": models.OutputAkamaiObjectStorageS3Type.AKAMAI_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://us-east-1.linodeobjects.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesalibabaCloudS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesalibabaCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "alibaba-oss-output",
        "type": models.OutputAlibabaCloudS3Type.ALIBABA_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.oss-cn-hangzhou.aliyuncs.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplescephS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplescephS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "ceph-s3-output",
        "type": models.OutputCephS3Type.CEPH_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://rgw.example.com",
        "aws_secret": "my-ceph-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplescloudianS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplescloudianS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "cloudian-s3-output",
        "type": models.OutputCloudianS3Type.CLOUDIAN_S3,
        "endpoint": "https://s3.hyperstore.example.com",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesdatacoreSwarmS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesdatacoreSwarmS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "datacore-swarm-output",
        "type": models.OutputDatacoreSwarmS3Type.DATACORE_SWARM_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://swarm.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesdellS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesdellS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dell-s3-output",
        "type": models.OutputDellS3Type.DELL_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://powerscale.example.com:9021",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesdigitaloceanSpacesS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesdigitaloceanSpacesS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "digitalocean-spaces-output",
        "type": models.OutputDigitaloceanSpacesS3Type.DIGITALOCEAN_SPACES_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://nyc3.digitaloceanspaces.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesdreamobjectsS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesdreamobjectsS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "dreamobjects-output",
        "type": models.OutputDreamobjectsS3Type.DREAMOBJECTS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-005.dream.io",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesexoscaleSosS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesexoscaleSosS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "exoscale-sos-output",
        "type": models.OutputExoscaleSosS3Type.EXOSCALE_SOS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://sos-ch-gva-2.exo.io",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesfastlyObjectStorageS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesfastlyObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "fastly-object-storage-output",
        "type": models.OutputFastlyObjectStorageS3Type.FASTLY_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://us-east-1.object.fastlystorage.app",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesfilebaseS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesfilebaseS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "filebase-output",
        "type": models.OutputFilebaseS3Type.FILEBASE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.filebase.io",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesfujitsuEternusS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesfujitsuEternusS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "fujitsu-eternus-s3-output",
        "type": models.OutputFujitsuEternusS3Type.FUJITSU_ETERNUS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://eternus-coss.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExampleshetznerObjectStorageS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExampleshetznerObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "hetzner-object-storage-s3-output",
        "type": models.OutputHetznerObjectStorageS3Type.HETZNER_OBJECT_STORAGE_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://fsn1.your-objectstorage.com",
        "aws_secret": "my-hetzner-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExampleshitachiContentPlatformS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExampleshitachiContentPlatformS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "hitachi-content-platform-s3-output",
        "type": models.OutputHitachiContentPlatformS3Type.HITACHI_CONTENT_PLATFORM_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://hcp.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExampleshitachiVspOneObjectS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExampleshitachiVspOneObjectS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "hitachi-vsp-one-object-s3-output",
        "type": models.OutputHitachiVspOneObjectS3Type.HITACHI_VSP_ONE_OBJECT_S3,
        "endpoint": "https://vsp-one-object.example.com",
        "bucket": "my-bucket",
        "region": "us-east-1",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExampleshuaweiCloudObsS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExampleshuaweiCloudObsS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "huawei-cloud-obs-output",
        "type": models.OutputHuaweiCloudObsS3Type.HUAWEI_CLOUD_OBS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://obs.ap-southeast-1.myhuaweicloud.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesibmCloudS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesibmCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "ibm-cloud-s3-output",
        "type": models.OutputIbmCloudS3Type.IBM_CLOUD_S3,
        "endpoint": "https://s3.us-south.cloud-object-storage.appdomain.cloud",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesimpossibleCloudS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesimpossibleCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "impossible-cloud-output",
        "type": models.OutputImpossibleCloudS3Type.IMPOSSIBLE_CLOUD_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://eu-central-2.storage.impossibleapi.net",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesionosS3ObjectStorage

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesionosS3ObjectStorage" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "ionos-s3-object-storage-output",
        "type": models.OutputIonosS3ObjectStorageType.IONOS_S3_OBJECT_STORAGE,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.eu-central-2.ionoscloud.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesnetappStoragegridS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesnetappStoragegridS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "netapp-storagegrid-output",
        "type": models.OutputNetappStoragegridS3Type.NETAPP_STORAGEGRID_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.storagegrid.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesopenTelekomCloudObsS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesopenTelekomCloudObsS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "open-telekom-cloud-obs-output",
        "type": models.OutputOpenTelekomCloudObsS3Type.OPEN_TELEKOM_CLOUD_OBS_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://obs.eu-de.otc.t-systems.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesoracleCloudS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesoracleCloudS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "oracle-cloud-s3-output",
        "type": models.OutputOracleCloudS3Type.ORACLE_CLOUD_S3,
        "endpoint": "https://mynamespace.compat.objectstorage.us-ashburn-1.oraclecloud.com",
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesovhcloudObjectStorageS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesovhcloudObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "ovhcloud-object-storage-output",
        "type": models.OutputOvhcloudObjectStorageS3Type.OVHCLOUD_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.gra.io.cloud.ovh.net",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesqumuloS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesqumuloS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "qumulo-output",
        "type": models.OutputQumuloS3Type.QUMULO_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://qumulo.example.com:9000",
        "aws_secret": "my-secret-id",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesscalewayObjectStorageS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesscalewayObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "scaleway-object-storage-output",
        "type": models.OutputScalewayObjectStorageS3Type.SCALEWAY_OBJECT_STORAGE_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.fr-par.scw.cloud",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesscalityS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesscalityS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "scality-s3-output",
        "type": models.OutputScalityS3Type.SCALITY_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.scality.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesspectraBlackpearlS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesspectraBlackpearlS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "spectra-blackpearl-s3-output",
        "type": models.OutputSpectraBlackpearlS3Type.SPECTRA_BLACKPEARL_S3,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://blackpearl.example.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplestencentCloudCosS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplestencentCloudCosS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "tencent-cloud-cos-output",
        "type": models.OutputTencentCloudCosS3Type.TENCENT_CLOUD_COS_S3,
        "bucket": "my-bucket-1250000000",
        "stage_path": "/tmp/staging",
        "endpoint": "https://cos.ap-guangzhou.myqcloud.com",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExamplesvultrObjectStorageS3

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExamplesvultrObjectStorageS3" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "vultr-object-storage-output",
        "type": models.OutputVultrObjectStorageS3Type.VULTR_OBJECT_STORAGE_S3,
        "aws_authentication_method": models.AuthenticationMethodOptionsSecret.SECRET,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://ewr1.vultrobjects.com",
        "aws_secret": "my-vultr-credentials",
    })

    # Handle response
    print(res)

```
### Example Usage: UpdateOutputExampleswasabi

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="UpdateOutputExampleswasabi" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "id": "wasabi-output",
        "type": models.OutputWasabiType.WASABI,
        "bucket": "my-bucket",
        "stage_path": "/tmp/staging",
        "endpoint": "https://s3.us-east-1.wasabisys.com",
    })

    # Handle response
    print(res)

```
### Example Usage: authenticationFailed

<!-- UsageSnippet language="python" operationID="updateOutputById" method="patch" path="/system/outputs/{id}" example="authenticationFailed" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.update(id="<id>", output={
        "type": models.TypeOptionsAzureblob.AZURE_BLOB,
        "container_name": "<value>",
        "stage_path": "<value>",
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The <code>id</code> of the Destination to update.                   |
| `output`                                                            | [models.Output](../../models/output.md)                             | :heavy_check_mark:                                                  | Output object.                                                      |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CountedOutputResponse](../../models/countedoutputresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| errors.Error     | 401              | application/json |
| errors.Error     | 500              | application/json |
| errors.APIError  | 4XX, 5XX         | \*/\*            |

## delete

Delete the specified Destination.

### Example Usage: OutputResponseExamplesS3Destination

<!-- UsageSnippet language="python" operationID="deleteOutputById" method="delete" path="/system/outputs/{id}" example="OutputResponseExamplesS3Destination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.delete(id="<id>")

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSnowflakeStreamingDestination

<!-- UsageSnippet language="python" operationID="deleteOutputById" method="delete" path="/system/outputs/{id}" example="OutputResponseExamplesSnowflakeStreamingDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.delete(id="<id>")

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSplunkHecDestination

<!-- UsageSnippet language="python" operationID="deleteOutputById" method="delete" path="/system/outputs/{id}" example="OutputResponseExamplesSplunkHecDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.delete(id="<id>")

    # Handle response
    print(res)

```
### Example Usage: OutputResponseExamplesSyslogDestination

<!-- UsageSnippet language="python" operationID="deleteOutputById" method="delete" path="/system/outputs/{id}" example="OutputResponseExamplesSyslogDestination" -->
```python
from cribl_control_plane import CriblControlPlane, models
import os


with CriblControlPlane(
    "https://api.example.com",
    security=models.Security(
        bearer_auth=os.getenv("CRIBLCONTROLPLANE_BEARER_AUTH", ""),
    ),
) as ccp_client:

    res = ccp_client.destinations.delete(id="<id>")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `id`                                                                | *str*                                                               | :heavy_check_mark:                                                  | The <code>id</code> of the Destination to delete.                   |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.CountedOutputResponse](../../models/countedoutputresponse.md)**

### Errors

| Error Type       | Status Code      | Content Type     |
| ---------------- | ---------------- | ---------------- |
| errors.Error     | 401              | application/json |
| errors.Error     | 500              | application/json |
| errors.APIError  | 4XX, 5XX         | \*/\*            |