##  /* creating database Bloomberg Process Management */
 create database bpm;


## /* creating Tables */


CREATE TABLE `currency` (
  `CURRENCY_ISO_CODE` varchar(10) NOT NULL,
  `DEALS_COUNT` int(50) DEFAULT NULL,
  `CURR_ISO_MAP_ID` int(20) NOT NULL AUTO_INCREMENT,
  PRIMARY KEY (`CURR_ISO_MAP_ID`)
);


