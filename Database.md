	1. Config:
		a. MAX_CAPACITY
		b. GROW_PACE
	2. UserInfo:
		a. uuid
		b. username
		c. avatar_url
		d. gender
		e. age
		f. location: {city, state, country, language}
		g. deleted
		h. created_timestamp
		i. modified_timestamp
	3. Element:
		a. Type: BEAN/LEAF
		b. Eid
		c. ElementName
		d. Description
		e. Difficulty
		f. PicUrl
	4. Composition:
		a. Type: COFFEE/TEA
		b. Cid
		c. CompositionName
		d. Description
		e. Difficulty
		f. PicUrl
		g. RequiredElements: JSON <Eid, Count>
	5. UserProfile:
		a. Uuid: uuid_xxxx
		b. USER_BASIC: JSON [ 
 			     {"lastLogin": timestamp},
			     {"lastCapacity": Map<eid, count>}, 
			     // (currentTimestamp - lastLogin) * GROW_PACE  + lastCapacity
			     {"credit": number}   ]
		c. USER_ELEMENT: JSON [
      			     {"eid": "eid_xxx", "count": number},
      			     {"eid": "eid_yyy", "count": number}    ]
		d. USER_COMPOSITION: JSON [
      			     {"cid": "cid_xxx"},
      			     {"cid": "cid_yyy"}    ]
	6. UserEvent:
		a. id
		b. iuid
		c. type: LOGIN/LOGOUT/CLICK
		d. target
		e. timestamp