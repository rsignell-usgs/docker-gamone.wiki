So you can do `docker ps` to see what containers are running, but how can you see what was mounted with a specific container, for example seeing the mappings to the configuration and data files on thredds?

Assuming we have a docker container named `tds-dev` running, we can see all the gory details by simply typing `docker inspect tds-dev`, but it's a lot cleaner to select/format the output of `docker inspect` with these two commands:

* Look at the `Binds`:
```
 docker inspect -f "{{ json .HostConfig.Binds }}" tds-dev | python -m json.tool
```
produces
```
[
    "/usgs:/usgs",
    "/clay/usgs:/clay/usgs",
    "/opt/docker/usgs-dev/tomcat-thredds:/opt/tomcat/content/thredds",
    "/opt/docker/usgs-dev/tomcat-thredds/tomcat-users.xml:/opt/tomcat/conf/tomcat-users.xml"
]
```
* Look at the `Mounts`: 
```
 docker inspect -f "{{ json .Mounts }}" tds-dev | python -m json.tool
```
produces:
```
[
    {
        "Destination": "/clay/usgs",
        "Mode": "",
        "RW": true,
        "Source": "/clay/usgs"
    },
    {
        "Destination": "/opt/tomcat/content/thredds",
        "Mode": "",
        "RW": true,
        "Source": "/opt/docker/usgs-dev/tomcat-thredds"
    },
    {
        "Destination": "/opt/tomcat/conf/tomcat-users.xml",
        "Mode": "",
        "RW": true,
        "Source": "/opt/docker/usgs-dev/tomcat-thredds/tomcat-users.xml"
    },
    {
        "Destination": "/usgs",
        "Mode": "",
        "RW": true,
        "Source": "/usgs"
    }
]
```
