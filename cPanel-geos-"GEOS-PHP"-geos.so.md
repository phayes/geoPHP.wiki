geos-config --version
cd '/usr/local/src/' 
git clone https://git.osgeo.org/gogs/geos/php-geos.git
yum remove geos geos-php -y
cd php-geos
./autogen.sh
./configure
make
/opt/cpanel/ea-php56/root/usr/bin/phpize
./configure --with-php-config=/opt/cpanel/ea-php56/root/usr/bin/php-config
make 
make install
echo "extension=geos.so" >> /opt/cpanel/ea-php56/root/etc/php.d/geos.ini
/opt/cpanel/ea-php70/root/usr/bin/phpize
./configure --with-php-config=/opt/cpanel/ea-php70/root/usr/bin/php-config
make 
make install
echo "extension=geos.so" >> /opt/cpanel/ea-php70/root/etc/php.d/geos.ini
/opt/cpanel/ea-php71/root/usr/bin/phpize
./configure --with-php-config=/opt/cpanel/ea-php71/root/usr/bin/php-config
make 
make install
echo "extension=geos.so" >> /opt/cpanel/ea-php71/root/etc/php.d/geos.ini
/opt/cpanel/ea-php72/root/usr/bin/phpize
./configure --with-php-config=/opt/cpanel/ea-php72/root/usr/bin/php-config
make 
make install
echo "extension=geos.so" >> /opt/cpanel/ea-php72/root/etc/php.d/geos.ini
service httpd restart
geos-config --version