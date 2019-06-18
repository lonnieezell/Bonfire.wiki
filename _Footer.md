Oops!
Your Web Root should be set to the public folder, but it's not. It's pointing to the Bonfire Root folder.

See below for an example of how your site should be set up in Apache:

<VirtualHost *:80>
    DocumentRoot "[...]/htdocs/Bonfire_Root/public"
    ServerName Bonfire.Root
    ServerAlias Bonfire.Root.local
</VirtualHost>

the previous version never had these flows, what could be the solution here