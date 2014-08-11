**EXAMPLES**

[TOC]
#1 NOTES ABOUT THE EXAMPLES
* **Form names** can be plural or singular and they will always refer to the same object. 

For example, <span style="font-family:Courier New">CUSTOMER</span> and <span style="font-family:Courier New">CUSTOMERS</span> refer to the same form and FQL recognizes both as synonyms. Also note that unlike other computer languages, FQL allows to have spaces within names.

* **KEY** means always the internal (surrogate) key automatically generated and used by FQL. 

Do not confuse this internal key with the unique identifiers (usually called <span style="font-family:Courier New">"ID"</span>, <span style="font-family:Courier New">"CODE"</span>, etc.) that are natural keys but exactly because of this reason, they are form data and could potentially be subject of change by new business rules. For example, a <span style="font-family:Courier New">Product ID</span> that is unique within a certain business context, might not continue being unique after a merge with another company and may require then a <span style="font-family:Courier New">Company Code</span> or <span style="font-family:Courier New">Product Type</span> in order to continue uniquely identifying a <span style="font-family:Courier New">Product</span>.

#2 DEFINING FORMS
If you consider FQL as a DSL, then Forms are the Domain on top of which FQL applies.

You can consider a Form also as a Transaction, but it is preferred to call it a Form, because it is an easier concept to grasp by the end user. Almost every internet user has sometime filled out a form, even on paper or an electronic one (generally, web-based). Transactions on the other hand, imply some other concepts that are automatically handled by an Application Base and even though useful to know them, it is not a requirement. Just choose the concept (Form or Transaction) that you feel more comfortable with but please use the word "Form" when comunicating with others. 

##2.1 Simple Form (no references)
~~~~~~
CREATE FORM CUSTOMER (ID         NUMBER NOT NULL UNIQUE, 
                      FIRST NAME TEXT, 
                      LAST NAME  TEXT   NOT NULL,
                      DOC TYPE   TEXT   NOT NULL,
                      DOC NUMBER TEXT   NOT NULL)
            UNIQUE   (DOC TYPE, DOC NUMBER)
~~~~~~

##2.2 Simple Form (with references)
~~~~~~
CREATE FORM ACCOUNTS (ID         NUMBER NOT NULL UNIQUE,
                      CUSTOMER   REFERENCES CUSTOMERS NOT NULL,
                      BALANCE    NUMBER NOT NULL)
~~~~~~

##2.3 Simple Form (with validations)
~~~~~~
CREATE FORM TRANSACTION TYPE (TRANSACTION TYPE      TEXT NOT NULL,
                              IS CREDIT             BOOLEAN NOT NULL)
~~~~~~

(now we define a couple of concepts, to simplify the expression of some conditions)

~~~~~~
 WHEN     TRANSACTION TYPE.IS CREDIT THEN IS CREDIT TRANSACTION.
 WHEN NOT CREDIT TRANSACTION         THEN IS DEBIT  TRANSACTION.
~~~~~~

(note: considering that "NOT" will be a reserved word, would it make sense to allow its usage within an expression ? For example: <span style="font-family:Courier New">WHEN TRANSACTION TYPE.IS <b>NOT</b> CREDIT THEN IS DEBIT TRANSACTION</span>)

~~~~~~
 CREATE FORM TRANSACTIONS (ID                NUMBER NOT NULL UNIQUE GENERATED,
                           EFFECTIVE DATE    DATE,
                           ACCOUNT           REFERENCES ACCOUNTS NOT NULL,
                           TRANSACTION TYPE  REFERENCES TRANSACTION TYPES NOT NULL,
                           AMOUNT            NUMBER NOT NULL)
        WHEN DEBIT TRANSACTION AND AMOUNT > BALANCE IS INVALID
~~~~~~

##2.4 Simple Form (with actions)
(note: maybe we can omit the REFERENCES clause when the data name and form name are the same. For example, EDUCATION LEVEL should be enough and the same meaning as adding the <span style="font-family:Courier New">REFERENCES EDUCATION LEVEL</span> as in the following example).

~~~~~~
CREATE FORM CUSTOMER PROFILE (NAME                     TEXT NOT NULL,
                              EDUCATION LEVEL          REFERENCES EDUCATION LEVEL,
                              INVESTMENT EXPERIENCE    REFERENCES INVESTMENT EXPERIENCE,
                              PROFILE                  REFERENCES PROFILES)
        WHEN EDUCATION LEVEL.SCORE > 5 AND INVESTMENT EXPERIENCE.SCORE > 3 THEN SET PROFILE = (GET PROFILE WITH DESCRIPTION = 'EXPERT')
~~~~~~

#3 CONCEPTS
**Scenario** Each <span style="font-family:Courier New">CUSTOMER</span> can have more than one <span style="font-family:Courier New">ACCOUNT</span> with a certain <span style="font-family:Courier New">BALANCE</span>. When the total amount of the deposits is bigger than 1.000.000, the <span style="font-family:Courier New">CUSTOMER</span> is considered a <span style="font-family:Courier New">VIP CUSTOMER</span>.

~~~~~~
WHEN SUM(CUSTOMER.BALANCE) > 1M THEN IS A VIP CUSTOMER
~~~~~~

Since there is only one possible path, from a <span style="font-family:Courier New">CUSTOMER</span> to a data called <span style="font-family:Courier New">BALANCE</span> then it is not necessary to specify the whole path (<span style="font-family:Courier New">CUSTOMER.ACCOUNTS.BALANCE</span>). Being a 1-to-Many relationship, the <span style="font-family:Courier New">SUM</span> functions transforms a multiple value into a single one. 

#4 A REAL-CASE EXAMPLE WITH ACTIONS
##4.1 Requirements
##4.2 Java Implementation
##4.3 FQL Implementation
#5 MANIPULATING FORMS
