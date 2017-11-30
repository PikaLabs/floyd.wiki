### read_bench

使用simple read_bench.cc 进行读取性能测试, 对比使用lease read 和走 raft 标准的通过AppendEntries read 的性能对比


#### AppendEntries read

multi threads test to get performance thread num 32 key size 10 item number 100000

read_bench reading 3200000 datas cost time microsecond(us) 120130741, qps 26637

#### lease read

