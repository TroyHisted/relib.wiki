## Configuration
1. Create a class that implements _JdbcConnection_.
  * This class must implement the `getConnection()` method that simply returns a `java.sql.Connection`.
  * This class must implement the `getName()` method that returns a custom name for the connection. This may 
  be useful if there are multiple databases.
2. Expose the class as an SPI service.
  * Create a file called _org.relib.db.JdbcConnector_ in your _META-INF_ folder.
  * In that file specify the fully qualified name of your _JdbcConnection_ implementation.
 
### Sample JdbcConnection implementation
```java
package com.mydomain.dao;

import java.sql.Connection;
import java.sql.SQLException;

import javax.naming.Context;
import javax.naming.InitialContext;
import javax.naming.NamingException;
import javax.sql.DataSource;

import org.relib.db.DaoException;
import org.relib.db.JdbcConnector;

public class MySqlConnection implements JdbcConnector {

	public Connection getConnection() {
		try {
			final InitialContext ctx = new InitialContext();
			final Context envContext  = (Context) ctx.lookup("java:/comp/env");
			final DataSource ds = (DataSource)envContext.lookup("jdbc/TestDB");
			return ds.getConnection();
		} catch (final NamingException e) {
			throw new DaoException("Unable to perform jndi lookup", e);
		} catch (final SQLException e) {
			throw new DaoException("Unable to establish connection", e);
		}
	}
	
	public String getName() {
		return "TEST_DATABASE";
	}
}
```

### Sample service provider file
```
com.mydomain.dao.MySqlConnection
```