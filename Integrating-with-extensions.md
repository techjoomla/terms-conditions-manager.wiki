## Install the T & C manager component on your site
### Manage T & C & Versions
To use T & C manager for specific extension by creating unique T & C from T & C Manager. When you create the T & C then you need to add unique 'version and client' for that T & C. Client field contains the access page URL. Once the stored client URL matches with site URL then T & C page will be displayed for accepting the T & C.
All T & C's get stored in #__tc_content database table. T & c manager developers can use the following code to save the T & C's.
### Array object fileds for creating T & C
```
id, version, client, content[body], start_date, global, groups, is_blacklist, enforce_delay,created_on, modified_on
```
### Check if the user has accepted latest version of T & C.

### To show the latest version of T & C.

### Set Acceptance

