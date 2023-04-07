```
DELIMITER $$

USE `aerogpstrack`$$

DROP PROCEDURE IF EXISTS `query_report_multi`$$

CREATE DEFINER=`root`@`localhost` PROCEDURE `query_report_multi`(ids TEXT, fromdate VARCHAR(20),todate VARCHAR(20))
BEGIN
DROP TEMPORARY TABLE IF EXISTS tmp_track;
CREATE TEMPORARY TABLE IF NOT EXISTS tmp_track(
		    vh_id INT,
		    nopol VARCHAR(100),	
		    tdate DATETIME,
		    sdate DATETIME,
		    speed INT DEFAULT 0,
		    angle INT DEFAULT 0,
		    lat DOUBLE,
		    lng DOUBLE,
		    acc SMALLINT DEFAULT 0,
		    charge SMALLINT DEFAULT 0,
		    batt SMALLINT DEFAULT 0,
		    fcut SMALLINT DEFAULT 0,
		    alarm SMALLINT DEFAULT 0,
		    temp SMALLINT DEFAULT 0,		    
		    poi VARCHAR(100) DEFAULT '',    	
		    gf VARCHAR(100) DEFAULT '',    
		    gf_id INT DEFAULT 0,			    	    		    
		    address VARCHAR(200) DEFAULT ''    		    
		    );
		    


    
/*SET @query = CONCAT('INSERT INTO tmp_track (`vh_id`,`nopol`,`tdate`,`sdate`,`speed`,`angle`,`lat`,`lng`,`acc`,`charge`,`batt`,`fcut`,`alarm`,`poi`,`gf`,`address`) 
	SELECT 
	any_value(`vh_id`) vh_id,
	any_value(`nopol`) as nopol,
	max(`tdate`) as tdate,
	any_value(`sdate`) as sdate,
	any_value(`speed`) as speed,
	any_value(`angle`) as angle,
	any_value(`lat`) as lat,
	any_value(`lng`) as lng,
	any_value(`acc`) as acc,
	any_value(`charge`) as charge,
	any_value(`batt`) as batt,
	any_value(`fcut`) as fcut,
	any_value(`alarm`) as alarm,
	any_value(`poi`) as poi,
	any_value(`gf`) as gf,
	any_value(`address`) as address 
	FROM tracks_report WHERE ', 
	ids," and tdate>='", 
	fromdate ,"' AND tdate<='", todate ,"' group by vh_id");
    PREPARE statement_query FROM @query;
    EXECUTE statement_query;
    DEALLOCATE PREPARE statement_query;*/
    
    /*
    
SET @query = CONCAT('INSERT INTO tmp_track (`vh_id`,`nopol`,`tdate`,`sdate`,`speed`,`angle`,`lat`,`lng`,`acc`,`charge`,`batt`,`fcut`,`alarm`,`poi`,`gf`,`address`) 
	SELECT 
	any_value(`vh_id`) vh_id,
	any_value(`nopol`) as nopol,
	max(`tdate`) as tdate,
	any_value(`sdate`) as sdate,
	any_value(`speed`) as speed,
	any_value(`angle`) as angle,
	any_value(`lat`) as lat,
	any_value(`lng`) as lng,
	any_value(`acc`) as acc,
	any_value(`charge`) as charge,
	any_value(`batt`) as batt,
	any_value(`fcut`) as fcut,
	any_value(`alarm`) as alarm,
	any_value(`poi`) as poi,
	any_value(`gf`) as gf,
	any_value(`address`) as address 
	FROM tracks_report_backup WHERE ', 
	ids," and tdate>='", 
	fromdate ,"' AND tdate<='", todate ,"' group by vh_id");
    PREPARE statement_query FROM @query;
    EXECUTE statement_query;
    DEALLOCATE PREPARE statement_query;*/


	-- &pos.Id, &nopol, &pos.Tdate, &pos.Speed, &pos.Angle, &pos.Lat, &pos.Lng, &pos.Acc, &pos.Charger, &pos.Batt, &pos.Alarm, &pos.Address, &pos.Poi, &pos.Gf)

	SELECT 
	ANY_VALUE(t.id) vh_id,
	ANY_VALUE(v.nopol) AS nopol,
	MAX(t.tdate) AS tdate,
	ANY_VALUE(t.speed) AS speed,
	ANY_VALUE(t.angle) AS angle,
	ANY_VALUE(t.lat) AS lat,
	ANY_VALUE(t.lng) AS lng,
	ANY_VALUE(t.acc) AS acc,
	ANY_VALUE(t.charge) AS charge,
	ANY_VALUE(t.batt) AS batt,
	-- any_value(t.fcut) as fcut,
	ANY_VALUE(t.alarm) AS alarm,
	ANY_VALUE(t.address) AS address,
	ANY_VALUE(t.poi) AS poi,
	ANY_VALUE(t.gf) AS gf
	 FROM positions AS t LEFT JOIN vehicle AS v ON t.id=v.id GROUP BY t.id;
         DROP TEMPORARY TABLE tmp_track;
		
END$$

DELIMITER ;
```