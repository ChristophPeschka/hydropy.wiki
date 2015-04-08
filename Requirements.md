hydropy itself is a pure Python3 application, hence platform-independent. However, the following prerequesites must be met prior to installation:

- Python 3 (recommended: 3.2 or later)  
- PostgreSQL 9.x (or any later version of PostgreSQL) http://www.postgresql.org/
- PostGIS 2.x (or any later version of PostGIS) http://postgis.net/

All of the above are Free Open Source Software packages, obtaining and installing them may vary depending on Your OS. As an example, the following Bash commands will do the job on Ubuntu-based distributions:
  
    sudo apt-get install python3 postgresql postgresql-server postgis
    createdb YOURSPATIALDB
    psql -d YOURSPATIALDB -c "CREATE EXTENTION postgis;"
    psql -d YOURSPATIALDB -c "CREATE EXTENSION postgis_topology;"
    psql -d YOURSPATIALDB -c "CREATE EXTENSION postgis_tiger_geocoder;"  # this last line is optional an only required if you intend to use the tiger-geocoder

You should now have a running database called YOURSPATIALDB, extended with spatial and geographical object-awareness. Test if the above steps were successful by typing:
  
    psql -d YOURSPATIALDB -c "\d"
