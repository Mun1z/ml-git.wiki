# Google Drive API configuration

This section aims to explain how to enable Google Drive API and configure OAuth 2.0 credentials to use with ml-git.

#### Enabling Drive API

You need to create a project in Google developer console to activate Drive API, follow instructions bellow:

**1. Access [console developer](https://console.developers.google.com/) and click on create project:**

![create_project](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/start_screen.png?raw=true)

**2. Then type name of your preference and click on "CREATE" button:**

![project_name](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/create_project_screen.png?raw=true)

**3. Go back to dashboard and enable Drive API:**


![enable_api](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/enable_api.png?raw=true)

**4. Search for Drive API on search bar:**

![search_bar](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/search_api_bar.png?raw=true)

![search_bar](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/enable_api_buttom.png?raw=true)

#### Creating credentials

When you finish Enabling API step, you need to create your credentials and configure authentication consent screen.

**1. Click on create credentials:**

![select_credentials_type](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/select_credentials_api.png?raw=true)

![cosent_screen](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/consent_screen.png?raw=true)


**2. Select user type of your consent:**

![consent_user_type](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/consent_user_type.png?raw=true)

**3. Add application name to authentication consent screen:**

![app_name_consent](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/consent_app_name.png?raw=true)

**4. Change application's scope if you prefer and save:**

![consent_save](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/consent_save.png?raw=true)

**5. Go back to dashboard and click on create credentials and generate your API KEY:**

![create_credentials](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/create_credentials_screen.png?raw=true)

![api_key](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/create_api_key.png?raw=true)

**6. Generate OAuth client id:**

![oauth_client_id](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/create_oauth_client_id.png?raw=true)

**7. Add client name and select application type:**

![select_app_type](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/select_other_oauth_client.png?raw=true)

**8. Finally you can download your credentials file:**

![dash_board_download_credentials.json](https://github.com/HPInc/ml-git/blob/master/docs/drive_api_pic/download_credentials_json.png?raw=true)

# Setting up a ml-git project with Google Drive #

Create directory with name  of your preference and copy your credentials  file with name **credentials.json** inside the directory.

Add store configurations example:

```
$ ml-git repository store add path-in-your-drive --type=gdriveh --credentials=gdrive-credentials-path-folder
```

After that initialize the metadata repository:

```
$ ml-git dataset init
```



We strongly recommend that you add `push_threads_count: 10` option in your .**ml-git/config.yaml**, because of Google Drive API request limit of 10/s. This option change the number of workers used in multithreading push process, by default the number of workers is cpu numbers multiplied by 5. 

The push command was tested with 10 workers and the request limit was not exceeded.

Configuration example:

```
batch_size: 20
push_threads_count: 10
dataset:
  git: ''
labels:
  git: ''
model:
  git: ''
store:
  s3:
    mlgit-datasets:
      aws-credentials:
        profile: default
      region: us-east-1
```

