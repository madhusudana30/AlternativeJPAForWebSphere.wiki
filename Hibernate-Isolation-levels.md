https://vladmihalcea.com/a-beginners-guide-to-transaction-isolation-levels-in-enterprise-java/


The JPA transaction manager can take one DataSource only, so it can only issue resource local transactions. In such scenarios, Spring transaction manager is able to override the default DataSource isolation level (which is READ COMMITTED in our case).

