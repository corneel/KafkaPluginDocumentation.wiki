# Unreal Engine Kafka Plugin Wiki
Copyright (c) 2018

* **[Home](https://github.com/corneel/KafkaPluginDocumentation/wiki/Unreal-Engine-Kafka-Plugin-Wiki)**
* **[Error codes and their meanings](https://github.com/corneel/KafkaPluginDocumentation/wiki/Error-codes-and-meanings)**

## Error codes
Error codes and descriptions are implemented by exposing the Librdkafka codes and descriptions. As per the documentation that can be found in the Librdkafka C++ interface header file (https://github.com/edenhill/librdkafka/blob/master/src-cpp/rdkafkacpp.h), the error codes and their meanings are listed here below:

### Internal Error Codes


| Error         | Code          | Description | 
| ------------- |:-------------:|:------------| 
| BAD_MSG | -199 | Received message is incorrect |
| BAD_COMPRESSION | -198 | Bad/unknown compression |
| DESTROY | -197 | Broker is going away |
| FAIL | -196 | Generic failure |
| TRANSPORT | -195 | Broker transport failure |
| CRIT_SYS_RESOURCE | -194 | Critical system resource |
| RESOLVE | -193 | Failed to resolve broker |
| MSG_TIMED_OUT | -192 | Produced message timed out|
| PARTITION_EOF | -191 | Reached the end of the topic+partition queue on the broker. Not really an error. |
| UNKNOWN_PARTITION | -190 | Permanent: Partition does not exist in cluster. |
| FS | -189 | File or filesystem error |
| UNKNOWN_TOPIC | -188 | Permanent: Topic does not exist in cluster. |
| ALL_BROKERS_DOWN | -187 | All broker connections are down. |
| INVALID_ARG | -186 | Invalid argument | or invalid configuration |
| TIMED_OUT | -185 | Operation timed out |
| QUEUE_FULL | -184 | Queue is full |
| ISR_INSUFF | -183 | ISR count < required.acks |
| NODE_UPDATE | -182 | Broker node update |
| SSL | -181 | SSL error |
| WAIT_COORD | -180 | Waiting for coordinator to become available. |
| UNKNOWN_GROUP | -179 | Unknown client group |
| IN_PROGRESS | -178 | Operation in progress |
| PREV_IN_PROGRESS | -177 | Previous operation in progress | wait for it to finish. |
| EXISTING_SUBSCRIPTION | -176 | This operation would interfere with an existing subscription |
| ASSIGN_PARTITIONS | -175 | Assigned partitions (rebalance_cb) |
| REVOKE_PARTITIONS | -174 | Revoked partitions (rebalance_cb) |
| CONFLICT | -173 | Conflicting use |
| STATE | -172 | Wrong state |
| UNKNOWN_PROTOCOL | -171 | Unknown protocol |
| NOT_IMPLEMENTED | -170 | Not implemented |
| AUTHENTICATION | -169 | Authentication failure|
| NO_OFFSET | -168 | No stored offset |
| OUTDATED | -167 | Outdated |
| TIMED_OUT_QUEUE | -166 | Timed out in queue |
| UNSUPPORTED_FEATURE | -165 | Feature not supported by broker |
| WAIT_CACHE | -164 | Awaiting cache update |
| INTR | -163 | Operation interrupted |
| KEY_SERIALIZATION | -162 | Key serialization error |
| VALUE_SERIALIZATION | -161 | Value serialization error |
| KEY_DESERIALIZATION | -160 | Key deserialization error |
| VALUE_DESERIALIZATION | -159 | Value deserialization error |
| PARTIAL | -158 | Partial response |
| READ_ONLY | -157 | Modification attempted on read-only object |
| NOENT | -156 | No such entry / item not found |
| UNDERFLOW | -155 | Read underflow |

### Kafka Broker Errors

| Error         | Code          | Description | 
| ------------- |:-------------:|:------------| 
| ERR_UNKNOWN | -1 | Unknown broker error |
| ERR_NO_ERROR | 0 | Success |
| ERR_OFFSET_OUT_OF_RANGE | 1 | Offset out of range |
| ERR_INVALID_MSG | 2 | Invalid message |
| ERR_UNKNOWN_TOPIC_OR_PART | 3 | Unknown topic or partition |
| ERR_INVALID_MSG_SIZE | 4 | Invalid message size |
| ERR_LEADER_NOT_AVAILABLE | 5 | Leader not available |
| ERR_NOT_LEADER_FOR_PARTITION | 6 | Not leader for partition |
| ERR_REQUEST_TIMED_OUT | 7 | Request timed out |
| ERR_BROKER_NOT_AVAILABLE | 8 | Broker not available |
| ERR_REPLICA_NOT_AVAILABLE | 9 | Replica not available |
| ERR_MSG_SIZE_TOO_LARGE | 10 | Message size too large |
| ERR_STALE_CTRL_EPOCH | 11 | StaleControllerEpochCode |
| ERR_OFFSET_METADATA_TOO_LARGE | 12 | Offset metadata string too large |
| ERR_NETWORK_EXCEPTION | 13 | Broker disconnected before response received |
| ERR_GROUP_LOAD_IN_PROGRESS | 14 | Group coordinator load in progress |
| ERR_GROUP_COORDINATOR_NOT_AVAILABLE | 15 | Group coordinator not available |
| ERR_NOT_COORDINATOR_FOR_GROUP | 16 | Not coordinator for group |
| ERR_TOPIC_EXCEPTION | 17 | Invalid topic |
| ERR_RECORD_LIST_TOO_LARGE | 18 | Message batch larger than configured server segment size |
| ERR_NOT_ENOUGH_REPLICAS | 19 | Not enough in - sync replicas |
| ERR_NOT_ENOUGH_REPLICAS_AFTER_APPEND | 20 | Message(s) written to insufficient number of in - sync replicas |
| ERR_INVALID_REQUIRED_ACKS | 21 | Invalid required acks value |
| ERR_ILLEGAL_GENERATION | 22 | Specified group generation id is not valid |
| ERR_INCONSISTENT_GROUP_PROTOCOL | 23 | Inconsistent group protocol |
| ERR_INVALID_GROUP_ID | 24 | Invalid group.id |
| ERR_UNKNOWN_MEMBER_ID | 25 | Unknown member |
| ERR_INVALID_SESSION_TIMEOUT | 26 | Invalid session timeout |
| ERR_REBALANCE_IN_PROGRESS | 27 | Group rebalance in progress |
| ERR_INVALID_COMMIT_OFFSET_SIZE | 28 | Commit offset data size is not valid |
| ERR_TOPIC_AUTHORIZATION_FAILED | 29 | Topic authorization failed |
| ERR_GROUP_AUTHORIZATION_FAILED | 30 | Group authorization failed |
| ERR_CLUSTER_AUTHORIZATION_FAILED | 31 | Cluster authorization failed |
| ERR_INVALID_TIMESTAMP | 32 | Invalid timestamp |
| ERR_UNSUPPORTED_SASL_MECHANISM | 33 | Unsupported SASL mechanism |
| ERR_ILLEGAL_SASL_STATE | 34 | Illegal SASL state |
| ERR_UNSUPPORTED_VERSION | 35 | Unuspported version |
| ERR_TOPIC_ALREADY_EXISTS | 36 | Topic already exists |
| ERR_INVALID_PARTITIONS | 37 | Invalid number of partitions |
| ERR_INVALID_REPLICATION_FACTOR | 38 | Invalid replication factor |
| ERR_INVALID_REPLICA_ASSIGNMENT | 39 | Invalid replica assignment |
| ERR_INVALID_CONFIG | 40 | Invalid config |
| ERR_NOT_CONTROLLER | 41 | Not controller for cluster |
| ERR_INVALID_REQUEST | 42 | Invalid request |
| ERR_UNSUPPORTED_FOR_MESSAGE_FORMAT | 43 | Message format on broker does not support request |
| ERR_POLICY_VIOLATION | 44 | Isolation policy volation |
| ERR_OUT_OF_ORDER_SEQUENCE_NUMBER | 45 | Broker received an out of order sequence number |
| ERR_DUPLICATE_SEQUENCE_NUMBER | 46 | Broker received a duplicate sequence number |
| ERR_INVALID_PRODUCER_EPOCH | 47 | Producer attempted an operation with an old epoch |
| ERR_INVALID_TXN_STATE | 48 | Producer attempted a transactional operation in an invalid state |
| ERR_INVALID_PRODUCER_ID_MAPPING | 49 | Producer attempted to use a producer id which is not currently assigned to its transactional id |
| ERR_INVALID_TRANSACTION_TIMEOUT | 50 | Transaction timeout is larger than the maximum value allowed by the brokers max.transaction.timeout.ms |
| ERR_CONCURRENT_TRANSACTIONS | 51 | Producer attempted to update a transaction while another concurrent operation on the same transaction was ongoing |
| ERR_TRANSACTION_COORDINATOR_FENCED | 52 | Indicates that the transaction coordinator sending a WriteTxnMarker is no longer the current coordinator for a given producer |
| ERR_TRANSACTIONAL_ID_AUTHORIZATION_FAILED | 53 | Transactional Id authorization failed |
| ERR_SECURITY_DISABLED | 54 | Security features are disabled |
| ERR_OPERATION_NOT_ATTEMPTED | 55 | Operation not attempted |

