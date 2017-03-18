## Install the T & C manager component on your site
### Manage T & C & Versions
To use T & C manager for specific extension by creating unique T & C from T & C Manager. When you create the T & C then you need to add unique 'version and client' for that T & C. Client field contains the component name [Ex. com_tjlms,com_subusers]. 
All T & C's get stored in #__tc_content database table. T & C manager developers can use the following fields to save the T & C's.
### Array object fileds for creating T & C.
```
tc_id, version, client, URL_pattern[view,option,params], content[body], start_date, global, groups, is_blacklist, enforce_delay,created_on, modified_on
```
URL_pattern [view,option,params] is add more field for adding view,option,params values of URL. These fields are stored in #__tc_pattern table. Below is the entry fields of #__tc_pattern table.
```
tc_id, client, option, view, params.
```

### Check if the user has accepted latest version of T & C.
Based on T & C version, client and start date the user will accept the latest T & C. If the user has not accepted latest T & C then he can't get the access to pages.

### To show the latest version of T & C.
Once the stored T & C start date will match the current date then that latest T & C will apply for users.[Ex. start date: 15/04/2017 == current date: 15/04/2017 ] 

### Set Acceptance
After accepting T & C that accepted user's entry will add in #__tc_users table in the database. Below is the entry fields for storing in Database.
```
user_id, tc_id, client, accepted_date, params.
```

