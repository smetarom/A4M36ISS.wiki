# jak nastartovat images

druhy system
`docker run -it -p 8083:8082 -p 9093:9092 -p 8081:8080 -p 8444:8443 --name=iss-jejich jpechane/course-sys-int-systems
`

nas system
`docker run -dit -p 8181:8181 -p 8080:8080 -p 8443:8443 --link iss-jejich:iss-jejich --name iss-one-dead3 mykogen/iss:v3 /bin/bash -c '/root/scripts/startAll.sh & /bin/bash'
`