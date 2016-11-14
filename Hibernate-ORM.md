Hibernate ORM enables developers to more easily write applications whose data outlives the application process. As an Object/Relational Mapping (ORM) framework, Hibernate is concerned with data persistence as it applies to relational databases (via JDBC).

## Development Environment set up:

1. Create an empty project in your favorite IDE. I am using Eclipse in this demonstration.
2. Download the latest hibernate files by visiting following link: http://hibernate.org/orm/downloads/
3. Create a folder/directory on your desktop (or somewhere) and give a name “lib”.
4. Open the downloaded hibernate folder and copy the content of hibernate-xxx/lib/required and paste in newly created lib folder at your desktop (or somewhere).

As I am using MySQL database, I need MySQL Connector/J is the official JDBC driver for MySQL.

5. To download MySQL Connector, visit the link: http://dev.mysql.com/downloads/connector/j/ and download zip file first and unzip it after download completes.
6. Just open the downloaded folder and copy one jar file named mysql-connector-java-xxxxx-bin and then paste in your lib folder at desktop.
7. Copy the entire lib folder which you have created and paste in to src directory of Eclipse.

Moreover, create one file named hibernate.cfg.xml in src directory of Eclipse and paste following contents.

<!DOCTYPE hibernate-configuration PUBLIC
         "-//Hibernate/Hibernate Configuration DTD 3.0//EN"
         "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">

    <hibernate-configuration>

    <session-factory>

        <!-- JDBC Database connection settings -->
        <property name="connection.driver_class">com.mysql.jdbc.Driver</property>
        <property name="connection.url">jdbc:mysql://localhost:3306/hb_student_tracker?useSSL=false</property>
        <property name=“connection.username”>your-username</property>
        <property name=“connection.password">your-password</property>

        <!-- JDBC connection pool settings ... using built-in test pool -->
        <property name="connection.pool_size">1</property>

        <!-- Select our SQL dialect -->
        <property name="dialect">org.hibernate.dialect.MySQLDialect</property>

        <!-- Echo the SQL to stdout -->
        <property name="show_sql">true</property>

		<!-- Set the current session context -->
		<property name="current_session_context_class">thread</property>
 
    </session-factory>


   </hibernate-configuration>



Above code is all about to connect with your database. Please use correct username and password which you have configured in your MySQL. I recommend you to use MySQL workbench for easy configuration and test the connection because it has good GUI.

All you need to do is to start the MySQL SERVER.

## References:

1. Hibernate ORM: http://hibernate.org/orm/
2. luv2code: http://luv2code.com