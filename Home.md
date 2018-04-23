> function getReferrerDomain() {
    var url = document.createElement('a');
    url.href = document.referrer;
    return url.hostname;
}

### Block Users with .htaccess by Referer
`RewriteEngine on`

`# Options +FollowSymlinks`

`RewriteCond %{HTTP_REFERER} spammer\.com [NC]`

`RewriteRule .* - [F]`
