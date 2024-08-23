# The January 17 Attacks
On January 17, 2024, The Gangs Server was hacked and raided. It was the only successful raid in The Gangs Server so far that wasn't a mention raid and it changed The Gangs Server forever. Let's investigate how this happened.

It's a cold january day on January 17, 2024 and everything looks like it's going good, but that couldn't be any further from the truth. Around 8 PM ET on January 17, 2024, something strange started happening. Invite links from the API started returning unusual and incorrect details, so this set off a very big red flag. All invite links generated before December 20, 2023 were terminated in a attempt to lessen the impact and  to give time to investigate. While invite links were being shut down, members in The Gangs Server started receiving message requests from people that look like they are in The Gangs Server but they're not. The messages usually consists of racial slurs or an attachment. These are called ghost members - users that look like they're in a server but they've never actually joined it.

After these two incidents started about 2 minutes apart, The Gangs Server Security dashboard was breached and hacked. They altered join security measures to let in hundreds of spam accounts in and tried to destroy the WHOIS infostructure. 

### The Turn Of The Tide
The attackers lost access to the dashboard 3 minutes after they breached it and all 763 spam accounts were banned 5 minutes after they joined. Their IP addresses were logged and blacklisted and The Gangs Server went under lockdown. 

## How Did This Happen?
But how did this happen? How were the attackers able to breach one of the most secure Discord servers on the platform? That's what we're looking to answer today.

> [!NOTE]
> **This was a massive DDOS attack. It's peak was at 9:28 PM ET, when it reached over 50 million requests per second. Most average DDOS attacks attacks stay below 50,000 requests per second**

Looking back to the API requests on January 17, 2024, we can see that the attackers made over 141,000,000 requests from various different proxies to The Gangs Server WHOIS API. This was a severe DDOS attack. The Gangs Server planned to switch the core infrastructure on January 24, 2024 to Discadia due to security concerns like these, but the change wasn't quite done yet. By flooding The Gangs Server with requests and intercepting members connections, they spoofed invite links, they created ghost members, and they breached the security dashboard and raided.

### The Attacker's Motive
The motive to this attack is still unknown. We don't know why the attackers decided to attack The Gangs Server that day, but it's thought that they are located in China. Their IP address points to China along with their profile and other key credentials.