An incomplete list of the commands to create the necessary database tables:

    CREATE TABLE Card (card_id MEDIUMINT UNSIGNED NOT NULL AUTO_INCREMENT, sn BIGINT(20) UNSIGNED, unique_id VARCHAR(21), PRIMARY KEY (card_id));
    CREATE TABLE People (person_id MEDIUMINT UNSIGNED NOT NULL AUTO_INCREMENT, person_name VARCHAR(100) NOT NULL, PRIMARY KEY (person_id));
    CREATE TABLE Card_Notes (sn BIGINT(20) UNSIGNED, date_time VARCHAR(20), note VARCHAR(1000), note_id SMALLINT(6) NOT NULL AUTO_INCREMENT, person_id MEDIUMINT UNSIGNED, PRIMARY KEY (note_id));