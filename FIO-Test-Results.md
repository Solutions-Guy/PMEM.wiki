fio
version 3.1
bs= 64KiB,
ioengine = libaio , iodepth =8 numjobs =8 io_size =512M runtime=600 filesize =64M
target=/home/ twinuser pmem

Random Write
* WRITE: bw =974MB/s 
* DETAIL: bw =929MiB/s (974MB/s), 929MiB/s 929MiB/s (974MB/s-974MB/s), io =4096MiB (4295MB), run=4410 4410msec

Random Read
* READ: bw =6,162MB/s 
* DETAIL: bw =5877MiB/s (6162MB/s), 5877MiB/s 5877MiB/s (6162MB/s-6162MB/s), io =4096MiB (4295MB), run=697 697msec

Seq Write
* WRITE: bw =1,174MB/s 
* Detail: bw=1120MiB/s (1174MB/s), 1120MiB/s 1120MiB/s (1174MB/s-1174MB/s), io =4096MiB (4295MB), run=3657 3657msec

Seq read
* READ: bw =6,517MB/s 
* Detail: bw =6215MiB/s (6517MB/s), 6215MiB/s 6215MiB/s (6517MB/s-6517MB/s), io =4096MiB (4295MB), run=659 659msec