1)  The DBContext class finds the database by looking for a connection string named the same as the class.

2)  Connection Strings are stored in <connectionStrings> in Web.config.

3)  The format for the connection string is connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\Movies.mdf;Integrated Security=True" 
   providerName="System.Data.SqlClient" 