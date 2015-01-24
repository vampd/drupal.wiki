## Install
The Drupal user:password on install is by default: `admin:admin`, while the mysql db user:pass is `drupal:drupal` this can be overridden in 2 ways: 
1. In your site json: 
```
"[site_name]": {
  "drupal_user": {
    "db_user": "drupal",
    "db_password": "drupal",
    "admin_user": "admin",
    "admin_password": "admin"
  }
}
```
The defaul attributes look like so:
```
  default[:drupal][:sites][site_name][:drupal_user][:id] = site_name
  default[:drupal][:sites][site_name][:drupal_user][:db_user] = 'drupal'
  default[:drupal][:sites][site_name][:drupal_user][:db_password] = 'drupal'
  default[:drupal][:sites][site_name][:drupal_user][:admin_user] = 'admin'
  default[:drupal][:sites][site_name][:drupal_user][:admin_pass] = 'admin'
  default[:drupal][:sites][site_name][:drupal_user][:update_password] = false
```
 
1. You can also update the drupal and db user:pass using databags.

## Update
On updating of a site, it is helpful to update the db users password so you don't have to keep typing a live password. This is obviously not ideal for production sites, so it is a toggleable feature. In your site json: 

```
"[site_name]": {
  "drupal_user": {
    "update_password": "true"
  }
}
```