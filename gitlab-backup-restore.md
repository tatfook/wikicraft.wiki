# gitlab backup and restore

- backup: https://docs.gitlab.com/omnibus/settings/backups.html
- restore: https://docs.gitlab.com/ce/raketasks/backup_restore.html#restore-for-omnibus-installations

## backup

backup过程除了application的数据之外，也要备份config&secret数据





## restore

### issue: restore repository, rake abort!




方法：

1. 删除projects表中，namespace_id不存在于namespaces表中的数据
2. 删除routes表中，source_type='Project'且source_id不存在于projects表中的数据
3. 删除routes表中，source_type='Namespace'且source_id不存在于namespaces表中的数据


于2017-09-05-10-14的操作记录

    select (select count(*) from projects) as n_pro, (select count(*) from routes where source_type='Project') as n_rou_pro, (select count(*) from namespaces) as n_name, (select count(*) from routes where source_type='Namespace') as n_rou_name, (select count(*) from routes) as n_rou;

      5739 |      5739 |   4755 |       4769 | 10508

projects表与routes表保持一致，routes多承载了14条多余的namespace数据


1) 删除projects表中，namespace_id不存在于namespaces表中的数据
2) 删除routes表中，source_type='Project'且source_id不存在于projects表中的数据

    select * from projects where namespace_id not in (select id from namespaces);

目前有7条数据，这些数据可以说是无用数据

将其从routes表和projects表一并删除

删除routes

    select * from routes where source_type='Project' and source_id in (select id from projects where namespace_id not in (select id from namespaces));

    -- 删除要谨慎
    delete from routes where source_type='Project' and source_id in (select id from projects where namespace_id not in (select id from namespaces));

删除projects

    select * from projects where namespace_id not in (select id from namespaces));

    -- 删除要谨慎
    delete from projects where namespace_id not in (select id from namespaces));

3) 删除routes表中，source_type='Namespace'且source_id不存在于namespaces表中的数据

    select * from routes where source_type='Namespace' and source_id not in (select id from namespaces);

有14条数据，可以说是无用数据

    -- 删除要谨慎
    delete from routes where source_type='Namespace' and source_id not in (select id from namespaces);


