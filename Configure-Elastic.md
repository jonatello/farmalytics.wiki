An Elastic Stack will be used to consume the data. A general guide to configure this on FreeBSD can be found here - https://github.com/jonatello/lab-musing/wiki/Elastic-Stack

Assuming the stack is already configured (version 6.4.2), we can customize the configuration for Farmalytics. This will assume a fairly simple single node back end, so we will configure the template for this.

## Configure ElasticSearch template

## Configure Logstash configuration

Use the following to update https://github.com/jonatello/farmalytics/blob/master/logstash.conf

`vi /usr/local/etc/logstash/logstash.conf`

### Troubleshooting

To delete an index (reindex), such as if fields get added/changed, run the following (assuming logstash-* as index name). It should return "acknowledged":true

`curl -XDELETE 'localhost:9200/logstash-*'`

