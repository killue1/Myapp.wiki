New  Store Guide
Suresh_Chandran@C4AIT

*extra: MD + ip/MD+ inter-store <> /IP change Full load/ Pos outbound /

**RefLinks**
[P4ISO] (http://10.148.0.128/do/view/Main/SetupP4CMPlusFromImage)()
[Prep](http://10.148.0.128/do/view/Main/CMPlusServerPreparation)
[Part2](http://10.148.0.128/do/view/L2KnowledgeBase/NewStoreSetupGuidePart2#5_2_Server_Setup)
[JIRA](]https://jira.edc.carrefour.com/browse/PCM-13042)   https://10.244.100.44/secure/Dashboard.jspa

ll  /var/lib/cmplus-activemq-config/sysroot/apps/cmplus/apache-activemq/conf/activemq.xml

08V
IP (Temp) : 10.140.242.161
IP Subnet Mask (Temp): 255.255.255.0
Gateway : 10.140.242.254



-----------------------------------------------Part  I--------------------------------------------------
chattr -i /etc/nologin && rm /etc/nologin
ls /usr/lib/cups/filter/rastertortlabel




The image URL for TW: http://10.140.242.165/Store/CentOS/repos/image/cmplus/CMPlusServerTemplate.iso
--The image URL for CN: http://10.132.249.52/Store/CentOS/repos/image/cmplus/CMPlusServerTemplate.iso

########################################
SCD=08V
SERVER_IP="$(grep '^ipaddr=' /var/lib/cmplus-system-config/store.conf | cut -d= -f2)"
Gateway=10.140.242.254
FormalSERVER_IP="$(grep 'tp_ipaddr=' /var/lib/cmplus-system-config/store.conf | cut -d= -f2)"

echo $SCD 
echo $SERVER_IP $Gateway
echo $FormalSERVER_IP


-------------------host-------------------
sudoedit /etc/hosts

# For CN
echo "$SERVER_IP    p4cm${SCD}.cn.carrefour.com     cn${SCD}s1" >>/etc/hosts
echo "#$FormalSERVER_IP    p4cm${SCD}.cn.carrefour.com     tw${SCD}s1" >>/etc/hosts

echo "10.132.249.52 store.asia.carrefour.com" >> /etc/hosts



# For TW
echo "$SERVER_IP    p4cm${SCD}.tw.carrefour.com     tw${SCD}s1" >>/etc/hosts
echo "#$FormalSERVER_IP    p4cm${SCD}.tw.carrefour.com     tw${SCD}s1" >>/etc/hosts


--echo "10.140.242.165 store.asia.carrefour.com" >> /etc/hosts


----------------IP setting-----root-------------------

nmcli d show   
systemctl restart Network


---------------Setup Hostname---------------

#For CN Store
sudo hostnamectl set-hostname --static cn${SCD}s1

#For TW store
sudo hostnamectl set-hostname --static tw${SCD}s1

------------------------------------------------

# Install host profile#
# For CN, add the host to the server list
http://wiki.asia.carrefour.com/do/view/Main/ChinaP4CMPlusServerList

# For TW, add the host to the server list
http://wiki.asia.carrefour.com/do/view/Main/TaiwanP4CMPlusServerList
----------------------------------------------------------------------------------------------------------------------------------------------
rpm -U http://sysman.asia.carrefour.com/rpm/cmplus-system-config/host/$(hostname)/build

yum update carrefour-release --disableplugin=rhnplugin --disablerepo=c4-hk-mapr

yum clean all && yum makecache fast
yum update --disableplugin=rhnplugin --disablerepo=c4-hk-updates

-----------------------------------------------------------------------------------------------------------------------------------------------
# Install CMplus related packages for CN
yum install --disableplugin=rhnplugin cmplus-cn

# Install CMplus related packages for TW
yum install  --disableplugin=rhnplugin cmplus-tw


#This is only required for TW servers
wget http://10.140.242.165/Store/CentOS/repos/image/cmplus/cupsfilter/rastertortlabel -P /usr/lib/cups/filter/ || wget http://10.148.0.133/Store/CentOS/repos/image/cmplus/cupsfilter/rastertortlabel -P /usr/lib/cups/filter/ 

chmod 755 /usr/lib/cups/filter/rastertortlabel && ls -lrth /usr/lib/cups/filter/rastertortlabel


#*for VM*:
echo "blacklist floppy" >> /etc/modprobe.d/blacklist.conf
lsmod | grep floppy
modprobe -r floppy

***util edtion should be same***
rpm -qa cmplus-util
yum update cmplus-util --disableplugin=*
or
yum downgrade cmplus-util --disableplugin=*

#Remove repository IPs from hosts configuration

ntpdate -s timesrv.carrefour.com && hwclock -w




*************************************PART II*******************************
pg_dumpall -h "10.136.176.1" -U cmplus -cs > /tmp/db_setup.sql

#cmplus-util-46.0-1C4AIT.el7.centos.noarch
#cmplus-3-3C4AIT.noarch
#cmplus-tw-3-3C4AIT.noarch

check:  rpm -q cmplus cmplus-tw
date
cat /etc/hosts

sudo -i -u postgres psql -l
sudo -i -u tomcat /util/stoptc.sh
sudo -i -u tomcat /util/stopreport.sh

-----------------Verify Folder Structure in  NEW store ------------------------------
Get REF store Folder Structure

#cat << EOF | while read line; do test -d $line && echo "OK" || echo "$line does not exist" ; done
/apps/cmplus/interface/uag/out/08R/counter
/apps/cmplus/interface/cmplus_fallback/backup
/apps/cmplus/interface/mdpluslfile/rejection/0
EOF

while read line; do test -d $line  || echo "$line does not exist" ; done < folderS

#Modify the IP in pg_hba.conf file
sudo -i -u postgres vi /apps/cmplus/postgre8.3.6/pgsql/data/pg_hba.conf

#For postgres 10
sudo -i -u postgres vi /apps/cmplus/postgres-db/pgsql/data/pg_hba.conf
host all all $newstoreip  trust
host all all 10.0.0.0/8 md5



StoreCode="$(grep 'code=' /var/lib/cmplus-system-config/store.conf | cut -d= -f2)"
echo $StoreCode
Error="Please double check this symbolic link"
OK="Symbolic link is correct"


[ $(readlink -f /basic3/C4DA.COM/edi/out)=="/apps/cmplus/interface/edi/out" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /apps/cmplus/interface/edi/out/po)=="/apps/cmplus/interface/edi/out/$StoreCode" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /basic3/C4DA.COM/CMS/in)=="/apps/cmplus/interface/cos/in" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /basic3/C4DA.COM/logistic/in)=="/apps/cmplus/interface/dcod/in" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /basic3/C4DA.COM/logistic/out)=="/apps/cmplus/interface/logistic/out" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /basic3/C4DA.COM/IMA/in)=="/apps/cmplus/interface/ima/in" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /basic3/C4DA.COM/fax/in)=="/apps/cmplus/interface/order/in" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /basic3/C4DA.COM/pos/in/)=="/apps/cmplus/interface/pos/in/$StoreCode" ] && echo "$OK" || echo "$Error";
[ $(readlink -f /apps/cmplus/interface/common_user_lock)=="/apps/cmplus/interface/user_lock/in/$StoreCode" ] && echo "$OK" || echo "$Error";

#Below Symbolic link is only for China servers.
[ $(readlink -f /basic3/C4DA.COM/ima/out/EdiConnect) == "/apps/cmplus/interface/ima/out/$StoreCode/EdiConnect" ] && echo "$OK" || echo "$Error";

==If err,the ... 
sudo -u tomcat ln -fs /basic3/C4DA.COM/pos/in -> /apps/cmplus/interface/pos/in/09Z


----------------------- CMPlus Application deployment.---------------

cd /tmp/;
sudo -u apps mkdir -p -m 777 /apps/war_file/{CMPlus-Patch,CMPlus-Release} && ls -l /apps/war_file;

#Clear deployment directories, work directories and logs in tomcat-app and tomcat-report server.
sudo -u tomcat rm -rf /apps/cmplus/tomcat-app/webapps/CMPlus/*;
sudo -u tomcat rm /apps/cmplus/tomcat-app/webapps/ROOT/P4CMP.CAB;
sudo -u tomcat rm -rf /apps/cmplus/tomcat-app/logs/* ;
sudo -u tomcat rm -rf /apps/cmplus/tomcat-app/work/Catalina/localhost/CMPlus* ;
sudo -u tomcat rm -rf /apps/cmplus/report/jasperfiles/* ;
sudo -u tomcat rm -rf /apps/cmplus/tomcat-report/webapps/CMPlus* ;
sudo -u tomcat rm -rf /apps/cmplus/tomcat-report/logs/* ;
sudo -u tomcat rm -rf /apps/cmplus/tomcat-report/work/Catalina/localhost/CMPlus* ;


tar -xzf /tmp/CMPlusWAR.tar.gz -C / && chmod 777 -fR /apps/war_file/CMPlus-* ;


sudo -u tomcat tar -xzf /tmp/WEB_ROOT.tar.gz -C / && sudo -u tomcat chmod 755 -R /apps/cmplus/tomcat-app/webapps/ROOT/ && ls -lrth /apps/cmplus/tomcat-app/webapps/ROOT/;

-------------- Validate /util/ folder and files. -----------------------

#Compare rpm package version with reference store.
rpm -q cmplus-util

#Check contents of /util/ folder and its files.
rpm -Vv cmplus-util

If  miss
sudo yum makecache fast --disableplugin=\* --disablerepo=\* --enablerepo=c4-hk-carrefour;
sudo yum update-to cmplus-util-??-2C4AIT* --disableplugin=\* --disablerepo=\* --enablerepo=c4-hk-carrefour;
--yum downgrade cmplus-util --disableplugin=*
 
---------------Create symbolic links for CMPlus, CMPlus_Reports and jasperfiles.--------------------
war_folder=REF_store warfolder
#readlink /apps/cmplus/tomcat-app/webapps/CMPlus | rev | cut -d "/" -f 2- | rev

war_folder=/apps/war_file/CMPlus-Patch/4.1.13/CMPlus-Patch-4.1.13
echo $war_folder 

sudo -u tomcat ln -sf ${war_folder}/CMPlus /apps/cmplus/tomcat-app/webapps/CMPlus;
sudo -u tomcat ln -sf ${war_folder}/CMPlus_Reports /apps/cmplus/tomcat-report/webapps/CMPlus_Reports;
sudo -u tomcat ln -sf ${war_folder}/jasperfiles /apps/cmplus/report/jasperfiles ;
sudo -u tomcat ln -sf ${war_folder}/CMPlusStockUpdate /apps/cmplus/tomcat-app/webapps/CMPlusStockUpdate

#Validate the symbolic links. The symbolic should point to the correct deployment directory.
ls -l /apps/cmplus/tomcat-app/webapps/CMPlus;
ls -l /apps/cmplus/tomcat-report/webapps/CMPlus_Reports;
ls -l /apps/cmplus/report/jasperfiles ;
ls -l /apps/cmplus/tomcat-app/webapps/CMPlusStockUpdate



-----Replace IP address and URLs with new server IP and URL in property files.---

RefStoreIP=10.136.176.1
NewStoreIP="$(grep '^ipaddr=' /var/lib/cmplus-system-config/store.conf | cut -d= -f2)"

echo $RefStoreIP $NewStoreIP

sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/applicationContext.xml;
sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/cmplus_env.properties;
sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/resource/postgreconfig.properties;
sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-report/webapps/CMPlus_Reports/WEB-INF/applicationContext.xml;
sudo -u tomcat sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/ROOT/ServerConfig.txt;
sudo -u tomcat sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/CMPlusStockUpdate/WEB-INF/classes/resources/applicationContext-jdbc.properties;
sudo -u tomcat sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/ROOT/AppConfig.xml;
sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/resource/inbounddbconfig.properties;

~~#Psql 8
sudo -u postgres sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/postgre8.3.6/pgsql/data/pg_hba.conf;

~~#For postgres 10
sudo -u postgres sed -i "s/$RefStoreIP/$NewStoreIP/g" /apps/cmplus/postgres-db/pgsql/data/pg_hba.conf;

#Change the report URL
rpt_url=$(grep "REPORT_URL" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/cmplus_env.properties | sed -r 's|.*http://(.*):9090/.*|\1|');
echo $rpt_url;

sed -i "s/$rpt_url/$(hostname -f)/g" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/cmplus_env.properties;


----verify---
grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/applicationContext.xml;
grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/cmplus_env.properties;
grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/resource/postgreconfig.properties;
grep "$NewStoreIP" /apps/cmplus/tomcat-report/webapps/CMPlus_Reports/WEB-INF/applicationContext.xml;
grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/resource/inbounddbconfig.properties;
grep -E "REPORT_URL|$NewStoreIP" /apps/cmplus/tomcat-app/webapps/CMPlus/WEB-INF/classes/cmplus_env.properties;
grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/CMPlusStockUpdate/WEB-INF/classes/resources/applicationContext-jdbc.properties;
sudo -u tomcat grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/ROOT/ServerConfig.txt;
sudo -u tomcat grep "$NewStoreIP" /apps/cmplus/tomcat-app/webapps/ROOT/AppConfig.xml;

~~sudo -u postgres grep "$NewStoreIP" /apps/cmplus/postgre8.3.6/pgsql/data/pg_hba.conf;

~~#For postgres 10
sudo -u postgres grep "$NewStoreIP" /apps/cmplus/postgres-db/pgsql/data/pg_hba.conf;



-------------------Psql 10 JDBC----------------
apphome='/apps/cmplus/tomcat-app/webapps'
rpthome='/apps/cmplus/tomcat-report/webapps'
rm -f "$apphome/CMPlusStockUpdate/WEB-INF/lib/postgresql-8.3-607.jdbc4.jar"
rm -f "$apphome/CMPlus/WEB-INF/lib/postgresql-8.3-607.jdbc4.jar"
rm -f "$rpthome/CMPlus_Reports/WEB-INF/lib/postgresql-8.3-607.jdbc4.jar"

#Create hard links to the jdbc files present in the tomcat installation folder.
appjdbc="$(find /apps/cmplus/tomcat-app/lib/ -type f -name "postgresql*")"
reportjdbc="$(find /apps/cmplus/tomcat-report/lib/ -type f -name "postgresql*")"
sudo -i -u tomcat ln -f "$appjdbc" "$apphome/CMPlusStockUpdate/WEB-INF/lib/postgresql-jdbc.jar"
sudo -i -u tomcat ln -f "$appjdbc" "$apphome/CMPlus/WEB-INF/lib/postgresql-jdbc.jar"
sudo -i -u tomcat ln -f "$reportjdbc" "$rpthome/CMPlus_Reports/WEB-INF/lib/postgresql-jdbc.jar"

#Validating the link files.
#Below command should have 2 outputs. #Below command should have 1 output.
find -L /apps/cmplus/tomcat-*/webapps/ -inum "$(ls -i /apps/cmplus/tomcat-app/lib/postgresql-42.2.5.jre6.jar | awk '{print $1}')" -ls
find -L /apps/cmplus/tomcat-*/webapps/ -inum "$(ls -i /apps/cmplus/tomcat-report/lib/postgresql-42.2.5.jre6.jar | awk '{print $1}')" -ls


sudo -i -u tomcat sed -i 's#cmplus_db/cmplus#cmplus_db#g' "$apphome/CMPlus/WEB-INF/classes/resource/postgreconfig.properties"
sudo -i -u tomcat sed -i 's#cmplus_db/cmplus#cmplus_db#g' "$apphome/CMPlus/WEB-INF/classes/resource/inbounddbconfig.properties"
sudo -i -u tomcat sed -i 's#cmplus_db/cmplus#cmplus_db#g' "$apphome/CMPlusStockUpdate/WEB-INF/classes/resources/applicationContext-jdbc.properties"

--------------------------------HHT cab---------------------------------------------------------------------

sudo rpm -U http://sysman.asia.carrefour.com/rpm/cmplus-tomcat-app-HHT/host/$(hostname)/build 

------------NEW server---- Dump DB setup to a SQL file. ----------------


select pg_reload_conf();

sudo -i -u postgres

pg_dumpall -h "$RefStoreIP" -U cmplus -cs > /tmp/db_setup.sql

~~pg_dumpall -h "10.136.176.1" -U cmplus -cs > /tmp/db_setup.sql
psql -U postgres -f /tmp/db_setup.sql


psql -U cmplus -d cmplus_db -A -t -c "Select 'truncate table '||tablename|| ' cascade;' from pg_tables where schemaname='cmplus';" > /tmp/tuncdb.sql
psql -U cmplus -d cmplus_db -f /tmp/tuncdb.sql


ps -ef |grep postgres
sudo service postgresql restart
ps -ef |grep postgres



----sudo -i -u postgres
psql -U cmplus -d cmplus_db -A -t -c "Select 'select setval(''cmplus.'||sequence_name||''',1);' from information_schema.sequences where sequence_name not like 'sl%' order by sequence_name;" > /tmp/setval.sql
psql -U cmplus -d cmplus_db -f /tmp/setval.sql 


sudo service slony stop

sh /util/recreate_slony_cluster.sh "new server ip"
~~sh /util/recreate_slony_cluster.sh $NewStoreIP


psql -U cmplus -d cmplus_db -A -t -c "Select 'truncate table '||tablename|| ' cascade;' from pg_tables where schemaname='cmplus';" > /tmp/tuncdb.sql
psql -U cmplus -d cmplus_rpt -A -t -c "Select 'truncate table '||tablename|| ' cascade;' from pg_tables where schemaname='cmplus';" > /tmp/tuncrpt.sql

psql -U cmplus -d cmplus_db -f /tmp/tuncdb.sql
psql -U cmplus -d cmplus_rpt -f /tmp/tuncrpt.sql 

#!!!更改scheme里面的trunc_tab参数，直接run !!!
psql -U cmplus -d cmplus_db -f trunctab.sql

sed -i 's/018/08V/g module_store_host.csv 
sed -i 's/018/08V/g portable_printer.csv
sed -i 's/018/08V/g qrtz_job_details.csv
sed -i 's/018/08V/g str_busns_dt.csv
vi str.csv

sudo service postgresql restart

psql -U cmplus -d cmplus_db;

truncate table host cascade;
truncate table job_templt cascade;
truncate table grp cascade;
truncate table entitlement cascade;
truncate table child_entitlement cascade;
truncate table entitlement_grp cascade;
truncate table child_entitlement_acs cascade;
truncate table printer cascade;
truncate table portable_printer cascade;
truncate table eod_monitor_list cascade;
truncate table qrtz_job_history;

-----Populate Base Tables.--------

COPY host From'/tmp/host.csv' WITH DELIMITER ',' NULL AS '' ;
COPY module_store_host From '/tmp/module_store_host.csv' WITH DELIMITER ',' NULL AS '';
COPY job_templt From '/tmp/job_templt.csv' WITH DELIMITER ',' NULL AS '' ;
Copy grp From '/tmp/grp.csv' WITH DELIMITER AS ',' NULL AS '';
Copy entitlement From '/tmp/entitlement.csv' WITH DELIMITER AS ',' NULL AS '';
Copy child_entitlement From '/tmp/child_entitlement.csv' WITH DELIMITER AS ',' NULL AS '';
Copy entitlement_grp From '/tmp/entitlement_grp.csv' WITH DELIMITER AS ',' NULL AS '';
Copy child_entitlement_acs From '/tmp/child_entitlement_acs.csv' WITH DELIMITER AS ',' NULL AS '';
Copy printer From '/tmp/printer.csv' WITH DELIMITER AS ',' NULL AS '';
Copy portable_printer From '/tmp/portable_printer.csv' WITH DELIMITER AS ',' NULL AS '';
Copy eod_monitor_list From '/tmp/eod_monitor_list.csv' WITH DELIMITER AS ',' NULL AS '';
select setup_seq_user();

sudo -i -u tomcat /util/stoptc.sh
sudo -i -u tomcat /util/stopreport.sh

Copy qrtz_job_details From '/tmp/qrtz_job_details.csv' WITH DELIMITER AS ',' NULL AS '';

------------------Get the host.csv file from jira ticket.  then use excel to generate SQL-------TW non-EDC---------------------
use below excel formulae to create updat SQL. =CONCATENATE("update host set host_name='",B1,"' , user_name='",C1,"', pasword='",D1,"', os_type='",E1,"' where host_id='",A1,"';") 

select * from host where host_id in (1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,51,52,53,54,9998,9999);

update host set host_name='10.140.247.219' where host_id=51;
update host set host_name='10.142.121.1' where host_id=52;
update host set host_name='10.142.121.1' where host_id=53;
update host set host_name='10.142.112.5' where host_id=54;
update host set host_name='10.142.112.5' where host_id=9998;

update host set host_name='10.140.242.166',user_name='ssftp' ,pasword='twftp' ,os_type='L' where host_id=9998;


select * from host where host_id=9999;
 host_id | host_name | user_name |        pasword         | os_type
---------+-----------+-----------+------------------------+---------
    9999 | 127.0.0.1 | tomcat    | pr0dtwj@zzt0mc@t032012 | L

 Note: For TW non-EDC servers, IP against host_id 54 and host_id 9998 should be same.

ie. If IP against host_id 54 is updated, update IP against host_id 9998 also. 

~~For EDC servers use below configuration:
cmplus_db=# select * from host where host_id=9998;
~~host_id | host_name | user_name | pasword | os_type
---+ ---------------+---------+--------+---------
9998 | 10.244.100.62 | ssftp | ssftp | L
(1 row)

cat host_08U.csv |  sed 's/(.*)//'  | gawk 'BEGIN{FS=","} {print "update host set host_name='\''"$2"'\'',", "user_name='\''"$3"'\'',pasword='\''"$4"'\'',os_type='\''"$5"'\'' where host_id='\''"$1"'\'';" }'

------------------update .netrc file.---------------------------------------------------------------
sudo -i -u tomcat

f_SftpUser=`/usr/local/pgsql/bin/psql -d cmplus_db -U cmplus -t -A -c "select user_name from cmplus.host where host_id=9998;"`;
f_SftpPass=`/usr/local/pgsql/bin/psql -d cmplus_db -U cmplus -t -A -c "select pasword from cmplus.host where host_id=9998;"`;
f_SftpHost=`/usr/local/pgsql/bin/psql -d cmplus_db -U cmplus -t -A -c "select host_name from cmplus.host where host_id=9998;"`;

#Check .netrc file
grep "${f_SftpHost} login ${f_SftpUser}" ~/.netrc

#Add details to .netrc file.
[ -f ~/.netrc ] || install -m 0600 /dev/null ~/.netrc;
echo "machine ${f_SftpHost} login ${f_SftpUser} password ${f_SftpPass}" > ~/.netrc;

#To check connectivity.
sshpass -p "${f_SftpPass}" sftp -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null "${f_SftpUser}@${f_SftpHost}";


------------------- Initial Full load------------------------------------
psql -U cmplus -d cmplus_db;
select trunc_tab(0);
select trunc_tab(1);
select trunc_tab(2);
select trunc_tab(3);
select trunc_tab(4);
select trunc_tab(5);
select trunc_tab(6);
select trunc_tab(7);
select init_qrtz_locks();
Select disable_enable_trigger_activitylog(0);
truncate table ref_cd cascade;
truncate table ref_type cascade;
truncate table ref_sub_cd cascade;

Copy ref_type From '/tmp/ref_type_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_cd From '/tmp/ref_cd_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_sub_cd From '/tmp/ref_sub_cd_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
COPY meta_data_lookup From '/tmp/meta_data_lookup.csv' WITH DELIMITER ',' NULL AS '';
Copy str From '/tmp/str.csv' WITH DELIMITER AS ',' NULL AS '';
Copy div From '/tmp/div.csv' WITH DELIMITER AS ',' NULL AS '';
Copy dept From '/tmp/dept.csv' WITH DELIMITER AS ',' NULL AS '';
Copy usr From '/tmp/usr.csv' WITH DELIMITER AS ',' NULL AS '';
Copy str_busns_dt From '/tmp/str_busns_dt.csv' WITH DELIMITER AS ',' NULL AS '';

update str_busns_dt set last_busns_dt = (current_date-1), curr_busns_dt = current_date, next_busns_dt = (current_date+1), mandala_dt=current_date; 
Copy usr_grp_dept from '/tmp/usr_grp_dept.csv' WITH DELIMITER AS ',' NULL AS '';



--------  Truncate all tables to clear watermark-----------
sudo -i -u tomcat /util/stoptc.sh;
sudo -i -u tomcat /util/stopreport.sh;
sudo service activemq stop;
sudo service slony stop;
sudo service postgresql stop;

sudo service postgresql start;
sudo service activemq start;
sudo -i -u tomcat /util/starttc.sh;
sudo -i -u tomcat /util/startreport.sh;





------------!!!-----IMPORTANT: login web page first  and change password------!!!------------
IMPORTANT: login web page first or have to redo 5.4.8

psql -U cmplus -d cmplus_db;
select trunc_tab(0);
select trunc_tab(1);
select trunc_tab(2);
select trunc_tab(3);
select trunc_tab(4);
select trunc_tab(5);
select trunc_tab(6);
select trunc_tab(7);
select init_qrtz_locks();
Select disable_enable_trigger_activitylog(0);

-----------------------------Add Reference Codes---------------------
truncate table ref_cd cascade;
truncate table ref_type cascade;
truncate table ref_sub_cd cascade;
Copy ref_type From '/tmp/ref_type_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_cd From '/tmp/ref_cd_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_sub_cd From '/tmp/ref_sub_cd_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';

drop table cmplus.ref_cd_import_backup;
drop table cmplus.ref_sub_cd_import_backup;

select * into cmplus.ref_cd_import_backup from cmplus.ref_cd;
select * into cmplus.ref_sub_cd_import_backup from cmplus.ref_sub_cd;
truncate table cmplus.ref_cd_import_backup;
truncate table cmplus.ref_sub_cd_import_backup;

COPY cmplus.ref_cd_import_backup FROM '/tmp/ref_cd.csv' WITH DELIMITER ',' NULL AS '' ;
COPY cmplus.ref_sub_cd_import_backup FROM '/tmp/ref_sub_cd.csv' WITH DELIMITER ',' NULL AS '' ;

UPDATE ref_cd cur SET ref_desc_en=ref.ref_desc_en, ref_desc_lcl=ref.ref_desc_lcl, ref_short_desc=ref.ref_short_desc,parent_ref_id=ref.parent_ref_id, src_appl_flag=ref.src_appl_flag, actv_flag=ref.actv_flag,comnt=ref.comnt,cretd_usr=ref.cretd_usr,cretd_timstm=ref.cretd_timstm, last_modfd_usr='UST_INIT_backup',last_modfd_timstm=ref.last_modfd_timstm,versn=ref.versn
FROM ref_cd_import_backup ref WHERE cur.ref_id=ref.ref_id and cur.ref_type_id=ref.ref_type_id and cur.ref_cd=ref.ref_cd;

UPDATE ref_sub_cd cur SET start_dt=ref.start_dt, end_dt=ref.end_dt, ref_sub_cd_desc_en=ref.ref_sub_cd_desc_en, ref_sub_cd_desc_lcl=ref.ref_sub_cd_desc_lcl, ref_sub_cd_short_desc=ref.ref_sub_cd_short_desc, data_type=ref.data_type, alpha_numrc_val=ref.alpha_numrc_val, numrc_val=ref.numrc_val, dt_val=ref.dt_val, tm_val=ref.tm_val, cretd_usr=ref.cretd_usr, cretd_timstm=ref.cretd_timstm, last_modfd_usr='UST_INIT_backup', last_modfd_timstm=ref.last_modfd_timstm, versn=ref.versn
FROM ref_sub_cd_import_backup ref WHERE cur.ref_sub_cd_id=ref.ref_sub_cd_id and cur.ref_id=ref.ref_id and cur.ref_sub_cd=ref.ref_sub_cd;

copy str_busns_dt From '/tmp/str_busns_dt.csv' WITH DELIMITER AS ',' NULL AS '';

select * from str_busns_dt;

update str_busns_dt set last_busns_dt = (current_date-1), curr_busns_dt = current_date, next_busns_dt = (current_date+1), mandala_dt = current_date;
truncate table meta_data_lookup cascade;
COPY meta_data_lookup From '/tmp/meta_data_lookup.csv' WITH DELIMITER ',' NULL AS '' ;
truncate table str cascade;


---------------5.7----CM------Full load run x_job MDPlus inbound for the first time.----------------------
cd tmp
mv  *TBDD.ful *TBDH.ful  *MS.ful *SO.ful /apps/cmplus/interface/mdplus/in/

--------------------------------Create the user for GUI.-------------------
psql -U cmplus -d cmplus_db

truncate table usr cascade;
select setval( 'usr_id', 0, true );
select user_upload('');
select create_ait_user();

select * from usr;
truncate table shelf_tag_dept_parm;
copy shelf_tag_dept_parm From '/tmp/shelf_tag_dept_parm.csv' WITH DELIMITER AS ',' NULL AS '';

#Verify business date:
SELECT * from str_busns_dt ;

#Run MDPlusInbound job with remaining full load files. 
mv *.ful /apps/cmplus/interface/mdplus/in/

#proceed to do remaining 15 ful  => XXX_EOD_1-G1-1.MDPlus_Inbound

#!!!and send mail to add rundeck && centron!!!!

-------------------Correct the Batch ID sequences ------------------------------------------------------------

select max(batch_job_id)+1 from qrtz_job_details;
XXXX

--select setval( 'batch_job_id', XXX, true );
select setval( 'batch_job_id', 201, true );

-----------Add new store to Dashboard ----------------------------------
psql -U cmplus -d cmplus_db -f AddNewStoreToDashboard.txt

DROP VIEW cmplus.tools_str_eod_status;
CREATE VIEW cmplus.tools_str_eod_status AS SELECT a.str_cd, a.eod_seq, a.job_group, a.job_name, b.status, to_char(b.job_start_dt::timestamp with time zone, 'YYYY-MM-DD'::text)
AS job_start_dt, to_char(b.job_finish_dt::timestamp with time zone, 'YYYY-MM-DD'::text)
AS job_finish_dt, to_char(b.job_start_timstm, 'YYYY-MM-DD HH24:MI:SS'::text)
AS job_start_timstm, to_char(b.job_finish_timstm, 'YYYY-MM-DD HH24:MI:SS'::text)
AS job_finish_timstm, (b.job_finish_timstm - b.job_start_timstm)
AS job_duration, b.message, a.job_type
FROM ( SELECT str.str_cd, eod_monitor_list.eod_seq, qrtz_job_details.job_type, eod_monitor_list.job_group, eod_monitor_list.job_name
FROM cmplus.str JOIN cmplus.eod_monitor_list ON 1 = 1
LEFT JOIN cmplus.qrtz_job_details ON eod_monitor_list.job_group = qrtz_job_details.job_group ) a
LEFT JOIN ( SELECT job_group, job_name, job_start_dt, job_start_timstm, job_finish_dt, job_finish_timstm, status, message, job_business_date
FROM cmplus.qrtz_job_history WHERE job_start_timstm > to_timestamp(('now'::text::date - 1) || ' 15:00:00'::text, 'YYYY-MM-DD HH24:MI:SS'::text)
AND job_business_date >= ('now'::text::date - 1)
AND job_business_date <= 'now'::text::date and job_group not like 'COD_%' union all select job_group, job_name, job_start_dt, job_start_timstm, job_finish_dt, job_finish_timstm, status, message, job_business_date
from cmplus.qrtz_job_history
where (job_group,job_name,job_start_timstm) in
(SELECT job_group, job_name, max(job_start_timstm) as job_start_timstm FROM cmplus.qrtz_job_history
WHERE job_start_timstm > to_timestamp(('now'::text::date - 1) || ' 15:00:00'::text, 'YYYY-MM-DD HH24:MI:SS'::text)
AND job_business_date >= ('now'::text::date - 1)
AND job_business_date <= 'now'::text::date and job_group like 'COD_%' group by job_group,job_name) ) b ON b.job_name::text = ((a.str_cd::text || '-'::text) || a.job_name::text)
AND b.job_group::text = a.job_group::text
ORDER BY a.str_cd, a.eod_seq , b.job_start_timstm DESC;
ALTER TABLE cmplus.tools_str_eod_status OWNER TO cmplus;
---------------------------------------------------------------------------------------------------------


--------------------5.8.3.a User creation for TW stores.-----------

    Get the user.csv file from the ticket.
    Following 3 queries only for Taiwan stores only!!

--Only for TW

truncate table usr cascade; 
select setval( 'usr_id', 0, true ); 
#select user_modify_upload('/tmp/[XXX-USERstore2019XXXX].csv','');  台湾csv需要改 utf-8
select user_modify_upload('/tmp/08V-USER20190906.csv',''); 

#--Step 1 execute this query -- Only for Taiwan
INSERT INTO cmplus.usr ( str_id, usr_cd,empe_nbr,usr_nm_en,pw,actv_flag,cretd_usr,versn,lang_id) VALUES
(2,'AIT_support','100','AIT_support','879cd6da94c9cca540ee21f3ef216e13','Y','CmplusAdmin', 1, cmplus.get_ref_id('C023','en')) returning usr_id;

XXX
113

#-- Step 2 Get the user id XXX from first query and execute the second query with that value
INSERT INTO cmplus.usr_grp_dept (usr_id,grp_id,dept_id,printer_id,cretd_usr,versn) SELECT 113, g.grp_id,d.dept_id, 1, 'CmplusAdmin',1 from cmplus.dept d, cmplus.grp g;

--SELECT <usr_id XXX from step1>, g.grp_id,d. dept_id, 1, 'CmplusAdmin',1 from cmplus.dept d, cmplus.grp g;


---------------------5.8.3.b User creation for CN stores.---------------------

#User creation for CN stores.

#-- Step 1 execute this query -- Only for China -- UST_support Account
INSERT INTO cmplus.usr ( str_id, usr_cd,empe_nbr,usr_nm_en,pw,actv_flag,cretd_usr,versn,lang_id) VALUES (2,'AIT_support','100','AIT_support','879cd6da94c9cca540ee21f3ef216e13','Y','CmplusAdmin', 1, cmplus.get_ref_id('C023','en')) returning usr_id;

Change [X] for last result
#-- Step 2 Get the user id from first query and execute the second query with that value
INSERT INTO cmplus.usr_grp_dept (usr_id,grp_id,dept_id,printer_id,cretd_usr,versn)
SELECT [X], g.grp_id,d. dept_id, 1, 'CmplusAdmin',1 from cmplus.dept d, cmplus.grp g;
--SELECT <usr_id from step 1>, g.grp_id,d. dept_id, 1, 'CmplusAdmin',1 from cmplus.dept d, cmplus.grp g;

-------------------CMPLUS User password reset----------------------------------------------------------------------------
psql -U cmplus -d cmplus_db -c """update usr set pw = '12d3aecbb7a38f5df483c172c34c28a',last_modfd_timstm=current_timestamp where usr_cd = 'AIT_support' and pw != '12d3aecbb7a38f5df483c172c34c28a'"""




--------------------验证参数表---------------------------
--should be 1 row
select * from ref_cd where ref_type_id = 18 and ref_cd ='D';
select * from ref_type where tbl_nbr='C242';
select * from ref_cd where ref_type_id in (select ref_type_id from ref_type where tbl_nbr='C242') and ref_cd='1';
select * from ref_sub_cd where ref_id in (select ref_id from ref_cd where ref_type_id in (select ref_type_id from ref_type where tbl_nbr='C242') 
and ref_cd='1') and ref_sub_cd='TBDCHR1';
select * from ref_cd where ref_type_id in (select ref_type_id from ref_type where tbl_nbr='C242') and ref_cd='2';
select * from ref_sub_cd where ref_id in (select ref_id from ref_cd where ref_type_id in (select ref_type_id from ref_type where tbl_nbr='C242') 
and ref_cd='2') and ref_sub_cd='TBDCHR1';

--should be 28 rows
select count(*) from ref_sub_cd where ref_sub_cd in ('TBDCHR1','TBDCHR2') and ref_id in (196,197,198,199,200,201,202,203,204,205,206,207,208,209,210,211,212,213,214);

--create table ref_cd_addl_C122 from ref_cd
select * into cmplus.ref_cd_addl_C122 from cmplus.ref_cd;
truncate table cmplus.ref_cd_addl_C122;
COPY ref_cd_addl_C122 FROM '/tmp/ref_cd_addl_C122.csv' WITH DELIMITER ',' NULL AS '' ;

--should be 30 rows
select * from ref_cd_addl_C122 ;
select count(*) from cmplus.ref_cd where ref_type_id = 122 and cretd_usr like 'Init_Data_Setup%';

--should be 21 rows
SELECT * from cmplus.ref_cd WHERE ref_type_id = (SELECT ref_type_id FROM cmplus.ref_type WHERE tbl_nbr = 'C103') ORDER BY ref_cd ASC;

--should be 8 rows
SELECT * from cmplus.ref_cd WHERE ref_type_id = (SELECT ref_type_id FROM cmplus.ref_type WHERE tbl_nbr = 'C105') ORDER BY ref_cd ASC;

--should be 7 rows
select * from ref_cd where ref_type_id =22;



COPY qrtz_cron_triggers to '/tmp/qrtz_cron_triggers.csv' WITH DELIMITER ',' NULL AS '' ;

从REF store拷贝各个JOB的排程时间到新店，作smoke test。
-ESXI、iLo和Putty 能否正常连接访问
-hostname和/etc/hosts 文件是否配置正确
-服务器系统时间是否正常
-P4 web UI 能否访问
-P4 收货、退回、订货等功能是否正常访问
-P4 能否正常导出报表
-P4营业日是否正确
-P4 job 是否都能正常运行
-Activmq的页面等否正常访问
-CUPS能否正常访问，如果有配置打印机需要尝试打印测试页面
-HHT能否登陆访问