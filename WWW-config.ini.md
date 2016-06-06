Basic header crap.
<pre>
[last_edit]
lastedit = 10-Feb-2014
</pre>

Settings to where the tools folder is, the path for the smarty libs, where WiFiDB is isntalled, its URL and ports.
<pre>
[General Settings]
wifidb_tools         = /opt/wifidb/tools/
wifidb_install       = /var/www/wifidb/
smarty_path          = /var/www/wifidb/smarty/libs/
timezn               = UTC
root                 = wifidb
hosturl              = http://URL_FOR_WIFIDB_WWW_SERVER
dim                  = DIRECTORY_SEPARATOR
timetilldead         = 2
admin_email          = admin@emaildomain.com
config_fails         = 3
wifidb_from          = from_email@emaildomain.com
wifidb_from_pass     = from_email_pass
wifidb_smtp          = smtp.server.com
email_validation     = 1
wifidb_email_updates = 0
GeoNamesLoopGiveUp   = 5000
reserved_users       = WiFiDB::wifidb:Recovery:root:system
timeout        = 31536000
#;(86400 [seconds in a day] * 365 [days in a year])
</pre>

Daemon Information for Apache side.
<pre>
[daemon_info]
daemon         = 1
log_level      = 0
log_interval   = 0
apache_user    = www-data
apache_group   = www-data
pid_file_loc   = /var/run/wifidb/

</pre>

Default Theme information
<pre>
[themes]
default_theme    = vistumbler
default_refresh  = 15
default_timezone = 0
default_dst      = 0


</pre>

Console Viewer, note used anymore, but might come back.
<pre>
[console_viewer]
console_refresh = 15
console_scroll  = 1
console_last5   = 1
console_lines   = 10
console_log     = /var/log/wifidbd


</pre>

Debug infomation
<pre>
[debug]
bypass_check   = 0
rebuild        = 0
debug          = 0
bench          = 0


</pre>

SQL DB Login Information
<pre>
[sql]
srvc           = mysql
sql_host       = SQL_Server_IP
db_user        = User
db_pwd         = Password
collate        = utf8_bin
engine         = innodb
db             = wifi

</pre>

SQL Table Schema information
<pre>
[tables]
settings_tb       = settings
users_t           = user_imports
pointers_table    = wifi_pointers
signals_table     = wifi_signals
gps_table         = wifi_gps
user_logins_table = user_info
DB_stats          = DB_stats
validate_table    = user_validate
share_cache       = share_waypoints
files             = files
files_tmp         = files_tmp
annunc            = annunc
annunc_comm       = annunc_comm
gps_ext           = _GPS
sep               = -


</pre>

Export paths and some file information
<pre>
[export_info]
open_loc       = http://vistumbler.sourceforge.net/images/program-images/open.png
WEP_loc        = http://vistumbler.sourceforge.net/images/program-images/secure-wep.png
WPA_loc        = http://vistumbler.sourceforge.net/images/program-images/secure.png
KML_SOURCE_URL = http://www.opengis.net/kml/2.2
kml_out        = out/kml/
vs1_out        = out/vs1/
daemon_out     = out/daemon/
gpx_out        = out/gpx/
csv_out        = out/csv/


</pre>

Header and Footer meta data.
<pre>
[header_footer_info]
ads            = <!-- put the code for your ads in here www.google.com/adsense-->
header         = <meta name="description" content="A Wireless Database based off of scans from Vistumbler." /><meta name="keywords" content="WiFiDB linux windows vistumbler Wireless database DB php mysql" />
tracker        = <!-- put the code for the url tracker that you use here (ie - www.google.com/analytics )-->
</pre>