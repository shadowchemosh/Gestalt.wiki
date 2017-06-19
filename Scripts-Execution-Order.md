This execution order is not exactly 0.6.  There are some edits over 0.6 that will not match 1.0:

cHelpS2G	First	1	00001	1-00001	Delete BAB and Saves tags from class

cS2Gestalt	First	1	00001	1-00001	Add Gestalt.Level (used by cHelpS2G-2-00003)

cS2GClasPi	First	1	00010	1-00010	Push BAB and Saves; Saves bonus both good; HD bonus calc; attribute bonuses; calc starting wealth

cS2Gestalt	First	1	00200	1-00200	Adjust VMC levels

cHelpS2G	Pre-levels	2	00003	2-00003	Set hero HD based on number of Gestalt levels

cHelpS2G	Levels	3	19997	3-19997	Clear BAB and Saves from class fields

cS2GClasPi	Levels	3	19999	3-19999	Calc level BAB and Saves and write to Class

cS2GClasPi	Levels	3	20000	3-20000	Clear BAB and Saves from selected classes

cS2Gestalt	Post-levels	4	00010	4-00010	Adjust hero level count down by 2

cS2GClasPi	Post-attributes	7	10001	7-10001	Calculate skill points this level and skill bonus

cS2GClasPi	Post-attributes	7	10002	7-10002	Zero out chosen classes fields

cS2Gestalt	Post-attributes	7	15000	7-15000	Remove skill points from pool

cS2GClasPi	Post-attributes	7	15005	7-15005	Add skill points to pool

cS2Gestalt	Post-attributes	7	15010	7-15010	<commented out>

cS2GClasPi	Final Phase	8	00100	8-00100	Add Favored Class Bonuses (only first copy)

cS2GClasPi	Final Phase	8	999999999	8-999999999	Add selected Classes tags
