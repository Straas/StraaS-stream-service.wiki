## FTP simple

### Step by step

#### Step1
Use `client_id` and `client_secret` to acquire `app_toke`. Fill in `<YOUR_CLIENT_ID>` and `<YOUR_CLIENT_SECRET>` in below.

```sh
curl -X POST --header 'Content-Type: application/json' \
  --header 'Accept: application/json' \
  -d '{"client_id":<YOUR_CLIENT_ID>,"client_secret":<YOUR_CLIENT_SECRET>}' \
  'https://cms.straas.io/api/v1/app/token'
```

You will get the `app_token` in the response as below

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjg4MywiZXhwIjoxNDY4NTcyNDMyfQ.mfSXrlBtGLckF3X3Ig5sCH-wX2-9grOpXw0BOsM_PWs"
}
```

#### Step2
Login FTP by `account` and `password`.

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftpsteps/p1-ftplogin.jpg" width="800" />

#### Setp3
After login, you could find `upload` folder for uploading the source video files and `download` folder for downloading the transcoded result.

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftpsteps/p2-ftpfolders.jpg" width="800" />

#### Step4
Enter `upload` folder and select the files you want to transcode then drag them into `upload` folder.

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftpsteps/p3-dragfilesupload.jpg" width="800" />


#### Step5
Use you `client_id` and `client_secret`

1. Use FTP to batch upload video files into `/upload` folder 
2. After uploading finished, trigger transcoding via
  1. Upload the `iamdone.txt` file as EOF file
  1. Use [Add Job](https://github.com/StraaS/StraaS-stream-service/blob/master/sections/control.md#add_job) API
3. After transcoding finished, download the result files from `/download` folder

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftp_client.png" width="400" />

