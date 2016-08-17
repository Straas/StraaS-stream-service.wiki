## FTP simple
1. Use FTP to batch upload video files into `/upload` folder 
2. After uploading finished, trigger transcoding via
  1. Upload the `iamdone.txt` file as EOF file
  1. Use [Add Job](https://github.com/StraaS/StraaS-stream-service/blob/master/sections/control.md#add_job) API
3. After transcoding finished, download the result files from `/download` folder

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftp_client.png" width="400" />
