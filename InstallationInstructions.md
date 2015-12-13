How to install SRW for DSpace.

# <a name="Introduction"></a>Introduction[](#Introduction)

This should describe how to install SRW on your server and how to hook it up to your DSpace database

# <a name="Details"></a>Details[](#Details)

## <a name="Step_1:_Download_the_SRW_server,_build_and_deploy_it"></a>Step 1: Download the SRW server, build and deploy it[](#Step_1:_Download_the_SRW_server,_build_and_deploy_it)

1a: in a safe directory:

<pre class="prettyprint"><span class="pln">svn checkout http</span><span class="pun">:</span><span class="com">//oclcsrw.googlecode.com/svn/trunk/ oclcsrw-read-only</span><span class="pln">  
cd oclcsrw</span><span class="pun">-</span><span class="pln">read</span><span class="pun">-</span><span class="pln">only  
ant</span></pre>

1b: copy the SRW server to your <tt><tomcat></tt>/webapps directory  

e.g.

<pre class="prettyprint"><span class="pln">cp dist</span><span class="pun">/</span><span class="pln">SRW</span><span class="pun">.</span><span class="pln">war</span> <span class="pun">/</span><span class="kwd">var</span><span class="pun">/</span><span class="pln">lib</span><span class="pun">/</span><span class="pln">tomcat6</span><span class="pun">/</span><span class="pln">webapps</span></pre>

1c: restart the tomcat server  

e.g. (from the tomcat6 documentation)

<pre class="prettyprint"><span class="pln">sudo</span> <span class="pun">/</span><span class="pln">etc</span><span class="pun">/</span><span class="pln">init</span><span class="pun">.</span><span class="pln">d</span><span class="pun">/</span><span class="pln">tomcat6 restart</span></pre>

1d: test the SRW server from your browser (you may have to substitute another host and port in the example)  

e.g.

<pre class="prettyprint"><span class="pln">http</span><span class="pun">:</span><span class="com">//localhost:8080/SRW/search/test</span></pre>

That should bring up a simple search screen and any searches should return the same simple document.

## <a name="Step_2:_Download_the_DSpace_interface,_build_and_deploy_it"></a>Step 2: Download the DSpace interface, build and deploy it[](#Step_2:_Download_the_DSpace_interface,_build_and_deploy_it)

2a: in the same safe directory:

<pre class="prettyprint"><span class="pln">svn checkout http</span><span class="pun">:</span><span class="com">//oclcsrwdspacelucene.googlecode.com/svn/trunk/ oclcsrwdspacelucene-read-only</span><span class="pln">  
cd oclcsrwdspacelucene</span><span class="pun">-</span><span class="pln">read</span><span class="pun">-</span><span class="pln">only  
ant</span></pre>

2b: copy the DSpace interface code to the SRW webapp  

e.g.

<pre class="prettyprint"><span class="pln">cp dist</span><span class="pun">/</span><span class="typ">SRWDSpaceLucene</span><span class="pun">.</span><span class="pln">jar</span> <span class="pun">/</span><span class="kwd">var</span><span class="pun">/</span><span class="pln">lib</span><span class="pun">/</span><span class="pln">tomcat6</span><span class="pun">/</span><span class="pln">webapps</span><span class="pun">/</span><span class="pln">SRW</span><span class="pun">/</span><span class="pln">WEB</span><span class="pun">-</span><span class="pln">INF</span><span class="pun">/</span><span class="pln">lib</span></pre>

2c: copy the DSpace executable jars to the SRW webapp (I have no idea which of those is actually necessary, so I just copy them all)  

e.g.

<pre class="prettyprint"><span class="pln">cp</span> <span class="pun">/</span><span class="pln">dspace</span><span class="pun">/</span><span class="pln">lib</span><span class="com">/* /var/lib/tomcat6/webapps/SRW/WEB-INF/lib</span></pre>

## <a name="Step_3:_Copy_and_edit_configuration_files"></a>Step 3: Copy and edit configuration files[](#Step_3:_Copy_and_edit_configuration_files)

3a: edit SRWServer.props to expose the DSpace database

<pre class="prettyprint"><span class="pln">vi</span> <span class="pun">/</span><span class="kwd">var</span><span class="pun">/</span><span class="pln">lib</span><span class="pun">/</span><span class="pln">tomcat6</span><span class="pun">/</span><span class="pln">webapps</span><span class="pun">/</span><span class="pln">SRW</span><span class="pun">/</span><span class="pln">WEB</span><span class="pun">-</span><span class="pln">INF</span><span class="pun">/</span><span class="pln">classes</span><span class="pun">/</span><span class="typ">SRWServer</span><span class="pun">.</span><span class="pln">props  
</span><span class="com"># find the group of three lines that begin '#db.DSpace'</span><span class="pln">  
</span><span class="com"># remove the leading '#' to un-comment them</span><span class="pln">  
</span><span class="com"># change the home directory from "d:/dspace/" to the path to your DSpace directory</span><span class="pln">  
</span><span class="com"># (it should have the config directory in it)</span></pre>

3b: copy the DSpace.SRWDatabase.props from the oclcsrwdspacelucene-read-only to your dspace/config directory  

e.g.

<pre class="prettyprint"><span class="pln">cp conf</span><span class="pun">/</span><span class="typ">DSpace</span><span class="pun">.</span><span class="typ">SRWDatabase</span><span class="pun">.</span><span class="pln">props</span> <span class="pun">/</span><span class="pln">dspace</span><span class="pun">/</span><span class="pln">config</span></pre>

## <a name="Step_4:_Bounce_your_tomcat_and_test_your_DSpace_database"></a>Step 4: Bounce your tomcat and test your DSpace database[](#Step_4:_Bounce_your_tomcat_and_test_your_DSpace_database)

<pre class="prettyprint"><span class="pln">sudo</span> <span class="pun">/</span><span class="pln">etc</span><span class="pun">/</span><span class="pln">init</span><span class="pun">.</span><span class="pln">d</span><span class="pun">/</span><span class="pln">tomcat6 restart  
http</span><span class="pun">:</span><span class="com">//localhost:8080/SRW/search/DSpace</span></pre>

You should see a search interface with a number of indexes exposed. Search away.