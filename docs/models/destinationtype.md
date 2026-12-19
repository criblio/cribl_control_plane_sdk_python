# DestinationType

## Example Usage

```python
from cribl_control_plane.models import DestinationType

value = DestinationType.DEFAULT

# Open enum: unrecognized values are captured as UnrecognizedStr
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `DEFAULT`                          | default                            |
| `ROUTER`                           | router                             |
| `TCPJSON`                          | tcpjson                            |
| `SPLUNK`                           | splunk                             |
| `SPLUNK_LB`                        | splunk_lb                          |
| `SPLUNK_HEC`                       | splunk_hec                         |
| `SYSLOG`                           | syslog                             |
| `FILESYSTEM`                       | filesystem                         |
| `S3`                               | s3                                 |
| `AZURE_BLOB`                       | azure_blob                         |
| `AZURE_DATA_EXPLORER`              | azure_data_explorer                |
| `SENTINEL`                         | sentinel                           |
| `AZURE_LOGS`                       | azure_logs                         |
| `KAFKA`                            | kafka                              |
| `CONFLUENT_CLOUD`                  | confluent_cloud                    |
| `MSK`                              | msk                                |
| `KINESIS`                          | kinesis                            |
| `ELASTIC`                          | elastic                            |
| `ELASTIC_CLOUD`                    | elastic_cloud                      |
| `ELASTIC_SERVERLESS`               | elastic_serverless                 |
| `MICROSOFT_FABRIC`                 | microsoft_fabric                   |
| `CLOUDFLARE_R2`                    | cloudflare_r2                      |
| `HONEYCOMB`                        | honeycomb                          |
| `NEWRELIC`                         | newrelic                           |
| `NEWRELIC_EVENTS`                  | newrelic_events                    |
| `SNMP`                             | snmp                               |
| `INFLUXDB`                         | influxdb                           |
| `MINIO`                            | minio                              |
| `DEVNULL`                          | devnull                            |
| `CLOUDWATCH`                       | cloudwatch                         |
| `AZURE_EVENTHUB`                   | azure_eventhub                     |
| `STATSD`                           | statsd                             |
| `STATSD_EXT`                       | statsd_ext                         |
| `GRAPHITE`                         | graphite                           |
| `WAVEFRONT`                        | wavefront                          |
| `SIGNALFX`                         | signalfx                           |
| `SQS`                              | sqs                                |
| `GOOGLE_CLOUD_STORAGE`             | google_cloud_storage               |
| `SUMO_LOGIC`                       | sumo_logic                         |
| `DATADOG`                          | datadog                            |
| `WEBHOOK`                          | webhook                            |
| `PROMETHEUS`                       | prometheus                         |
| `AMAZON_MANAGED_PROMETHEUS`        | amazon_managed_prometheus          |
| `GOOGLE_PUBSUB`                    | google_pubsub                      |
| `GOOGLE_CHRONICLE`                 | google_chronicle                   |
| `CHRONICLE`                        | chronicle                          |
| `GOOGLE_CLOUD_OBSERVABILITY`       | google_cloud_observability         |
| `GOOGLE_BIGQUERY`                  | google_bigquery                    |
| `GRAFANA_CLOUD`                    | grafana_cloud                      |
| `LOKI`                             | loki                               |
| `OPEN_TELEMETRY`                   | open_telemetry                     |
| `SERVICE_NOW`                      | service_now                        |
| `DYNATRACE_OTLP`                   | dynatrace_otlp                     |
| `SENTINEL_ONE_AI_SIEM`             | sentinel_one_ai_siem               |
| `DATASET`                          | dataset                            |
| `RING`                             | ring                               |
| `HUMIO_HEC`                        | humio_hec                          |
| `CROWDSTRIKE_NEXT_GEN_SIEM`        | crowdstrike_next_gen_siem          |
| `CRIBL_HTTP`                       | cribl_http                         |
| `CRIBL_TCP`                        | cribl_tcp                          |
| `CRIBL_SEARCH_ENGINE`              | cribl_search_engine                |
| `GOOGLE_CLOUD_LOGGING`             | google_cloud_logging               |
| `SNS`                              | sns                                |
| `DL_S3`                            | dl_s3                              |
| `SECURITY_LAKE`                    | security_lake                      |
| `CRIBL_LAKE`                       | cribl_lake                         |
| `EXABEAM`                          | exabeam                            |
| `DISK_SPOOL`                       | disk_spool                         |
| `CLICK_HOUSE`                      | click_house                        |
| `CUSTOMER_METRICS_STORAGE`         | customer_metrics_storage           |
| `LOCAL_SEARCH_STORAGE`             | local_search_storage               |
| `XSIAM`                            | xsiam                              |
| `NETFLOW`                          | netflow                            |
| `DYNATRACE_HTTP`                   | dynatrace_http                     |
| `DATABRICKS`                       | databricks                         |
| `WIZ_HEC`                          | wiz_hec                            |
| `NUTANIX_OBJECTS`                  | nutanix_objects                    |
| `BACKBLAZE_B2`                     | backblaze_b2                       |
| `STORJ_S3`                         | storj_s3                           |
| `ALPHASOC_S3`                      | alphasoc_s3                        |
| `DELL_S3`                          | dell_s3                            |
| `HITACHI_CONTENT_PLATFORM_S3`      | hitachi_content_platform_s3        |
| `WASABI`                           | wasabi                             |
| `SEAGATE_LYVE_CLOUD_S3`            | seagate_lyve_cloud_s3              |
| `CLOUDIAN_S3`                      | cloudian_s3                        |
| `SCALITY_S3`                       | scality_s3                         |
| `SPECTRA_BLACKPEARL_S3`            | spectra_blackpearl_s3              |
| `AKAMAI_OBJECT_STORAGE_S3`         | akamai_object_storage_s3           |
| `NETAPP_STORAGEGRID_S3`            | netapp_storagegrid_s3              |
| `ALIBABA_CLOUD_S3`                 | alibaba_cloud_s3                   |
| `EXOSCALE_SOS_S3`                  | exoscale_sos_s3                    |
| `IONOS_S3_OBJECT_STORAGE`          | ionos_s3_object_storage            |
| `FASTLY_OBJECT_STORAGE_S3`         | fastly_object_storage_s3           |
| `IMPOSSIBLE_CLOUD_S3`              | impossible_cloud_s3                |
| `DREAMOBJECTS_S3`                  | dreamobjects_s3                    |
| `FILEBASE_S3`                      | filebase_s3                        |
| `TENCENT_CLOUD_COS_S3`             | tencent_cloud_cos_s3               |
| `OVHCLOUD_OBJECT_STORAGE_S3`       | ovhcloud_object_storage_s3         |
| `SCALEWAY_OBJECT_STORAGE_S3`       | scaleway_object_storage_s3         |
| `DIGITALOCEAN_SPACES_S3`           | digitalocean_spaces_s3             |
| `SNOWFLAKE_STREAMING`              | snowflake_streaming                |
| `IBM_CLOUD_S3`                     | ibm_cloud_s3                       |
| `ORACLE_CLOUD_S3`                  | oracle_cloud_s3                    |
| `HETZNER_OBJECT_STORAGE_S3`        | hetzner_object_storage_s3          |
| `HITACHI_VSP_ONE_OBJECT_S3`        | hitachi_vsp_one_object_s3          |
| `DATABRICKS_ZEROBUS`               | databricks_zerobus                 |
| `TRAVERSAL_OTLP`                   | traversal_otlp                     |
| `SECURONIX`                        | securonix                          |
| `FORTISIEM`                        | fortisiem                          |
| `FILE_OUT_DEV`                     | file_out_dev                       |
| `VAST_S3`                          | vast_s3                            |
| `QUANTUM_ACTIVESCALE_S3`           | quantum_activescale_s3             |
| `HUAWEI_CLOUD_OBS_S3`              | huawei_cloud_obs_s3                |
| `CUBBIT_S3`                        | cubbit_s3                          |
| `CLOUD_CHANGE_ENRICHMENT`          | cloud_change_enrichment            |
| `IDRIVE_E2_S3`                     | idrive_e2_s3                       |
| `HPE_ALLETRA_STORAGE_MP_X10000_S3` | hpe_alletra_storage_mp_x10000_s3   |
| `QUMULO_S3`                        | qumulo_s3                          |
| `INFINIDAT_S3`                     | infinidat_s3                       |
| `EVERPURE_FLASHBLADE_S3`           | everpure_flashblade_s3             |
| `CEPH_S3`                          | ceph_s3                            |
| `NETAPP_ONTAP_S3`                  | netapp_ontap_s3                    |
| `VULTR_OBJECT_STORAGE_S3`          | vultr_object_storage_s3            |
| `ZADARA_S3`                        | zadara_s3                          |
| `FUJITSU_ETERNUS_S3`               | fujitsu_eternus_s3                 |
| `DATACORE_SWARM_S3`                | datacore_swarm_s3                  |
| `XSKY_XEOS_S3`                     | xsky_xeos_s3                       |
| `OPEN_TELEKOM_CLOUD_OBS_S3`        | open_telekom_cloud_obs_s3          |