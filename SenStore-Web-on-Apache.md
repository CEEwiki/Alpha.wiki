<div class="wiki_entry"> <p></p> 

<h3>chown www-data. .</h3>
<pre>-- Change the permission of the database folder to be accessible to Apache</pre> 

<h3>/etc/apache2/httpd.conf</h3>

<pre>LoadModule wsgi_module modules/mod_wsgi.so ServerName localhost #Alias /media/ /home/senstore/SenStoreWeb/FirstDjango/media/ #Alias /static/ /home/senstore/SenStoreWeb/FirstDjango/static/ #&lt;Directory /home/senstore/SenStoreWeb/FirstDjango/media&gt; #Order deny allow #Allow from all #&lt;/Directory&gt; #&lt;Directory /home/senstore/SenStoreWeb/FirstDjango/static&gt; #Order deny allow #Allow from all #&lt;/Directory&gt; #WSGIScriptAlias /SenStoreWeb /home/senstore/SenStoreWeb/FirstDjango/django.wsgi #&lt;Directory /home/senstore/SenStoreWeb/FirstDjango&gt; #Order deny allow #Allow from all #&lt;/Directory&gt; </pre>

<h3>/etc/apache2/apache2.conf</h3>
<pre># Include all the user configurations: Include httpd.conf </pre> <div><br class=" /></div> <div><br class=" /></div></div>