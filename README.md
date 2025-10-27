Install Ngnix
`sudo yum install nginx -y`
`sudo yum install nginx-mod-stream -y`

Update `/etc/nginx/nginx.conf`

Restart Ngnix
`sudo nginx -t`
`sudo systemctl restart nginx`

Update hosts file
`<your-ec2-public-ip>  <your-confluent-cloud-ui-domain>`
