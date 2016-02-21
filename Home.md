Welcome to the tarkinet wiki!
- What this PHP website uses
- Codeignitor http://www.codeigniter.com/
- PostgreSQL 9.1 http://www.enterprisedb.com/products-services-training/pgdownload
    - A preconfigured Apache server setup for PostgreSQL can be downloaded using the Stack Builder included with the PostgreSQL download. I was having trouble getting PostgreSQL to work using XAMPP.
         - if you insist on using XAMPP there is this guide i found not sure if it works http://w3guy.com/integrate-postgresql-database-xampp-windows/
- jQuery http://jquery.com/

##Running my PHP project
- download my current repository and place inside the "www" folder if using the preconfigured Apache server privided by Stack Builder or place in "htdocs" folder if using XAMPP(XAMPP must be configured to communicate with PostgreSQL).
    run this create script in PostgreSQL

- add this table Company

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

- add this table for Bill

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



