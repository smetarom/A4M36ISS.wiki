Https:
features:install camel-http4
features:install camel-jackson
features:install camel-restlet


DB:
 osgi:install -s mvn:org.apache.servicemix.bundles/org.apache.servicemix.bundles.commons-dbcp/1.4_3

features:addurl mvn:org.ops4j.pax.jdbc/pax-jdbc-features/0.5.0/xml/features
features:install transaction jndi pax-jdbc-h2 pax-jdbc-pool-dbcp2 pax-jdbc-config