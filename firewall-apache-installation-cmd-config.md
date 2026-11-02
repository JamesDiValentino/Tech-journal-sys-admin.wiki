# install and start Apache
sudo dnf install -y httpd
sudo systemctl enable --now httpd

# open the firewall, then screenshot the --list-all output 
sudo firewall-cmd --permanent --add-service=http --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

# remove the default welcome page config
sudo rm /etc/httpd/conf.d/welcome.conf

# create your page; the title bar must say /var/www/html/index.html
sudo nano /var/www/html/index.html
#   type the message, then Ctrl+X, Y, Enter

# check and apply
sudo apachectl configtest       
sudo systemctl restart httpd
curl localhost                   