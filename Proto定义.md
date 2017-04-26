## Floyd Proto
* Floyd节点间通信使用ProtoBuf；
* proto文件在`floyd/proto/`
    - command.proto
    - raft.proto
    - log_meta.proto

### command.proto
* command.proto: 调用floyd进行读写，加锁等操作时，floyd会根据情况向其他节点的worker-thread发送命令。如dirty-write操作，floyd会在写入db后向其他节点发送dirty——write命令要求其向db写入。

### raft.proto
* raft.proto: Raft协议中的RPC请求，如RequestVote，AppendEntries;

### log.proto
