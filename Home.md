Welcome to the monitoring-system wiki!

Components : Sensu , RabbitMQ , Redis , Uchiwa

Steps to install RabbitMQ :
*** install erlang
*** [download RabbitMQ public key](http://www.rabbitmq.com/rabbitmq-signing-key-public.asc) 
*** download RabbitMQ
`rpm --import <rabbitmq_key_filename>`
`rpm -Uvh rabbitmq-server-<>.noarch.rpm`
`chkconfig rabbitmq-server on`
`/etc/init.d/rabbitmq-server start`
*** create SSL certificates
wget http://sensuapp.org/.../tools/ssl_certs.tar
tar -xvf ssl_certs.tar
cd ssl_certs
./ssl_certs.sh generate
mkdir -p /etc/rabbitmq/ssl
cp sensu_ca/cacert.pem /etc/rabbitmq/ssl/
cp server/cert.pem /etc/rabbitmq/ssl/
cp server/key.pem /etc/rabbitmq/ssl/
*** update rabbitmq config 
`[`
    `{rabbit, [`
    `{ssl_listeners, [5671]},`
    `{ssl_options, [{cacertfile,"/etc/rabbitmq/ssl/cacert.pem"},`
                   `{certfile,"/etc/rabbitmq/ssl/cert.pem"},`
                   `{keyfile,"/etc/rabbitmq/ssl/key.pem"},`
                   `{verify,verify_peer},`
                   `{fail_if_no_peer_cert,true}]}`
  `]}`
`].`
*** restart the server
/etc/init.d/rabbitmq-server restart
*** add users
rabbitmqctl add_vhost /sensu
rabbitmqctl add_user sensu test
rabbitmqctl set_permissions -p /sensu sensu ".*" ".*" ".*"
rabbitmq-plugins enable rabbitmq_management
rabbitmqctl status

*** install redis
yum install redis
/sbin/chkconfig redis on
/etc/init.d/redis start

*** install sensu
yum install ruby
wget <>sensu-xyz.rpm
rpm -ivh sensu-xyz.rpm
*** configure ssl
mkdir -p /etc/sensu/ssl

