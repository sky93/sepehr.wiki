> [Config](https://github.com/Becca4Eva/Aria-Leecher/wiki/Config) > [Leech](https://github.com/Becca4Eva/Aria-Leecher/wiki/Leech-Config)

## Leech Configuration (`/config/leech.php`)

You can change the major Aria Leech configs here.

### save_to

_Save directory_

 Where the downloaded files are stored (`/public/SAVE_TO`). Do not add slashes (/) before or after directory name.

***
### GA

_Google Analytics_

Add your Google Analytics tracking ID here
***
### trusted_ip

_Trusted IPs_

The app won't Show Google-Recapthca for these rage of IPs. (Captcha White-list)
Unlimited IP range is supported. You can trust one specific IP too.

Example:

```
'trusted_ip' => array(
        '172.15-31.0-255.0-255', // 256 contiguous class C network
        '169.254.0-255.0-255',   // Link-local address also referred to as Automatic Private IP Addressing
        '192.168.0-255.0-255',   // 16 contiguous class B network
        //'0-255.0-255.0-255.0-255',   // Add as much as you want!
    ),
```
***
### keep

_Keep Files_

Let Users keep their own files so server won't delete them.

-Options:

`'all'` : all users with any role can keep a files.

`'admin'` : Only administrators are able to keep a file.
