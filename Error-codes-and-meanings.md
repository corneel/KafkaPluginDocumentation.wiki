# Unreal Engine Kafka Plugin Wiki
Copyright (c) 2018

## Error codes
Error codes and descriptions are implemented by exposing the Librdkafka codes and descriptions. As per the documentation that can be found in the Librdkafka C++ interface header file (https://github.com/edenhill/librdkafka/blob/master/src-cpp/rdkafkacpp.h), the error codes and their meanings are listed here below:

/* Internal errors to rdkafka:   
/** Begin internal error codes   
ERR__BEGIN = -200  
/** Received message is incorrect   
ERR__BAD_MSG = -199  
/** Bad/unknown compression   
ERR__BAD_COMPRESSION = -198  
/** Broker is going away   
ERR__DESTROY = -197  
/** Generic failure   
ERR__FAIL = -196  