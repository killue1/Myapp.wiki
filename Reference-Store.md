Reference Store Pre-step (Suresh Chandran - 2019-07-09)

08V


rpm -qa cmplus-util
rpm -q cmplus cmplus-tw

sudo -i -u postgres vi /apps/cmplus/postgre8.3.6/pgsql/data/pg_hba.conf
sudo -i -u postgres vi /apps/cmplus/postgres-db/pgsql/data/pg_hba.conf

host    all         all         X.X.X.X/32     trust
select pg_reload_conf();

-----REF store---------------folder extract--in the REF Store-------------------------------------
RefStoreCode="$(grep 'code=' /var/lib/cmplus-system-config/store.conf | cut -d= -f2)"
NewStoreCode=08V

echo $RefStoreCode 
echo $NewStoreCode

find -L /apps/cmplus/interface -xtype d -links 2 | grep -vE "[0-9]{4}" | sed "s/$RefStoreCode/$NewStoreCode/g"  >/tmp/folderS
find -L /apps/cmplus/po2intra/ -xtype d -links 2 >>/tmp/folderS
find -L /backup/ -xtype d -links 2 >>/tmp/folderS

cat /tmp/folderS
 

------REF store----------Create a tar file  in REF store----/CMPlusWAR.tar.gz WEB_ROOT.tar.gz---

sudo -i -u tomcat
ls -lrth /apps/cmplus/tomcat-app/webapps
cd /tmp/
war_folder=$(readlink /apps/cmplus/tomcat-app/webapps/CMPlus | rev | cut -d "/" -f 2- | rev);
echo $war_folder
#/apps/war_file/CMPlus-Patch/4.1.13/CMPlus-Patch-4.1.13


tar --show-omitted-dirs -czf /tmp/CMPlusWAR.tar.gz "$war_folder" && chmod 777 /tmp/CMPlusWAR.tar.gz


find /apps/cmplus/tomcat-app/webapps/ROOT -iname "*.jsp" -o -iname "*.txt" -o -iname "*.xml" -o -iname "*html" -o -iname "*.cab" | tar -czf /tmp/WEB_ROOT.tar.gz -T - ;
chmod 777 /tmp/WEB_ROOT.tar.gz;





-----REF store-------------------Dump base tables from reference store.---------------------------------

psql -d cmplus_db -U cmplus

COPY host TO '/tmp/host.csv' WITH DELIMITER ',' NULL AS '' ;
COPY module_store_host TO '/tmp/module_store_host.csv' WITH DELIMITER ',' NULL AS '' ;
COPY job_templt TO '/tmp/job_templt.csv' WITH DELIMITER ',' NULL AS '' ;
COPY str TO '/tmp/str.csv' WITH DELIMITER ',' NULL AS '' ;
COPY usr TO '/tmp/usr.csv' WITH DELIMITER ',' NULL AS '' ;
COPY usr_pw_hist TO '/tmp/usr_pw_hist.csv' WITH DELIMITER ',' NULL AS '' ;
COPY usr_grp_dept TO '/tmp/usr_grp_dept.csv' WITH DELIMITER ',' NULL AS '' ;
COPY (select a.* from ref_cd a where a.ref_type_id in (select b.ref_type_id from ref_type b where b.cretd_usr= 'Init_Data_Setup' and b.tbl_nbr like 'C%') ) TO '/tmp/ref_cd.csv' WITH DELIMITER ',' NULL AS '' ;
COPY ( select c.* from ref_cd a, ref_sub_cd c where a.ref_id= c.ref_id and a.ref_type_id in (select b.ref_type_id from ref_type b where b.cretd_usr= 'Init_Data_Setup' and b.tbl_nbr like 'C%') ) TO '/tmp/ref_sub_cd.csv' WITH DELIMITER ',' NULL AS '' ;
COPY ref_type TO '/tmp/ref_type.csv' WITH DELIMITER ',' NULL AS '' ;
COPY dept TO '/tmp/dept.csv' WITH DELIMITER ',' NULL AS '' ;
COPY div TO '/tmp/div.csv' WITH DELIMITER ',' NULL AS '' ;
COPY qrtz_job_details TO '/tmp/qrtz_job_details.csv' WITH DELIMITER ',' NULL AS '' ;
COPY str_busns_dt TO '/tmp/str_busns_dt.csv' WITH DELIMITER ',' NULL AS '' ;
COPY meta_data_lookup TO '/tmp/meta_data_lookup.csv' WITH DELIMITER ',' NULL AS '' ;
Copy grp TO '/tmp/grp.csv' WITH DELIMITER AS ',' NULL AS '';
Copy entitlement TO '/tmp/entitlement.csv' WITH DELIMITER AS ',' NULL AS '';
Copy child_entitlement TO '/tmp/child_entitlement.csv' WITH DELIMITER AS ',' NULL AS '';
Copy entitlement_grp TO '/tmp/entitlement_grp.csv' WITH DELIMITER AS ',' NULL AS '';

Copy child_entitlement_acs TO '/tmp/child_entitlement_acs.csv' WITH DELIMITER AS ',' NULL AS '';
Copy printer TO '/tmp/printer.csv' WITH DELIMITER AS ',' NULL AS '';
Copy portable_printer TO '/tmp/portable_printer.csv' WITH DELIMITER AS ',' NULL AS '';
Copy shelf_tag_dept_parm TO '/tmp/shelf_tag_dept_parm.csv' WITH DELIMITER AS ',' NULL AS '';
Copy eod_monitor_list TO '/tmp/eod_monitor_list.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_type TO '/tmp/ref_type_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_cd TO '/tmp/ref_cd_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
Copy ref_sub_cd TO '/tmp/ref_sub_cd_ref_ful.csv' WITH DELIMITER AS ',' NULL AS '';
COPY (select * from cmplus.ref_cd where ref_type_id = 122 and cretd_usr like 'Init_Data_Setup%') TO '/tmp/ref_cd_addl_C122.csv' WITH DELIMITER ',' NULL AS '';

COPY qrtz_cron_triggers to '/tmp/qrtz_cron_triggers.csv' WITH DELIMITER ',' NULL AS '' ;
exit
\q

NewStoreIP=10.132.216.87
echo $NewStoreIP
rsync -avhzP --stats /tmp/*  ait_l1@$NewStoreIP:/tmp/ 


------------------------------------------------------------------------------------------------------------------------
grep -l "$StoreCode" *.csv | sort
~~grep -l 018 *.csv | sort
------------------------------------------------------------------------------------------------------------------------
module_store_host.csv
portable_printer.csv
qrtz_job_details.csv
str_busns_dt.csv
str.csv
------------------------------------------------------------------------------------------------------------------------
change 047_REF to 08U_NEW
:%s/018/08V/g

sed -i 's/018/08V/g' module_store_host.csv 
sed -i 's/018/08V/g' portable_printer.csv
sed -i 's/018/08V/g' qrtz_job_details.csv
sed -i 's/018/08V/g' str_busns_dt.csv
vi str.csv


----------REF store---------------rsync----------------------------

rsync -avhzP --stats /tmp/*  ait_l1@10.140.242.161:/tmp/

rsync -avhzP --stats /tmp/CMPlusWAR.tar.gz ait_l1@10.140.242.161:/tmp/
rsync -avhzP --stats /tmp/WEB_ROOT.tar.gz ait_l1@10.140.242.161:/tmp/
rsync -avhzP --stats /tmp/*.csv  ait_l1@10.140.242.161:/tmp/
rsync -avhzP --stats /tmp/folderS  ait_l1@10.140.242.161:/tmp/


rsync -avhzP --stats /var/lib/cmplus-activemq-config/sysroot/apps/cmplus/apache-activemq/conf/activemq.xml  ait_l1@10.132.216.74:/tmp/


Sah9174y

inter-store SQL to all tw stores.

/sf trunc_tab
 -- PERFORM init_data_setup();





