**_HolonType_**:
* _id MAPId -- a unique identifier for this Holon Type
* name -- String the type name
* createdBy -- String
* createdTimestamp Timestamp -- 
* state (active, inactive) -- enumerated value
* previousVersion HoloType

_**HRelType**_ -- Holon Relationship Type
* _id MAPId -- a unique identifier for this Holon Relationship Type
* rename String name for the relationship independent of direction 
* fromHolonType HolonType
* toHolonType HoloType
* fromToRoleName String -- what role does the toHolonType play with respect to the fromHolonType
* toFromRoleName String -- what role does the fromHolonType play with respect to the toHolonType
* relSemantics RelationshipSemantics-- 

