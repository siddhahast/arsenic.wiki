# I have never seen arsenic and might never see it!

#Setup Steps : 
1. Install tomcat : use **brew**
2. Use the following ~/.bash_profile to create aliases for speedy deployments

`export PATH="/usr/local/bin:$PATH"`

`alias kt='catalina stop'`

`alias tomcat-start='catalina jpda start'`

`alias package='mvn clean package'`

`alias copywar='package; cp -rf target/*.war /usr/local/Cellar/tomcat/9.0.12/libexec/webapps'`

`alias ud='basename target/*.war | xargs -I WARFILE rm -rf /usr/local/Cellar/tomcat/9.0.12/libexec/webapps/WARFILE; basename target/*.war .war | xargs -I WARFILE rm -rf  /usr/local/Cellar/tomcat/9.0.12/libexec/webapps/WARFILE'`

`alias deploy='kt;ud;copywar;tomcat-start'`

`alias lst='ls /usr/local/Cellar/tomcat/9.0.12/libexec/webapps'`

`alias deploy='kt;ud;copywar;tomcat-start'`

3. Use a postman app to see the results in a good JSON format: 
4. More will be added and the serial number (4) will increment with time.

> When we speak without jargon, it frees us from hiding behind knowledge we don’t have.


