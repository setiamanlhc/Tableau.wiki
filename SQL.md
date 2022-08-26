# Get User permission against Project

```sql
select p.*,u.site_id, u.system_user_id,u.login_at, pr.name as "Project Name"
, su.name as "User Name", s.name as "Site Name"
, c.name as "Capability Name"
from next_gen_permissions p, users u, projects pr, 
system_users su, sites s, capabilities c

where authorizable_type='Project'
and grantee_type = 'User'
and p.grantee_id = u.id
and p.authorizable_id = pr.id
and u.system_user_id = su.id
and p.capability_id = c.id
and u.site_id = s.id

union all

select p.*,u.site_id, u.system_user_id,u.login_at, pr.name as "Project Name"
, su.name as "User Name", s.name as "Site Name"
, c.name as "Capability Name"
from next_gen_permissions p, users u, projects pr, 
system_users su, sites s, capabilities c, group_users gu

where p.authorizable_type='Project'
and p.grantee_type = 'Group'
and p.grantee_id = gu.group_id
and gu.user_id = u.id
and p.authorizable_id = pr.id
and u.system_user_id = su.id
and p.capability_id = c.id
and u.site_id = s.id
and pr.name <> 'Default'
and p.capability_id in (34, 19, 20, 1, 2 )

```
