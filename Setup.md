https://reactnative.dev/docs/environment-setup

1. Cài Windows Powershell (Admin)
   * Search Windows Powershell. Run bằng quyền Admin
    Chạy lệnh 

    Bước 1. ```Get-ExecutionPolicy``` Nếu thấy nó trả về Restricted thì qua bước 2

    Bước 2. ``` Set-ExecutionPolicy AllSigned``` hoặc ```Set-ExecutionPolicy Bypass -Scope Process```

    Bước 3 : ```choco install -y nodejs.install openjdk8```

    Bước 4. Cài đặt Chocolatey 

    ```Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))```



2. Setup môi trường
   ```
    ANDROID_HOME         :   C:\Users\quan1\AppData\Local\Android\Sdk 
    ANDROID_SDK_ROOT     :   C:\Users\quan1\AppData\Local\Android\Sdk
    JAVA_HOME            :   C:\Program Files\Java\jdk-15.0.1
    NVM_HOME             :   C:\Users\quan1\AppData\Roaming\nvm
   ```

3. Add platform-tools to Path

Open the Windows Control Panel.

Click on User Accounts, then click User Accounts again

Click on Change my environment variables

Select the Path variable.

Click Edit.
Click New and add the path to platform-tools to the list.

```%LOCALAPPDATA%\Android\Sdk\platform-tools```


    