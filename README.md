Role Name
=========

Role install nginx + lighthouse

Role Variables
--------------

lighthouse_repo - Repository of lighthouse

lighthouse_dest - Place to unpack lighthouse

nginx_user - User for service nginx

clickhouse_host - Host of clickhouse

clickhouse_port - Port of clickhouse

lighthouse_port - default port for lighthouse service

root_dir - the same as lighthouse_dest

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: lighthouse
      roles:
         - lighthouse-role

License
-------

MIT

Author Information
------------------

Zhelonkin Dmitryy

For Education purpose:)
