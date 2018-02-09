
```
   |______|______|______|______|______|____......
   0s     1s     2s     3s     4s     5s
   
 When the network environment is good，quickly reach the limit speed： 
   0s 
     data->progress.dl_limit_size = data->progress.downloaded
     data->progress.dl_limit_start = now
     (data->progress.downloaded - data->progress.dl_limit_size) > (data->set.max_recv_speed)
     calculate_time = 900ms (Calculate the exact waiting time)
     waiting_time = 1.5s    (Re-receive data，updata value)

   1.5s 
     updata value:
     data->progress.dl_limit_size = data->progress.downloaded
     data->progress.dl_limit_start = now
repeat：
    (data->progress.downloaded - data->progress.dl_limit_size) > (data->set.max_recv_speed)
    calculate_time = 900ms (Calculate the exact waiting time)
    waiting_time = 1.5s    (Re-receive data，updata value)

   3s
    updata value:
     data->progress.dl_limit_size = data->progress.downloaded
     data->progress.dl_limit_start = now
repeat：
    (data->progress.downloaded - data->progress.dl_limit_size) > (data->set.max_recv_speed)
    calculate_time = 900ms (Calculate the exact waiting time)
    waiting_time = 1.5s    (Re-receive data，updata value)

   ............


```

`Each loop is idle for about 0.5 seconds`