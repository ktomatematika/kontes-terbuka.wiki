Here are some things you need to look for when setting up this project.

Problem 

pg_dump: server version: 12; pg_dump version: 10
pg_dump: aborting because of server version mismatch

Solution

sudo apt-get update
sudo apt-get install postgresql-12 postgresql-server-dev-12

Problem

Permission denied @ apply2files - /your/path/file/or/folder

Solution

sudo chown -R ${LOGNAME}:staff /your/path/file/or/folder