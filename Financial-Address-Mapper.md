### Reference Links
1. API specification [link](../blob/draft/api/g2p-mapper.yaml)
2. Discussion [thread](https://github.com/G2P-Connect/.github/discussions) 

### Overview
1. Enable standardising linking, unlinking, update and status check capabilities between G2P enabling DPGS/Products/Systems.
2. Beneficiary identifier can be of national id, national id tokens, mobile number, email id, virtual payment ids, user id's etc that are supported by underlying payment processing/rails platforms. <br>
3. Country operational model shall decide the entity that manages one or more ID to Account Mapper registries.

### Interface List

| Interface ID | End Point | Description | 
| ------------ | --------- | ----------- |
| FAMAP-001 | /mapper/link | Linking id / fa to mapper registry | 
| FAMAP-002 | /mapper/on-link | Linking status info through callback end point | 
| FAMAP-003 | /mapper/update | Updating fa or scheme details to mapper registry|
| FAMAP-004 | /mapper/on-update | Update response through callback end point |
| FAMAP-005 | /mapper/unlink | Unlinking id from mapper registry | 
| FAMAP-006 | /mapper/on-unlink | Unlinking response through callback end point | 
| FAMAP-007 | /mapper/resolve | Resolve fa / beneficiary id to a store of value | 
| FAMAP-008 | /mapper/on-resolve | Resolve response through callback end point | 
| FAMAP-009 | /mapper/status | Status check using transaction_id or individual reference_id(s) | 
| FAMAP-010 | /mapper/on-status | Status check response through callback end point | 


![](https://github.com/G2P-Connect/specs/blob/draft/docs/images/draw.io/interface-fa-mapper.drawio.png)
