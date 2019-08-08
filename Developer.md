##   Errors:

*
* 
* Suggestions:
*  Screen design shall be dash board also.
* Convert from mysql to sqlserver
> CREATE TABLE Girl 
  (GirlID int NOT NULL DEFAULT '0',
  Name varchar(45)  DEFAULT NULL,
  MobileNum varchar(15)  DEFAULT NULL,
  GirlLikedByConcat varchar(100)  DEFAULT NULL,
  EditLock bit NOT NULL DEFAULT '0',
  Password nvarchar(16) ,
  PRIMARY KEY (GirlID)
  )
;

* Publish User/Admin Reviews