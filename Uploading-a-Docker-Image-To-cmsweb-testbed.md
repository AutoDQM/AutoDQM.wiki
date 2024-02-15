## Building image and pushing it to registry

1. first build the docker image on your VM , then “docker images” to list the image IDs of the one you just built, then check to see if it runs properly 

        docker build .
        docker images
        docker run --name autodqm -p 8083:8083 <IMAGE ID> 

2. go to `https://registry.cern.ch/` and login with your cern account. After logging in, click on your user name on the top right > user profile, then copy the CLI secret. This is the “password” you will use to login into registry in your VM 
3. in your VM, to login to registry.cern.ch, type: 

        docker login -u <cern_user> -p <harbor_cli_token> registry.cern.ch

4. tag the image you want to upload with a unique tag (if you upload two images with the same tag, you will replace the old one with the new one, and will no longer be able to deploy the old one) 

        docker tag <image id> registry.cern.ch/cmsweb/autodqm:<unique tag>

5. push the image to registry 

        docker push registry.cern.ch/cmsweb/autodqm:<unique tag>

## Deploying the image on registry to cmsweb-testbed

1. ssh into `<cern user>@lxplus8.cern.ch`. It is important that you ssh into lxplus8. If you ssh into lxplusl.cern.ch, you will get lxplus7 by default and will not be able to do all these steps
2. go into the `~/public` directory 
3. (This step only done once ) clone `https://github.com/dmwm/CMSKubernetes`
4. go to `CMSKubernetes/kubernetes/cmsweb` 
5. (This step only done once) Create a file called `config.cmsweb-testbed` and fill it with text from here: 
        
        https://gitlab.cern.ch/cmsweb-k8s/users_config/-/blob/master/config.preprod/config.cmsweb-testbed?ref_type=heads.

If you don't have permission to access this, email the [cmsweb-registry egroup](https://e-groups.cern.ch/e-groups/Egroup.do?egroupId=10431689&AI_USERNAME=CSUTANTA&searchField=0&searchMethod=0&searchValue=cmsweb-registry&pageSize=30&hideSearchFields=false&searchMemberOnly=false&searchAdminOnly=false&AI_SESSION=723CC57F55551770F367DC803E0AAD1A). 

6. set environment variables

        export KUBECONFIG=$PWD/config.cmsweb-testbed
        export OS_TOKEN=$(openstack token issue -c id -f value)

7. deploy the image from registry onto testbed

        ./scripts/deploy-srv.sh autodqm <TAG ON REGISTRY> preprod

8. The testbed should be updated. Sometimes it takes about 15 minutes to update, so if you don’t see change immediately, check again later. 

Note: sometimes I have problems with updating the website. I find that deleting all the images you have made in docker using docker system prune (you might have to check with docker image ls to see if all the images were really deleted. If not, you might have to delete them individually)  then rebuilding the image from scratch, pushing, and deploying gets it to work again. 






