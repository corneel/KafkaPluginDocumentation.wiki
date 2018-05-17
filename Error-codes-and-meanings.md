# Unreal Engine Kafka Plugin Wiki
Copyright (c) 2018

## Error codes
Error codes and descriptions are implemented by exposing the Librdkafka codes and descriptions. As per the documentation that can be found in the Librdkafka C++ interface header file (https://github.com/edenhill/librdkafka/blob/master/src-cpp/rdkafkacpp.h), the error codes and their meanings are listed here below:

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

