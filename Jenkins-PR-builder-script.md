```sh
export PYTHONUNBUFFERED=1
echo "===============" > ${WORKSPACE}/commentinfo.md
cd new_pull_request
sudo rsync -avz htdocs/ /var/www/build${BUILD_NUMBER}
sudo rsync -avz profiles/ /var/www/build${BUILD_NUMBER}/profiles/
sudo rsync -avz devops/ /var/www/build${BUILD_NUMBER}/
sudo rsync -avz sites /var/www/build${BUILD_NUMBER}/
cd /var/www/build${BUILD_NUMBER}
sudo chown -R www-data:jenkins *
sudo rm -rf .gi*
ansible-playbook sniffers.yml --extra-vars "workspace_root=${WORKSPACE} webroot=http://188.40.239.202/build${BUILD_NUMBER}"
ansible-playbook reinstall.yml --extra-vars "php_env_vars='APP_ENV=dev' mysql_user=root mysql_pass=root mysql_db=drupal${BUILD_NUMBER} php_env_vars='APP_ENV=dev' drupal_folder=/var/www/build${BUILD_NUMBER} base_url=http://188.40.239.202/build${BUILD_NUMBER}"
sudo chown -R www-data:jenkins ../build${BUILD_NUMBER}
```

We may pull it into the repo and just run within Jenkins for changing responsibility to the team.