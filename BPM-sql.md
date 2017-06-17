##  /* creating database Bloomberg Process Management */
 create database bpm;


## /* creating Tables */


CREATE TABLE currency (
  CURRENCY_ISO_CODE varchar(10) NOT NULL,
  DEALS_COUNT int(50) DEFAULT NULL,
  CURR_ISO_MAP_ID int(20) NOT NULL AUTO_INCREMENT,
  PRIMARY KEY (CURR_ISO_MAP_ID)
);

CREATE TABLE `deals_csv_import_accepted` (
  `DEAL_UNIQUE_ID` int(20) NOT NULL,
  `ORDER_CURR_ISO` varchar(50) DEFAULT NULL,
  `RECIPIENT_CURR_ISO` varchar(50) DEFAULT NULL,
  `DEAL_TIMESTAMP` date DEFAULT NULL,
  `DEAL_AMT_IN_ORDER_CURR_ISO` decimal(10,2) DEFAULT NULL,
  `FILE_NAME` varchar(50) DEFAULT NULL,
  PRIMARY KEY (`DEAL_UNIQUE_ID`)
)

CREATE TABLE `deals_csv_import_rej` (
  `DEAL_UNIQUE_ID` int(20) DEFAULT NULL,
  `ORDER_CURR_ISO` varchar(50) DEFAULT NULL,
  `RECIPIENT_CURR_ISO` varchar(50) DEFAULT NULL,
  `DEAL_TIMESTAMP` date DEFAULT NULL,
  `DEAL_AMT_IN_ORDER_CURR_ISO` decimal(10,2) DEFAULT NULL,
  `FILE_NAME` varchar(50) DEFAULT NULL
) 

CREATE TABLE `deals_csv_import_temp` (
  `DEAL_UNIQUE_ID` int(20) DEFAULT NULL,
  `ORDER_CURR_ISO` varchar(50) DEFAULT NULL,
  `RECIPIENT_CURR_ISO` varchar(50) DEFAULT NULL,
  `DEAL_TIMESTAMP` date DEFAULT NULL,
  `DEAL_AMT_IN_ORDER_CURR_ISO` decimal(10,2) DEFAULT NULL,
  `FILE_NAME` varchar(50) DEFAULT NULL
)

CREATE TABLE `deals_per_curr_count` (
  `ORDER_CURR` varchar(45) NOT NULL,
  `DEAL_COUNT` varchar(45) DEFAULT NULL,
  PRIMARY KEY (`ORDER_CURR`)
) 

##  /* creating procedure */


  `PROCEDURE processImportedCsvRecords(IN fileName varchar(45))
  BEGIN
        -- Declare a variable
	Declare error1602 Varchar(1) default 'N' ;

	-- Insert record in deals_csv_import_accepted table
	BEGIN 
		DECLARE CONTINUE HANDLER FOR 1062 SET error1602 = 'Y';
		INSERT IGNORE INTO deals_csv_import_accepted (DEAL_UNIQUE_ID,ORDER_CURR_ISO,RECIPIENT_CURR_ISO,DEAL_TIMESTAMP,DEAL_AMT_IN_ORDER_CURR_ISO, FILE_NAME)
		SELECT DEAL_UNIQUE_ID,ORDER_CURR_ISO,RECIPIENT_CURR_ISO,DEAL_TIMESTAMP,DEAL_AMT_IN_ORDER_CURR_ISO,fileName
		FROM deals_csv_import_temp ORDER BY DEAL_UNIQUE_ID,fileName,ORDER_CURR_ISO,RECIPIENT_CURR_ISO,DEAL_TIMESTAMP,DEAL_AMT_IN_ORDER_CURR_ISO;   
	END;

    -- Insert duplicate/rejected record in deals_csv_import_rej table
	BEGIN
		INSERT INTO deals_csv_import_rej (DEAL_UNIQUE_ID,ORDER_CURR_ISO,RECIPIENT_CURR_ISO,DEAL_TIMESTAMP,DEAL_AMT_IN_ORDER_CURR_ISO, FILE_NAME)
		SELECT  temp.DEAL_UNIQUE_ID,temp.ORDER_CURR_ISO,temp.RECIPIENT_CURR_ISO,temp.DEAL_TIMESTAMP,temp.DEAL_AMT_IN_ORDER_CURR_ISO,fileName
		FROM    deals_csv_import_temp temp
		WHERE   NOT EXISTS
		(
			SELECT  null 
			FROM    deals_csv_import_accepted acptd
			WHERE   acptd.DEAL_UNIQUE_ID = temp.DEAL_UNIQUE_ID
			and temp.ORDER_CURR_ISO = acptd.ORDER_CURR_ISO
			and temp.RECIPIENT_CURR_ISO = acptd.RECIPIENT_CURR_ISO
			and temp.DEAL_TIMESTAMP = acptd.DEAL_TIMESTAMP
			and temp.DEAL_AMT_IN_ORDER_CURR_ISO = acptd.DEAL_AMT_IN_ORDER_CURR_ISO        
			ORDER BY acptd.DEAL_UNIQUE_ID,acptd.ORDER_CURR_ISO,acptd.RECIPIENT_CURR_ISO,acptd.DEAL_TIMESTAMP,acptd.DEAL_AMT_IN_ORDER_CURR_ISO
		);       	
	END;

    -- Insert/Update deals_curr_count table
	BEGIN
		-- INSERT IGNORE INTO deals_per_curr_count (ORDER_CURR,DEAL_COUNT)
		-- SELECT distinct ORDER_CURR_ISO, count(ORDER_CURR_ISO) from bpm.deals_csv_import_accepted 
		-- group by ORDER_CURR_ISO;      	
	END;

 
END`