I had inherited a prebuilt database hence, couldn't use the Django ORM (ie. Django models) thus, I had to use external SQL connector. I had the following options:
* PyMySQL
* MySQLdb 
* MySQL-python-- not using cause no Python3 support as of Feb, 2019 [official-link](https://pypi.org/project/MySQL-python/)
* MySQL-Connector-Python [official-link](https://pynative.com/python-mysql-database-connection/)
* mysqlclient-- A fork of MySQLdb1 and supposedly the fastest [official-link](https://github.com/PyMySQL/mysqlclient-python)

Between PyMySQL and MySQLdb, this [link](https://stackoverflow.com/questions/7224807/what-is-pymysql-and-how-does-it-differ-from-mysqldb-can-it-affect-django-deploy) was the deciding factor.

The choice between MySQL-Connector-Python vs PyMySQL vs mysqlclient was resolved reading this [link](https://stackoverflow.com/questions/43102442/whats-the-difference-between-mysqldb-mysqlclient-and-mysql-connector-python)

So, I picked mysqlclient.

If you are a MAC user as of Feb, 2019 you will face issues like _mysql_config not found_ if you follow the [official link](https://github.com/PyMySQL/mysqlclient-python)
To resolve this, read _Trevor James's answer_ [here](https://stackoverflow.com/questions/25459386/mac-os-x-environmenterror-mysql-config-not-found)

No need to install python3-dev if using mac

_brew info mysql_ can be used to check mysql version


[A good survey](https://wiki.openstack.org/wiki/PyMySQL_evaluation) of all the connectors available