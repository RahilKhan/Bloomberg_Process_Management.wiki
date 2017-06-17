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
