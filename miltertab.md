**Postfix 3.2** introduces a client lookup table for milters configuration. Each result must return a set of configurations, or the single key 'DISABLED' if no milter applies. If the lookup return no results, then the default Postfix milter configuration can applies.

# Config
A special list of milter is proposed. In `config.php` a list of networks or ips could be configured with the key
`'milter'        => TRUE`
If this happens, then the key `'name'` refers to the DB name for the list. Each milter list must have a new mysql DB, configured as shown in _doc/miltermap/db.sql_. By default, we provide two DB:
- miltertab: a milter list of networks
- milteriptab: a milter list of ips

You can create new DBs like these. The table providing listing feature must always named `ips` for ips list, or `net` for networks list.

The table `milt` associates each milter to the listed clients. You never must change this table.
The table `config` associates a short milter `name` to his configuration.
By default we provide an example with milter DKIM and DMARC with the default configuration for OpenDKIM and OpenDMARC. You can modify these values as desired.
A special value 'DISABLE ALL' refers to the config 'DISABLED'. This association must be kept. If you configure in the list a client (network or ip) with the 'DISABLE ALL' milter, then all milters are DISABLED for this client. You can set multiple milter name for a single client, but if you select also the 'DISABLE ALL' milter, then only this configuration will be set. This is required by Postfix, see at [documentation](http://www.postfix.org/MILTER_README.html#per-client).

## Network client and intersection
While usual networks in a list can't overlap to avoid confusion when used with applications like RBLDNSD, with milter list you can create intersecting networks. You must first create a smaller network, then the including larger networks to allow this mechanism.
The milter results will be the union of milters for each network where the client IP lives. The Postfix query must grant that only 'DISABLED' returns, if a resulting network contains it. See at the example in _miltertab_ lookup table file.

## Fast setup
If you agree with default configuration, then 

 