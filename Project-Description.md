# Backend services

The backend has these main tasks:

 - Handling the vote interval
 - Register votes
 - Guaranteeing that one person can only vote once
 - Votes can only be registered in the specified time interval
 - Running simulation
   (https://en.wikipedia.org/wiki/Ring_signature) which provides anonymity for each voter securing the election's anonim and confidential rule of an election in a liberal democracy. (No rigged elections Liddle Donny, since all the elections can be verified quickly)
 - Fill the DB with dummy data

# Voting 
## Simulation
 - Voters can choose from a party (DEM/REP) with a 65% voting participation (voting participation rate in the US of the 2020 presidential elections)
 
 - Only counts the popular vote (I hate the electorate system)
 - To ensure the authenticity of the votes, each vote is signed with an [RSA-based ring signature]
