# How to search without accented characters?

See Guewen Baconnier's answer:
http://help.openerp.com/question/1229/how-to-search-without-accented-characters/ 


You have some details about that in server/openerp/osv/expression.py.

Basically you'll need to:
- Install the PostgreSQL contrib unaccent.sql
- Launch your OpenERP server with the option --unaccent

## Install unaccent on Postgresql 9.1+
The unaccent contrib comes with Postgresql contribs. On Debian / Ubuntu, in order to have the contribs, you need to install postgresql-contrib:
```bash
sudo aptitude install postgresql-contrib
```
- You should use the new CREATE EXTENSION command to install *unaccent*:
```bash
psql <database> -U <postgres_role> -c "CREATE EXTENSION \"unaccent\"";
```
or
```bash
psql -d <database> -U <postgres_role>
```
```sql
CREATE EXTENSION "unaccent";
\q

```

## Install unaccent on Posgresql 9.0
The unaccent contrib comes with Postgresql contribs. On Debian / Ubuntu, in order to have the contribs, you need to install postgresql-contrib:
```bash
sudo aptitude install postgresql-contrib
```
The unaccent contrib has to be enabled on the database (below, <database> is the database where you want to enable the searches with accents, check the postgresql version in the path):
```bash
psql <database> -f /usr/share/postgresql/9.0/contrib/unaccent.sql
```

## Check if it works
You can check if unaccent is working doing:
```bash
psql <database> -c "select unaccent('hélène')";
```

It should display `helene`.


## Start the Odoo server
Start the server with the option --unaccent
```bash
python /path/to/openerp-server.py --unaccent
```
or
```bash
python /path/to/openerp-gevent.py --unaccent
```
Or add the option
`unaccent = True`
in the Odoo configuration file.