How to install SRW for DSpace.

# <a name="Introduction"></a>Introduction[](#Introduction)

This should describe how to install SRW on your server and how to hook it up to your DSpace database

# <a name="Details"></a>Details[](#Details)

## <a name="Step_1:_Download_the_SRW_server,_build_and_deploy_it"></a>Step 1: Download the SRW server, build and deploy it[](#Step_1:_Download_the_SRW_server,_build_and_deploy_it)

1a: in a safe directory:

    git clone https://github.com/OCLC-Research/oclcsrw.git oclcsrw-read-only
    cd oclcsrw-read-only
    ant

1b: copy the SRW server to your ``<tomcat>/webapps`` directory  

e.g.

    cp dist/SRW.war /var/lib/tomcat8/webapps

1c: restart the tomcat server  

e.g. (from the tomcat8 documentation)

    sudo /etc/init.d/tomcat6 restart

1d: test the SRW server from your browser (you may have to substitute another host and port in the example)  

e.g.

    http://localhost:8080/SRW/search/test

That should bring up a simple search screen and any searches should return the same simple document.

## <a name="Step_2:_Download_the_DSpace_interface,_build_and_deploy_it"></a>Step 2: Download the DSpace interface, build and deploy it[](#Step_2:_Download_the_DSpace_interface,_build_and_deploy_it)

2a: in the same safe directory:

    git clone https://github.com/OCLC-Research/oclcsrwdspacelucene.git oclcsrwdspacelucene-read-only
    cd oclcsrwdspacelucene-read-only
    ant

2b: copy the DSpace interface code to the SRW webapp  

e.g.

    cp dist/SRWDSpaceLucene.jar /var/lib/tomcat6/webapps/SRW/WEB-INF/lib

2c: copy the DSpace executable jars to the SRW webapp (I have no idea which of those is actually necessary, so I just copy them all)  

e.g.

    cp /dspace/lib/* /var/lib/tomcat8/webapps/SRW/WEB-INF/lib

## <a name="Step_3:_Copy_and_edit_configuration_files"></a>Step 3: Copy and edit configuration files[](#Step_3:_Copy_and_edit_configuration_files)

3a: edit SRWServer.props to expose the DSpace database

    vi /var/lib/tomcat6/webapps/SRW/WEB-INF/classes/SRWServer.props  
    # find the group of three lines that begin '#db.DSpace'  
    # remove the leading '#' to un-comment them  
    # change the home directory from "d:/dspace/" to the path to your DSpace directory  
    # (it should have the config directory in it)

3b: copy the DSpace.SRWDatabase.props from the oclcsrwdspacelucene-read-only to your dspace/config directory  

e.g.

    cp conf/DSpace.SRWDatabase.props /dspace/config

## <a name="Step_4:_Bounce_your_tomcat_and_test_your_DSpace_database"></a>Step 4: Bounce your tomcat and test your DSpace database[](#Step_4:_Bounce_your_tomcat_and_test_your_DSpace_database)

    sudo /etc/init.d/tomcat8 restart  
    http://localhost:8080/SRW/search/DSpace

You should see a search interface with a number of indexes exposed. Search away.