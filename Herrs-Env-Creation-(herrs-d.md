select * from cmexception
order by 1 desc

Access to the path '\\azr-shr-dsql01\C$\Program Files\Microsoft SQL Server\MSSQL13.MSSQLSERVER\MSSQL\JOBS\Herrs_Poc\FileIntegration\Users' is denied.

JOBS\Herrs_Poc\FileSync\ReceivedServerPath
select replace(vlconfigurationparameter, 'C$\Program Files\Microsoft SQL Server\MSSQL13.MSSQLSERVER\MSSQL\', '') from v_cmconfigurationparameter
where vlconfigurationparameter like '%\\azr-shr-dsql01%'

select * from v_cmconfigurationparameter
where vlconfigurationparameter like '%2243%'

update v_cmconfigurationparameter
set vlconfigurationparameter = 'HOST=herrs-d.mbiz20.net;PORT=2401'
where cdparameter = 'StreamParms'
and cdmodule = 'SyncEngine'


select * from v_cmConfigurationParameter where cdModule = 'SyncEngine' and cdParameter = 'Stream'

update v_cmconfigurationparameter
set vlconfigurationparameter = '3'
where cdparameter = 'Stream'
and cdmodule = 'SyncEngine'



update v_cmconfigurationparameter
set vlconfigurationparameter = replace(vlconfigurationparameter, 'C$\Program Files\Microsoft SQL Server\MSSQL13.MSSQLSERVER\MSSQL\', '')
where vlconfigurationparameter like '%\\azr-shr-dsql01%'

\\azr-shr-dsql01\JOBS



HTTPS :

-v -c dsn=Herrs_PocDev;uid=app_herrs;pwd=#rpt%RAH976#74ryx -x https{port=2401;identity=C:\Moblink_cert\cert2.crt;identity_password=yast69} -o "C:\inetpub\Herrs_Poc\Dev\MobilinkLogs\LogML.txt" -os 10000000 -w 50 -wu 30 -wm 250 -ct 10 -zs SQLANYm_Herrs_PocDev_2401




INSERT INTO slBank
VALUES ('DEFAULT', 'DEFAULT', 1, null, 0, 0, GETDATE())


INSERT INTO slBankAccount
VALUES ('DEFAULT', 1, null, 1, '', null, 0, 0, GETDATE(), 1)


insert into cmreason
values ('DEFAULT_CANCEL', 'Default', 3, 1, 'ACT', 'REASO', null, null, null, 1, 0, 0, getdate())