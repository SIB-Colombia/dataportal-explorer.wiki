First you need to update your system, for that run the following expression on Linux Terminal

	sudo apt-get update

Now install git
 
	sudo apt-get install git-core curl build-essential openssl libssl-dev
##How to install Node.js##
First, clone the Node.js repository:

	git clone https://github.com/joyent/node.git

	cd node
 
	git checkout v0.10.21

Then compile and install Node like this:

	./configure

	make

	sudo make install

##How to install NPM##
Simply run the NPM install script:

	curl http://npmjs.org/install.sh | sudo sh

##How to install MariaDB##
First install libmysqlclient 

	sudo apt-get install libmysqlclient18=5.5.33a+maria-1~saucy mysql-common=5.5.33a+maria-1~saucy

Install mariadb like this:

	sudo apt-get install mariadb-server

##How to install MongoDB##
To install MongoDB on Ubuntu following the instruction in [http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)

##How to install ElasticSearch##
First donwload elasticsearch v0.90.5

	wget http://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-0.90.5.zip

Then unzip

	sudo unzip elasticsearch-0.90.5.zip -d /usr/local/elasticsearch

	cd /usr/local/elasticsearch/elasticsearch-0.90.5

Install elasticsearch plugins 

	sudo bin/plugin -install elasticsearch/elasticsearch-cloud-aws/1.15.0

	./plugin -install elasticsearch/elasticsearch-mapper-attachments/1.9.0

	./plugin -url https://oss.sonatype.org/content/repositories/releases/com/github/richardwilly98/elasticsearch/elasticsearch-river-mongodb/1.6.11/elasticsearch-river-mongodb-1.6.11.zip -install river-mongod

Edit elasticsearch configuration file:

	sudo nano /usr/local/elasticsearch/elasticsearch-0.90.5/config/elasticsearch.yml

Include new lowercase analyzer at the bottom of the file

	index:
    	analysis:
        	analyzer:
            	string_lowercase:
                	tokenizer: keyword
                	filter: lowercase

Clone the elasticsearch service wrapper repository:

	git clone https://github.com/elasticsearch/elasticsearch-servicewrapper.git

And install elasticsearch service wrapper

	copy folder service into elasticsearch bin folder
	cp -rf service /usr/local/elasticsearch/elasticsearch-0.90.5/bin

Now edit file elasticsearch.conf of service folder and modify elasticsearch default **HOME path**:

	set.default.ES_HOME=/usr/local/elasticsearch/elasticsearch-0.90.5

Install elasticsearch service with the script in the folder **bin/service**

	sudo ./elasticsearch64 install
