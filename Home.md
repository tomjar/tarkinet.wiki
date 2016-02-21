# Welcome to the tarkinet wiki!
- What this PHP website uses
- Codeignitor http://www.codeigniter.com/
- PostgreSQL 9.1 http://www.enterprisedb.com/products-services-training/pgdownload


##Running my PHP project
    - 1: uncomment the line in your php.ini ;extension=php_pgsql.dll
    - 2: acquire these three files(Note: these were acquired when installing PostgreSQL using the Stack Builder app)
         - Npgsql.dll
         - Npgsql.pdb
         - Npgsql.xml
    - 3: ensure that these files are located in C:\xampp\php\ext if these files are not already here check this location C:\Program Files (x86)\PostgreSQL\Npgsql\bin
    - 4: download my current repository and place in C:/"htdocs" folder if using XAMPP. 
- 5: create a database called "BillsAndPayment" 
    - create a new user role "billsandpayment_admin" with password "postgres"

- 6: run this create scripts in PostgreSQL

### add this table Company

`  -- Table: public."Company"`
`-- DROP TABLE public."Company";`
`CREATE TABLE public."Company"`
`(`
  `"CompanyID" integer NOT NULL DEFAULT nextval('"Company_CompanyID_seq"'::regclass),`
  `"CompanyName" text,`
  `"CompanyDescription" text,`
  `"CompanyAddress" text,`
  `"CompanyPhone" text,`
  `"CompanyCity" text,`
  `"CompanyState" text,`
  `"CompanyZipCode" text,`
  `"CreatedBy" text,`
  `"CreatedDate" date,`
  `CONSTRAINT "Company_pkey" PRIMARY KEY ("CompanyID")`
`)`
`WITH (`
  `OIDS=FALSE`
`);`
`ALTER TABLE public."Company"`
  `OWNER TO billsandpayment_admin;`

### add this table for Bill

`-- Table: public."Bill"`
`-- DROP TABLE public."Bill";`
`CREATE TABLE public."Bill"`
`(`
  `"BillID" integer NOT NULL DEFAULT nextval('"Bill_BillID_seq"'::regclass),`
  `"BillName" text,`
  `"BillCost" money,`
  `"BillDueDate" date,`
  `"IsBillAutoPayment" boolean,`
  `"CreatedDate" date,`
  `"CreatedBy" text,`
  `"CompanyID" integer,`
  `"IsBillPayed" boolean,`
  `"BillPayedDate" date,`
  `CONSTRAINT "Bill_pkey" PRIMARY KEY ("BillID")`
`)`
`WITH (`
  `OIDS=FALSE`
`);`
`ALTER TABLE public."Bill"`
  `OWNER TO billsandpayment_admin;`

- After you have completed setup
    - simply navigate to 
         - http://localhost:8080/tarkinet/index.php/bills or
         - http://localhost:8080/tarkinet/index.php/companies



