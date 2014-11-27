Welcome to the liftweb_basic_squeryl_record wiki!


Following configuraion steps are performed to include the Squeryl-Record module into the lift_basic template. Configuration involves setting up the H2 database, configuring Squeryl and Record and setting up a JNDI datasource

## Configuring H2 DB

Add the following to libraryDependencies ++= { section of the build.sbt

`"com.h2database"    % "h2"                  % "1.3.167",`

## Configuring Squeryl and Record

Include Squeryl-Record depencencies in build.sbt by adding the following to libraryDependencies ++= { section of the build.sbt
`"net.liftweb"       %% "lift-record"        % liftVersion,`<br>
`"net.liftweb"       %% "lift-squeryl-record" % liftVersion,`

Need to use some api from mapper, so added the following libraryDependencies ++= { section of the build.sbt
`"net.liftweb"       %% "lift-mapper"        % liftVersion        % "compile",`

## Using a JNDI Datasource

We have to use a Java Naming and Directory Interface (JNDI) data source for our Record-Squeryl Lift application. To setup JNDI with Jetty add the following to libraryDependencies ++= { section of the build.sbt
`"org.eclipse.jetty" % "jetty-plus"          % "8.1.7.v20120910"  % "container,test"`

Add the following to **Boot.scala**

```Scala
DefaultConnectionIdentifier.jndiName = Props.get("jndi.name") openOr "jdbc/bookstoredb"
val ds = new InitialContext().lookup("java:comp/env/jdbc/bookstoredb").asInstanceOf[DataSource]
SquerylRecord.initWithSquerylSession(Session.create(ds.getConnection(), new H2Adapter))

//in dev mode print schema
inTransaction {
  //uncomment following 2 lines to drop schema and create a new one.
  //if you run the application for the first you want to create the schema by uncommenting these lines,
  //after that comment them so the schema is drop and created again.
  /*Bookstore.drop
  Bookstore.create*/

  //this statement prints the schema
  Bookstore printDdl
}

//All Squeryl queries need to run in the context of a transaction
//Configure a transaction around all HTTP requests
S.addAround(new LoanWrapper {
  override def apply[T](f: => T): T = {
    val result = inTransaction {
      try {
        Right(f)
      } catch {
        case e: LiftFlowOfControlException => Left(e)
      }
    }

    result match {
      case Right(r) => r
      case Left(exception) => throw exception
      }
    }
})
```

Setup the JNDI datasource,

1. Create a jetty-env.xml in WEB-INF containing the following,
```xml
<!DOCTYPE Configure PUBLIC "-//Jetty//Configure//EN" "http://www.eclipse.org/jetty/configure.dtd">
<Configure class="org.eclipse.jetty.webapp.WebAppContext">
    <New id="bookstoredb" class="org.eclipse.jetty.plus.jndi.Resource">
        <Arg></Arg>
        <Arg>jdbc/bookstoredb</Arg>
        <Arg>
            <New class="org.h2.jdbcx.JdbcDataSource">
                <!--Set name="driverClass">org.h2.Driver</Set-->
                <Set name="URL">jdbc:h2:lift_proto.db</Set>
                <Set name="user">""</Set>
                <Set name="password">""</Set>
            </New>
        </Arg>
    </New>
</Configure>
```
2. Add the following to web.xml
```xml
<resource-ref>
  <description>My DataSource Reference</description>
  <res-ref-name>jdbc/bookstoredb</res-ref-name>
  <res-type>javax.sql.DataSource</res-type>
  <res-auth>Container</res-auth>
</resource-ref>
```

3. Add the following line to build.sbt to make jetty-env accessible to jetty.
```Scala
env in Compile := Some(file("./src/main/webapp/WEB-INF/jetty-env.xml") asFile)
```

That's it we are done with the configuration. Next we will look at the data models, snippets and views.