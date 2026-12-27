# renew

Have certbot create website SSL certificates, and regularly renew those coming up for expiry.

This script takes your websites offline momentarily while certificates are being renewed, and uses an isolated webroot for renewal purposes. The advantage of this is that your website config in use most of the time can be specifically written for your website without making allowances for the files certbot may wish to create and serve during renewal.

This is particularly apparent when starting a new website, as `renew` can retrieve a certificate for a website that is not yet active. It can even maintain certificates for sites that need to be disabled except when renewing the certificate (useful for a getting an SSL certificate just for your mail server).

## Example usage

```
renew -e me@example.com -vvv
```

## Setup

Merge `usr/` to the root of your host machine. If it doesn't already exist, create `/var/www/html` for use as a temporary document root during renewal. If you prefer to use a different directory, pass it via `renew -w /my/custom/path`.

Assumes you have apache2 or nginx installed.

If not already so, arrange your virtualhosts in a structure like this (nginx example):

```
/etc/nginx/
    sites-available/
        www.example.com
        blog.example.com
    sites-enabled/
        www.example.com -> ../sites-available/www.example.com
        blog.example.com -> ../sites-available/blog.example.com
```

If there is a non-default suffix to the file names, you can specify it with `-x` parameter (e.g., `-x .vhost`). See the suffix defaults below.

Alternatively, repeat the above structure across multiple directories and pass the parent directory the -z option (e.g., `renew -z /var/www`):

```
/var/www/
    main-site/
        etc/
            nginx/
                sites-available/
                    www.example.com
                sites-enabled/
                    www.example.com -> ../sites-available/www.example.com
        www/
            index.html
    blogs/
        etc/
            nginx/
                sites-available/
                    blog1.example.com
                    blog2.example.com
                sites-enabled/
                    blog1.example.com -> ../sites-available/blog1.example.com
                    blog2.example.com -> ../sites-available/blog1.example.com
        www/
            blog1/
                index.php
                logo.png
            blog2/
                index.php
                logo.png
```

In each vhost, configure renewal using these options:
 - domain: domain(s) for the cerificate, first specified is the primary
 - email: email address to pass to certbot for reminders etc.
 - post_renew: command(s) to run after renewing

Each option is specified in a comment preceeded by renew_conf. Here's an Nginx example, for a website which responds to three domains, and exports the resulting certificates to a mail server config as well:

`/etc/nginx/sites-available/www.example.com`

```
# renew_conf domain www.example.com
# renew_conf domain example.com examp.le
# renew_conf email info@example.com
# renew_conf post_renew /bin/cat /etc/letsencrypt/live/www.example.com/{privkey,fullchain}.pem  > /etc/courier/imapd.pem
# renew_conf post_renew /usr/sbin/service courier-imap restart
# renew_conf post_renew /usr/sbin/service courier-imap-ssl restart
# renew_conf post_renew /usr/sbin/service courier-authdaemon restart

server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;

    server_name www.example.com example.com examp.le;

    ssl_certificate /etc/letsencrypt/live/www.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/www.example.com/privkey.pem;

    root /var/www/my-amazing-example-site;
    index index.html;

    location / {
        try_files \$uri \$uri/ =404;
    }
}
```

Note that the actual vhost config is not parsed by this script in any way. The actual vhost config is up to you, so you must take resonibility for point to the right document root, certificates, and so on. Virtualhost errors or non-existent certs will not affect renewal.

For a simple website, you won't need to use the post_renew hook.

Now, run `renew` once a day or so, and any missing or soon-to-expire certificates will be renewed. Best to run it as a cron job.

Certificates for disabled sites are still renewed, but put back to disabled after renewing.

Unless verbose mode is enabled, the command is silent.

Options:
```
-a
    Choose apache2 mode.

-b
    Dump options and exit.

-c CONFIG_ROOT
    Override config root. Relative to group directory.
    Default: etc/nginx in nginx mode, etc/apache2 in apache2 mode

-d
    Dry run: don't really restart web servers or call certbot.

-e EMAIL_ADDRESS
    Set a default email address for certbot calls where no email address specified in vhost config.

-f
    Perform renewals even if certificate not nearing expiry.

-k
    Use certbot's dry-run feature, to test renewal without making any actual changes to certificates.
    Note: still restarts your web server and creates a momentary outage of the website.

-n
    Choose nginx mode (the default).

-o VHOST
    Operate only on the nominated vhost and skip all others.

-p SECONDS
    Set how long before expiry to renew certificates.
    Default: 2160000 (equals 25 days).

-r
    Replace: pass the `--expand` flag to certbot. Only works with `-o`.

-s
    Silent mode (not verbose, the default).

-t COMMAND_STRING
    Specify the web server restart command.
    Default: /usr/sbin/service nginx restart in nginx mode, /usr/sbin/service apache2 restart in apache2 mode.

-u VHOST_WEB_ROOT
    Specify web root used in temporary vhost only during renewal. The standard web root is still passed to certbot.
    Useful for renewing from a docker host machine where containers are directly responding to traffic on the internet.
    Relative to group directory.
    Default: same as WEB_ROOT.

-v
    Verbose, pass up to three flags.
    -v show basic info for vhosts being renewed.
    -vv show extended info for vhosts being renewed.
    -vvv show info about all vhosts even if not up for renewal.
    -vvvv show info about all vhosts even if not up for renewal, plus show raw arguments before starting.
    Errors and warnings are always shown despite verbosity, to stderr.
    Default: silent.

-w WEB_ROOT
    Specify web root for temporary use during renewal. Relative to group directory.
    Default: var/www/html.

-x
    Set the suffix for vhost files.
    Default: .conf for embedded structure, and for apache2 mode; otherwise no suffix.

-z SEARCH_PATH
    Path to search for groups.
    E.g., -z /var/www would mean you have several groups (/var/www/example.com, /var/www/my-site.com, ...), and you have set up vhosts in /var/www/example.com/etc/nginx/sites-available and so forth.
    Default: Assume just one group of websites at the root of the filesystem (/).
```

A good way to inspect your setup is with `renew -vvvvfd`.
