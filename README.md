# lab5
Lab 05 Viva: Proof-of-Work Search with Three Different Headers
Name: Shahmeer Sameer

Semester: 8th

Registration No: 132251130

Course: Introduction to Blockchain

Platform: Kali Linux (VMware)

Summary of the Practical
In this lab I created solution.py in ~/blockchain-labs/lab05 on Kali Linux and ran a small local Proof-of-Work puzzle. The program builds a block header (height 7, previous_hash abc123 and the data string), then increases a nonce from zero and hashes the header with SHA-256 until the digest starts with the required number of zero hexadecimal characters. My results were: difficulty 1, nonce 47 (48 attempts, 0.003s); difficulty 2, nonce 161 (162 attempts, 0.003s); difficulty 3 with C-010, nonce 233 (234 attempts, 0.004s); difficulty 3 with C-011, nonce 4721 (4722 attempts, 0.073s); difficulty 3 with C-012, nonce 1278 (1279 attempts, 0.018s); and difficulty 4, nonce 54708 (54709 attempts, 0.824s). In every run the hash changed completely when the data was edited but the old nonce was kept, and the program printed PASS.

Viva Questions and Answers
Q1. What is Proof of Work?

Answer: Proof of Work is a consensus method in which a block producer must find a nonce that makes the block hash satisfy a public difficulty condition. Finding the nonce needs many hash attempts, so it costs computational work, and this makes it expensive to rewrite blocks.

Q2. Why is verification cheaper than discovery?

Answer: Verification hashes only one candidate: the header with the given nonce. Discovery may need to hash thousands of nonces before one satisfies the target. In my run at difficulty 4 the miner tried 54,709 nonces, but anyone can check the result with a single SHA-256 calculation.

Q3. What is a nonce?

Answer: A nonce (number used once) is a field in the block header that the miner is free to change. Each new nonce gives a completely different hash, so the miner keeps increasing it until the hash meets the difficulty requirement.

Q4. How is difficulty defined in this lab?

Answer: Difficulty d means the SHA-256 digest must begin with d zero hexadecimal characters. Each hex character has 16 possible values, so each extra zero makes a valid hash about 16 times rarer. This is a simplified target, not Bitcoin's real numeric target.

Q5. What did your difficulty series show?

Answer: Attempts grew with difficulty: 48 at d=1, 162 at d=2, between 234 and 4,722 at d=3, and 54,709 at d=4. On average higher difficulty needs more work, which matches the expected factor of about 16 per extra zero.

Q6. Why did the three difficulty-3 runs give different attempts?

Answer: The search is probabilistic. Changing the data (C-010, C-011, C-012) changes every candidate hash, so the winning nonce appears at a different point each time: 234, 4,722 and 1,279 attempts. A single easy run can even take longer than a harder one, so we compare averages, not single trials.

Q7. What was the required extension?

Answer: A new --data command-line option was added so the same miner can be run with three different header values at difficulty 3. I ran it with issue certificate C-010, C-011 and C-012 and recorded the nonce and attempts for each instead of rerunning identical inputs.

Q8. What happens if block data changes but the old nonce is reused?

Answer: The digest changes completely. In my output the line CHANGED DATA WITH OLD NONCE never started with the required zeros, so the block becomes invalid. The miner would have to redo the whole search, which is why Proof of Work protects blocks from tampering.

Q9. How does previous_hash connect blocks?

Answer: The previous_hash field is part of the header that is hashed. If a parent block changes, its hash changes, so the child's puzzle input changes and its nonce no longer works. An attacker would have to redo the work for every following block.

Q10. Why do real networks adjust difficulty?

Answer: Total mining power changes over time. Networks adjust difficulty to keep the average block time stable, for example about 10 minutes in Bitcoin. More hash power leads to higher difficulty.

Q11. Does this lab prove Bitcoin security?

Answer: No. It is a tiny local analogy. It omits real consensus rules, network propagation, Bitcoin's target encoding, economics and adversarial computing power. The CPU time measured here is also not equal to real network energy cost.

Q12. What error did you face during the lab?

Answer: The cp command failed with "No such file or directory" because Lab_05_Solved_Python_Code.py was not in Kali's Downloads folder (only the Lab 01 files were there). Because solution.py was not created, every python3 command also failed. I checked with ls ~/Downloads, then created solution.py directly in the terminal with a cat heredoc, and all runs passed.

Conclusion
The practical showed that finding a valid nonce needs many SHA-256 attempts while checking it needs only one, that each extra leading zero makes the puzzle much harder on average, and that the search is probabilistic. Editing block data with an old nonce breaks the hash, which is how Proof of Work makes tampering expensive. This is only an educational model and not a measure of Bitcoin's real security.
