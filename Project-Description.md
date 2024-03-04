# Backend services

The backend has these main tasks:

 - Handling the vote interval
 - Register votes
 - Guaranteeing that one person can only vote once
 - Votes can only be registered in the specified time interval
 - Running simulation
   (https://en.wikipedia.org/wiki/Ring_signature) which provides anonymity for each voter securing the election's anonim and confidential rule of an election in a liberal democracy. (No rigged election claims for Liddle Donny, since all the votes can be verified quickly)
 - Fill the DB with dummy data

# Voting 
## Simulation
 - Voters can choose from two parties (DEM/REP) with a 65% voting participation (voting participation rate in the US of the 2020 presidential elections)
 - Only counts the popular vote (I hate the electorate system)
 - To ensure the authenticity of the votes, each vote is signed with an [RSA-based ring signature] 
 - On average popular votes in the US are pretty close to 50-50% usually with a democrat majority. 

## Infrastructure

### Blockchain Alternative
For the voting part, Monerolike blockchain could be utilized, where every voter has 1 NFT (Non-Fungible Token) default, which gets spent after the voter votes.
Since this app would be really implementation heavy we will be using only an sqlite database to store the information. To prevent a person from voting multiple times, after voting the server will switch a boolean value to true. 
The signature ring size will be 8. Ring members will be selected from the different states to ensure maximum anonymity.

The voters must use the web interface to vote. (If we did the blockchain, a crypto wallet must be assigned tied to their ID number, access it through MetaMask and do the vote with which they would spend their coin ensuring 1 voter/voter since monero handles the two times spending problem, pretty slowly but handles it...). 

Monero is a good solution for the task, since its writing and reading speed is fast, hides true addresses and utilizes ring signatures to anonymize transactions.

States with the highest headcount (Florida, Texas, California, New York, etc.) will need the most working nodes while the middle of the US might only get 3 or 4.

### Implementation

The version which will be implemented is with an sqlite database, where voters will be assigned an RSA key pair and stored in the db (Could not find open source and easy to use and easy to setup PKI tool which could handle RSA certificates and keys).

After the user submits his/her vote, the backend chooses 8 random voters from the db and sign the vote with their RSA key-pairs, then the voter who voted the `voted` field set to true. (To prevent the same person to vote multiple times)




