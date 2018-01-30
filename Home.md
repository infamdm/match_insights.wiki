Welcome to the match_insights wiki!
select * from c_party_emo;
select * from c_party_emi;

select consolidation_ind from c_party;
update c_party set CONSOLIDATION_IND = 4 where rowid_object >= 1;


select * from c_party;


select rowid_object,'party',name from c_party;


-- LOAD THE DATA STEP1
insert into c_party_emi(SOURCE_KEY,source_name,FILE_NAME,person_name)   select rowid_object,'party','SampleFile',name from c_party;
-- RUN THE API against the below rule set
SELECT match_set_name from c_repos_match_set;
SELECT * from c_repos_match_set;
-- Get the 
-- Check the sample record in the emi table;
select * from c_party_emi;
 -- Update the consolidation ind to 4 as MDM can't pickup the record for non 4;
 
-- 
--select bo.rowid_object,bo.name,emo.rowid_object_matched,emi.person_name,emo.ROWID_MATCH_RULE,emo.RULE_NO from c_party_emo emo
--right join c_party bo on bo.rowid_object = emo.source_key
--join C_REPOS_MATCH_RULE mr on mr.rowid_match_rule = emo.rowid_match_rule
--join c_party_emi emi on emi.SOURCE_KEY = emo.SOURCE_KEY;
--join c_repos_match_set ms on ms.rowid_match_set = mr.ROWID_MATCH_SET ;


select emo.source_key,bo.rowid_object from c_party emo
left join c_party bo on bo.rowid_object = emo.ROWID_OBJECT_MATCHED
left join c_party_emi emi on emi.SOURCE_KEY = emo.SOURCE_KEY;


-- Insert a record which shouldn't match with base object
insert into C_PARTY_EMI (SOURCE_KEY,SOURCE_NAME,FILE_NAME,PERSON_NAME) values (333,'party','SampleFile','Reddy');


-- Prepare a query to see the all inputs records and find the matches if any.
select emi.source_key,emo.rowid_object_matched,emo.ROWID_MATCH_RULE,emo.RULE_NO from c_party_emi emi
left join c_party_emo emo on emo.source_key = emi.source_key;

SELECT
    emi.source_key as I_source_key,
    emo.rowid_object_matched,
--    mr.rowid_match_set,
    ms.match_set_name,
    emo.rowid_match_rule,
    mr.match_purpose_str,
    emo.rule_no,
    emi.person_name as I_name,
    bo.name as O_name
FROM
    c_party_emi emi
    LEFT JOIN c_party_emo emo ON emo.source_key = emi.source_key
    LEFT JOIN c_party bo ON bo.rowid_object = emo.rowid_object_matched
    LEFT JOIN c_repos_match_rule mr ON mr.rowid_match_rule = emo.rowid_match_rule
    LEFT JOIN c_repos_match_set ms ON ms.rowid_match_set = mr.rowid_match_set;