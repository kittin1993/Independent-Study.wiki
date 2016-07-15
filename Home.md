Welcome to the Independent-Study wiki!

**fio command**

sudo fio --filename=/pretest/1M_file --rw=read --bs=128k --iodepth=32 --ioengine=libaio --direct=1 --name=volume-initialize --size=1000000 --output=1M_fio_result_s_1 --write_lat_log=1M_lat_s_1

**generate file**

sudo dd if=/dev/urandom of=10G_file bs=1000000 count=10000

**Mount EBS**
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html

lsblk
sudo file -s /dev/xvdf
sudo mkfs -t ext4 /dev/xvdf
sudo mkdir /data
sudo mount /dev/xvdf /data

sudo chmod +x genefile.sh

**S3 Command Line**
aws s3 cp s3://yumengxemr/ISlog/fio/ ./ --recursive --region us-east-1

Fio
reference
https://github.com/khailey/fio_scripts

**The format of latency log of fio**

> Format of entries is:
> 
>   time, rate/latency, data direction, block size
> 
> Time: in milliseconds. Bandwidth logs are usually 500 or 1000ms apart; that
> can be controlled by the config file with "bwavgtime=[x ms]".
> 
> Rate/latency: for bandwidth, this is in KB/sec. For latency, it's
> microseconds.
> 
> Data direction: 0 is read, 1 is write.
> 
> Block size: block size of IOs in bytes.
> 
> For those using R to analyze log files, I have some useful stuff here:
> 
>   https://github.com/joshcarter/fio_tools
> 
> In particular, /analysis/fio_log_parsers.R has read_bw_log() and
> read_lat_log() functions.


bash get execution time:
#!/bin/bash
start=`date +%s`

end=`date +%s`
runtime=$((end-start))
echo "Runtime was $runtime"