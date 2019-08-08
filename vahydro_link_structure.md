
*Directory Structure and Link on live*
```
# go to the location where the git repo will live
cd /opt/model/
# create a directory in order to have multiple versions (like beta, alpha)
mkdir epa_echo
cd epa_echo/
git clone git@github.com:HARPgroup/USGS_Consumptive_Use.git echo
# create a soft link from drupal module directory to point to the drupal module sub-directory of the echo Git project
cd /var/www/html/d.dh/modules
ln /opt/model/epa_echo/echo/drupal/dh_epa_echo -s ./dh_epa_echo
```

*Directory Structure and Link on live*
```
cd /opt/model/
mkdir epa_echo
cd epa_echo/
# create a clone in sub-dir /opt/model/epa_echo/echo_beta
git clone git@github.com:HARPgroup/USGS_Consumptive_Use.git echo_beta
# create a clone in sub-dir /opt/model/epa_echo/echo_alpha
git clone git@github.com:HARPgroup/USGS_Consumptive_Use.git echo_alpha
# go to alpha module dir
cd /var/www/html/d.alpha/modules
# create a soft link from drupal module directory to point to the drupal module sub-directory of the echo Git project
ln /opt/model/epa_echo/echo_alpha/drupal/dh_epa_echo -s ./dh_epa_echo
# go to betamodule dir
cd /var/www/html/d.bet/modules
# create a soft link from drupal module directory to point to the drupal module sub-directory of the echo Git project
ln /opt/model/epa_echo/echo_beta/drupal/dh_epa_echo -s ./dh_epa_echo
```