## FTP simple

### Step by step

#### Step0
You should have below prerequisite from our StraaS operation team.

| prerequisite | purpose |
| --- | --- |
| `<YOUR_CLIENT_ID>` | used to get `app_token` |
| `<YOUR_CLIENT_SECRET>` | used to get `app_token` |
| `<YOUR_ACCOUNT>` | used to login FTP and issue API request |
| `<YOUR_FTP_PASSWORD>` | used to login FTP |

#### Step1
Use `client_id` and `client_secret` to acquire `app_token`. Fill in `<YOUR_CLIENT_ID>` and `<YOUR_CLIENT_SECRET>` in below command.

```sh
curl -X POST --header 'Content-Type: application/json' \
  --header 'Accept: application/json' \
  -d '{"client_id":<YOUR_CLIENT_ID>,"client_secret":<YOUR_CLIENT_SECRET>}' \
  'https://cms.straas.io/api/v1/app/token'
```

You will get the `app_token` in the response as below. Keep it for the upcoming steps. (**Note:** the `app_token` is with expiration time, if it is expired you can use above command to get the new one)

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjg4MywiZXhwIjoxNDY4NTcyNDMyfQ.mfSXrlBtGLckF3X3Ig5sCH-wX2-9grOpXw0BOsM_PWs"
}
```

#### Step2
Login FTP by `<YOUR_ACCOUNT>` and `<YOUR_FTP_PASSWORD>`.

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftpsteps/p1-ftplogin.jpg" width="800" />

#### Setp3
After login, you could find `upload` folder for uploading the source video files and `download` folder for downloading the transcoded result.

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftpsteps/p2-ftpfolders.jpg" width="800" />

#### Step4
Enter `upload` folder and select the files you want to transcode then drag them into `upload` folder.

<img src="https://github.com/StraaS/StraaS-stream-service/blob/master/images/wiki/ftpsteps/p3-dragfilesupload.jpg" width="800" />


#### Step5
After uploading done, there are 2 methods to trigger the batch transcoding job as below. The **Method2** provides finer grained interaction of the batch transcoding job (It can track the progress of the job). 

1. Upload a file with specified name called `iamdone.txt` into the `upload` folder.
1. **Use [Add Job](https://github.com/StraaS/StraaS-stream-service/blob/master/sections/control.md#add_job) API**


#### Step6
If you use Method1, the transcoding job will be triggered after uploading `iamdone.txt`, the transcoded result files will appear in the `download` folder after a while, take a cup of coffee then come back check.

If you use Method2, the transcoding job is triggered by calling [Add Job](https://github.com/StraaS/StraaS-stream-service/blob/master/sections/control.md#add_job) API as below command. The parameters of post body are explained briefly as below (detailed [here](https://github.com/StraaS/StraaS-stream-service/blob/master/sections/control.md#add_job)).

```sh
curl -X POST --header 'Authorization: <YOUR_APPLICATION_TOKEN>' \
  -d '{"account":<YOUR_ACCOUNT>, \
       "job_id":"abcd", \
       "callback_url":"straas.io/callback", \
       "encoder_profile":[{"resolution":"720p","bitrate":2000}]}' \
  "https://tx.straas.io/api/v1/jobs"
```

| Field | Mandatory | Description |
| --- | --- | --- |
| `account` | yes | `YOUR_ACCOUNT` |
| `job_id` | yes | the unique id you generate to identify this job |
| `callback_url` | | the callback entry (`POST` method) for this job | ex: `http://www.abc.com/notifications`, detail [here](#callback) |
| `encoder_profile` | | customized bitrate for some resolution |


#### Step7
For Method2, the registered `callback_url` will be notified when the job is finished. Then you can download the result from the `download` folder of FTP.

