Cucumber-JUtils has a set of predefined steps that helps you in certain tasks:

- ### Define scenario variables
```gherkin
* load vars from dir "path/to/dir"
* load vars from file "path/to/file"
Given var a="1"
```
- ### Match values
```gherkin
Given var a="1"
And var b="1"
Then Match #[a] with "#[b]"
Given var json1 =
"""
  {
    "name": "J.*n",
    "age": "\\d+",
  }
"""
And var json2=
"""
  {
	"name": "John",
	"age": 30,
  }
"""
Then Match #[json1] with "#[json2]"
```
- ### Compare dates:
```gherkin
Then Check period from "2018-02-03 01:00:00" to "2019-02-03 01:00:00" is 1 YEARS using date time pattern yyyy-MM-dd HH:mm:ss
And Check period from "2018-02-03 01:00:00" to "2019-02-02 12:01:10" is 364 DAYS using date time pattern yyyy-MM-dd HH:mm:ss
And Check period from "2019-02-03 01:02:12" to "2019-02-03 23:59:10" is 22 HOURS using date time pattern yyyy-MM-dd HH:mm:ss
``` 
    
- ### Connect to SQL databases, execute queries, match results and also execute updates:
```gherkin
Scenario: Test MYSQL client select
  Given SQL data source from file path "config/database/mysql.properties"
  Then SQL execute query "select * from gift order by person_id asc limit 3" and match result with
          | person_id | gift                                                 |
          | .*        | .*                                                   |
          | 21189037  | fun & joy for everybody!                             |
          | 21193939  | Leica M9-P Hermes Edition: http://vimeo.com/42108675 |
``` 
where *mysql.properties* contains database connection configuration:
```
driver=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://mydatabase-url:3306/PARTY?autoReconnect=true&serverTimezone=UTC
username=tooluser
password=*****
```
```gherkin
Scenario: Test POSTGRESQL client simple insert with tabular data
  Given SQL data source from file path "config/database/psql.properties"
  Then SQL INSERT into table "mag" the following data
          | person_id | description       |
          | 14        | http://heheheh.ro |
          | 16        | null              |
          | 17        | wow               |
```
- ### Execute shell / bash  commands:
```gherkin
* SHELL execute command "ls -alh" and check response=".*"
``` 
- ### Connect via SSH to a remote server and execute bash commands:
```gherkin
Given JSCH connection from properties file "config/jsch/jsch.properties"
Then JSCH execute command "hostname -f" and check response="vm-test\d+.sandbox.lan"
```
where _jsch.properties_ contains:
```
host=vm-slev.lan 
port=22 
user=tanja 
password=*****
privateKey=/home/tanja/.ssh/id_rsa
```
