```bash

# Mysql gem installation failure
gem install mysql2 -v '0.3.15' -- --with-mysql-config=/usr/local/mysql/bin/mysql_config

#Postgres gem installation failure
gem install pg -v '0.12.2' -- --with-pg-config=/Library/PostgreSQL/9.2/bin/pg_config

NOKOGIRI_USE_SYSTEM_LIBRARIES=1 gem install nokogiri -- --use-system-libraries --with-iconv-dir="$(brew --prefix libiconv)" --with-xml2-config="$(brew --prefix libxml2)/bin/xml2-config" --with-xslt-config="$(brew --prefix libxslt)/bin/xslt-config"


```