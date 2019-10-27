How to spin up the same environment setting docker in any PC

1. Set the variable **LAWDIR** to the main dir path.
   1. **IN LINUX** -> `export LAWDIR="/path/to/folder"`
   2. **IN WINDOW** -> `SET LAWDIR="c:\path\to\dir"`
2. Run the docker-composer up commmand from the Lawdir path using following commmand
`docker-composer -f ./Docker/Development/docker-compose.yml up --build`