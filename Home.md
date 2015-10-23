# What is mod_performance and how to build

This is usual Apache module for Linux (CentOS, RedHat, Fedora, Debian, OpenSuse) which can: 1) accumulate requests resource usage; 2) gives ability to analize stored data. It takes such parameters of request as:

* requested virtualhost;
* requested file;
* URI;
* CPU usage %;
* Memory usage %;
* I/O usage;
* execution time;

Collected info can be stored in SQLite, MySQL, PostgreSQL database or in text file. Module’s filter provide an opportunity to save only especial requests (for example only php scripts).

Module can work with such apache configurations:

* Apache mod_php (prefork, worker, event);
* Apache itk + mod_php;
* Apache mod_ruid2 + mod_php
* Apache + suphp (patched by mod_performance patch)
* Apache + php-fpm (patched by mod_performance patch)

more info: 
* RU: http://wiki.bayrepo.net/ru/modperformance
* EN: http://wiki.bayrepo.net/en/modperformance

## How to build

Install on CentOS 5/6, Fedora 18, RHEL 5/6(root)

* disble selinux
* yum install httpd-devel apr-devel gd-devel sqlite3
* mkdir ~/tmp
* cd ~/tmp
* wget http://git.bayrepo.net/modperformance/snapshot/modperformance-master.tar.gz -O mod_performance.tar.gz
* tar -xvf mod_performance.tar.gz –strip 1
* make
* cp ~/tmp/.libs/mod_performance.so /etc/httpd/modules/
* cp ~/tmp/mod_performance.conf /etc/httpd/conf.d/
* uncomment LoadModule performance_module modules/mod_performance.so
* mkdir -p /opt/performance/
* chown apache:apache /opt/performance/
* chmod 755 /opt/performance/
* uncomment in mod_performance.conf strings #PerformanceDB and #PerformanceSocket
* service httpd restart

more info: 
* RU: http://wiki.bayrepo.net/ru/modperformance
* EN: http://wiki.bayrepo.net/en/modperformance

