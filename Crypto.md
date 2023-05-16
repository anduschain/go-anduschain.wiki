# VRF
### JSON-RPC
1. VRF Key Generation (use ECDSA P256)  
   method: deb_genVrfKey  
   params: []  
   result: private key for VRF  
  
2. Generate VRF index & Proof  
   method: deb_vrfProof  
   params: [ "message" ]  
   result:  
    &ensp;{  
    &emsp;"Index": "hexa string of random index",  
    &emsp;"Proof": "hexa string of proof",  
    &emsp;"X": X value of PublicKey,  
    &emsp;"Y": Y value of PublicKey  
    &ensp;}  
  
3. Verification of VRF (Get index)  
   method: "deb_vrfVerify"  
   params:  
    &ensp;[  
    &emsp;"message",  
    &emsp;"hexa string of proof",  
    &emsp; X value of PublicKey,  
    &emsp;Y value of PublicKey  
    &ensp;]  
  result: hexa string of random index
### SmartContract  
 Will be supported by Ulsan Hard Fork  
  
#  
# ZkSNARK
### SmartContract
 refer to [Zokrates](https://zokrates.github.io/)  