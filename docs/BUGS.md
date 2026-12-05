## BUG-001: Lost update on concurrent debits

Date Found: 05-12-26 (Tested manually using two open database windows in DBeaver)
What Happened: Two ₹300 withdrawals ran at the exact same time on an account with ₹500. Both went through, leaving ₹200 instead of blocking the second one—meaning ₹300 went missing.
Steps to Repeat: <paste your exact steps and results from Part 1>
Why It Happened: <explain the cause in simple words, e.g., both requests read the ₹500 balance at the same time before either could update it>
How We Fixed It: <paste Part 2 steps and what happened when the second request had to wait>
Other Option We Looked At: <describe the Part 3 conditional update and why you chose or skipped it>
How We Prevent This Later: Automated test for simultaneous withdrawals coming in Sprint 4.