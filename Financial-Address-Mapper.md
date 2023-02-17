### Reference Links
1. API specification [link](../blob/draft/api/g2p-mapper.yaml)
2. Discussion [thread](https://github.com/G2P-Connect/.github/discussions) 

### Overview
1. G2P Connect enables social protection systems to initiate payment disbursement instruction using financial account/address identifiers that is mapped to an individual identifier
2. Beneficiary identifier can be of national id, national id tokens, mobile number, email id, virtual payment ids, user id's etc that are supported by underlying payment processing/rails platforms. <br>
3. Country operational model shall decide the entity that manages one or more ID to Account Mapper registries.
4. These APIs enable standradizing linking, unliking, status check capabilities between G2P enabling DPGS/Products.
     

### Interface List

| Interface ID | End Point | Description | 
| ------------ | --------- | ----------- |
| FAMAP-001 | /g2p/mapper/link |  Linking id / fa to mapper registry | 
| FAMAP-002 | /g2p/mapper/update | Updating fa or scheme details to mapper registry|
| FAMAP-003 | /g2p/mapper/unlink | Unlinking id from mapper registry | 
| FAMAP-004 | /g2p/mapper/resolve | Resolve payment address to store of value using either fa's or beneficiary_id | 
| FAMAP-005 | /g2p/mapper/status | link status lookup using either payee_fa or transaction_id | 


![](https://github.com/G2P-Connect/specs/blob/draft/docs/images/draw.io/interface-mapper.drawio.png)
