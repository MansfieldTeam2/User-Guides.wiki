**# JDBC**
**Java DataBase Connectivity**
JDBC is the standard API for connecting java code to a wide range of databases

The JDBC library contains APIs for many common database tasks. These task include:
Making a connection to a database
executing SQL or MySQL queries in the database
Creating SQL or MySQL statements
Viewing and modifying the resulting records

**## Pre-Requisite:**
To use JDBC it is recommended that you have a good understanding of core JAVA programming and either SQL or MySQL databases.

## **Setup:**
To get started you first need to install java and either the SQL or MySQL Database. Then you need to setup a database using SQL.

## **Creating an Application:**
There are 6 basic steps to creating an application using JDBC.


**1. Import the Packages:**
	To do this you would use a statement similar to:

		import java.sql.*;

	This will import the JDBC classes that are needed.


**2. Register the JDBC driver:**
	This code allows you to initialize a driver so that you can open a communications 
channel with the database:

	Class.forName("com.mysql.jdbc.Driver");


**3. Open a Connection:**
	This uses the DriverManager.getConnection() method to create a connection 
object to represent the physical connection to the database:

	static final String USER = "username";
		static final String PASS = "password";
		System.out.println("Connecting to database...");
		conn = DriverManager.getConnection(DB_URL,USER,PASS);


**4. Execute a Query:**
	This uses an object type Statement or PreparedStatement for building and 
submitting an SQL statement to the database:

	System.out.println("Creating statement...");
		stmt = conn.createStatement();
		String sql;
		sql = "SELECT id, first, last, age FROM Employees";
		ResultSet rs = stmt.executeQuery(sql);

If there is an SQL insert, update, or delete statement then the following code is required:

	System.out.println("Creating statement...");
	stmt = conn.createStatement();
	String sql;
	sql = "DELETE FROM Employees";
	ResultSet rs = stmt.executeUpdate(sql);


**5. Extract data from the results:**
	This step is used if you are fetching data from the database. To do this use the 
ResultSet.getXXX() method:

                
		    while(rs.next()){
 		    //Retrieve by column name
		    int id  = rs.getInt("id");
		    int age = rs.getInt("age");
		    String first = rs.getString("first");
		    String last = rs.getString("last");

		    //Display values
		    System.out.print("ID: " + id);
		    System.out.print(", Age: " + age);
		    System.out.print(", First: " + first);
		    System.out.println(", Last: " + last);
		}


## **6. Clean up the Environment:**
This step is used to close all database resources rather than relying on the JVM’s
        garbage collector:

	    rs.close();
		stmt.close();
		conn.close();

**## JDBC Data Types:**


* **SQL**            **JDBC/Java**              **setXXX**          **updateXXX**
* VARCHAR        java.lang.String       setString       updateString
* CHAR           java.lang.String       setString       updateString
* LONGVARCHAR    java.lang.String       setString       updateString
* BIT            boolean                setBoolean      updateBoolean
* NUMERIC        java.math.BigDecimal   setBigDecimal   updateBigDecimal
* TINYINT        byte                   setByte         updateByte
* SMALLINT       short                  setShort        updateShort
* INTEGER        int                    setInt          updateInt
* BIGINT         long                   setLong         updateLong
* REAL           float                  setFloat        updateFloat
* FLOAT          float                  setFloat        updateFloat
* DOUBLE         double                 setDouble       updateDouble
* VARBINARY      byte[ ]                setBytes        updateBytes
* BINARY         byte[ ]                setBytes        updateBytes
* DATE           java.sql.Date          setDate         updateDate
* TIME           java.sql.Time          setTime         updateTime
* TIMESTAMP      java.sql.Timestamp     setTimestamp    updateTimestamp
* CLOB           java.sql.Clob          setClob         updateClob
* BLOB           java.sql.Blob          setBlob         updateBlob
* ARRAY          java.sql.Array         setARRAY        updateARRAY
* REF            java.sql.Ref           SetRef          updateRef
* STRUCT***      java.sql.Struct        SetStruct       updateStruct



**## JDBC - Batch Processing:**
This allows you to group together related SQL statements into a batch and submit them all together to the database. This improves performance by reducing the amount of communication overhead. Some things to note:
JDBC drivers are not required to support this feature. You should use theDatabaseMetaData.supportsBatchUpdates() method to determine if the target database supports batch update processing. The method returns true if your JDBC driver supports this feature.

* The **addBatch()** method of Statement, PreparedStatement, and CallableStatement is used to add individual statements to the batch. The **executeBatch()**is used to start the execution of all the statements grouped together.

* The **executeBatch()** returns an array of integers, and each element of the array represents the update count for the respective update statement.

* Just as you can add statements to a batch for processing, you can remove them with the **clearBatch()** method. This method removes all the statements you added with the **addBatch()** method. However, you cannot selectively choose which statement to remove.

**## JDBC - Streaming Data:**
A PreparedStatement object can use input and output streams to supply parameter data. This allows for placement of entire files into the database columns which are able to hold large values, such as CLOB and BLOB data types. There are a few methods to stream data:

* **setAsciiStream():** This method is used to supply large ASCII values.

* **setCharacterStream():** This method is used to supply large UNICODE values.

* **setBinaryStream():** This method is used to supply large binary values.

The setXXXStream() method has one extra parameter that consists of the file size. This parameter tells the driver how much data is to be sent to the database through the stream.
