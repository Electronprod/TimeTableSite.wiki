# Introduction
You can configure TiimeTableSite in "settings.json" file.
Here is the default configuration file:
```
{
    "site": {
        "port": "80",
        "enabled": "true"
    },
    "remote_uploader": {
        "password": "TimeTableSite",
        "port": "90",
        "login": "electron",
        "enabled": "true"
    },
    "api": {
        "port": "81",
        "enabled": "true"
    }
}
```

# "Site" feature
If you want to disable the website built into the application, change the **"enabled"** parameter to **"false"**.
If you want to change website's port, change **"port" value** to port you want.
## How to use it?
Open this link in web browser: <server's ip> 
<br>
If your port not equal 80, open this link: <server's ip>:port
## How it looks?
<img width="948" alt="image" src="https://github.com/Electronprod/RemoteControl_Server/assets/80621922/f90f120b-6263-427b-9cdd-1b9f58695c17">

## Customization
If you want, you can change or create **.HTML files** as you want. Server also supports **.CSS files**, but it is recommended to insert into .HTML your CSS code.
# "API" feature
If you want to disable the API server built into the application, change the **"enabled"** parameter to **"false"**.
If you want to change api server's port, change **"port" value** to port you want.
## How to use it?
Open this link in web browser: <server's ip>:port
## Available requests
```
"get" - get all data from database
"getclasses" - get all classes from database
"getday/<DayID>/<classname>" - get all data for day and class
"getteacherlessons/<teacher>/<DayID>/<classname>" - get teacher's lessons for day and class
"getdaylessonsteacher"/<DayID>/<teacher> - get teacher's lessons for day
```
**NOTE**: These commands return the result with HTML code for beauty. <br>
If you only want the result, add "raw" to the command at the end. <br>
Examples:
```
get - getraw
getday - getdayraw
```

# "Remote uploader" feature
