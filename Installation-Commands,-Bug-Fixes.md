```bash

# Mysql gem installation failure
gem install mysql2 -v '0.3.15' -- --with-mysql-config=/usr/local/mysql/bin/mysql_config

#Postgres gem installation failure
gem install pg -v '0.18.1' -- --with-pg-config=/Library/PostgreSQL/9.3/bin/pg_config

# Nokogiri gem install issue 
# http://stackoverflow.com/questions/9134423/os-x-lion-attempting-nokogiri-install-libxml2-is-missing
NOKOGIRI_USE_SYSTEM_LIBRARIES=1 gem install nokogiri -- --use-system-libraries --with-iconv-dir="$(brew --prefix libiconv)" --with-xml2-config="$(brew --prefix libxml2)/bin/xml2-config" --with-xslt-config="$(brew --prefix libxslt)/bin/xslt-config"

# Yeoman npm install error
sudo chown -R `whoami` ~/.npm

```