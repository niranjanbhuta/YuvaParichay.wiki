## Road Map
*
## Time line (As conceived by client)
*
## Errors:

*
*
*** 
## Suggestions:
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
  );
* Publish User/Admin Reviews to inform new clients
***
## Confusion:
* Shall admin stop further editing by user while declaring results ?
* Shall result be (1) One time entering into user profile. OR (2) Live by creating and exec sql query ?
***
## ****Danger****:
* For boy/girl index page shows all data with option of 'create/edit/del'. It must not be available to Candidates.

Though it should be available to admin, but without delete option.
