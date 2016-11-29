## floyd用google::protobuffer实现节点间数据交互。proto目录下存放所有proto文件。这些文件定义了消息格式，解释如下：
* meta.proto: 新节点加入时，通过meta_thread向seed节点的meta_thread请求集群所有节点的ip/port信息。meta.proto即定义了此类消息。
* command.proto: 调用floyd进行读写，加锁等操作时，floyd会根据情况向其他节点的worker-thread发送命令。如dirty-write操作，floyd会在写入db后向其他节点发送dirty——write命令要求其向db写入。command.proto即定义了此类消息。
* raft.proto: floyd利用raft实现强一致。raft协议中的各项rpc消息，如request-vote，append-entry等，在raft.proto中定义。
