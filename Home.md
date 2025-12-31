Welcome to the flashtetherusdt wiki!
<img width="661" height="664" alt="erasebg-transformed" src="https://github.com/user-attachments/assets/c1e35498-fe65-491a-ae9d-29d7f8756fde" />



FlashTetherUSDT Wiki !

- Welcome — this wiki brings together the project structure, usage instructions, testing and deployment steps, security guidance, and contribution processes in one place. You can get started quickly below or jump to the relevant section.

- Hoş geldiniz — bu wiki proje yapısını, kullanım talimatlarını, test ve deploy adımlarını, güvenlik rehberini ve katkı süreçlerini tek bir yerde toplar. Aşağıdan hızlıca başlayabilir veya ilgili bölüme atlayabilirsiniz.

Overview
• 	Project: FlashTetherUSDT — TRC20 token with advanced lock, batch airdrop, and owner controls.
• 	Purpose: Safe token issuance and controlled distributions with long-term lock support and CI/CD deployment.
• 	Key properties: 6 decimals; mint/burn; transferWithLock; mintWithLock; batchAirdrop (min 6 recipients); reentrancy guard; emergency TRX withdraw.

Repository Structure
• 	contracts/ — Solidity sources (,  for tests).
• 	migrations/ — TronBox migration scripts (, , ).
• 	test/ — Automated test scripts ().
• 	.github/workflows/ — CI workflows for Shasta and Mainnet (manual approval).
• 	tronbox.js — TronBox network config.
• 	package.json — NPM scripts for compile, migrate, test.
• 	deploy_and_test.sh — Convenience script to push, set secrets, deploy to Shasta and run lock test.

Quick Start
1. 	Prerequisites: Node 16+, npm,  CLI authenticated, TronBox (or use ), Shasta testnet TRX for deployer.
2. 	Clone and install:
• 	
• 	
• 	
3. 	Compile:
• 	
4. 	Testnet deploy (Shasta):
• 	
5. 	Run automated lock test:
• 	

Testing Notes
• 	Short-lock test: Use  (MIN_LOCK_SECONDS = 60) to validate  and  without waiting months.
• 	Production lock: Original contract uses . Revert test-only changes before mainnet.
• 	Manual checks: Verify , , , ,  events on explorer. Test multisig owner flows where applicable.

Deployment and CI
• 	Testnet workflow:  — manual dispatch, uses secrets  and .
• 	Mainnet workflow:  — uses GitHub environment  to require manual approval by reviewers.
• 	Secrets: Add  and  in GitHub → Settings → Secrets and variables → Actions. Do not commit private keys.

Security and Operational Guidelines
• 	Multisig owner: Use a multisig address for  to avoid single-key risk.
• 	Private key handling: Never commit or log private keys. Use GitHub Secrets and secure key management.
• 	Symbol caution: Using  may cause brand or legal issues; consider a unique symbol.
• 	Audit: Obtain independent security audit before mainnet deployment.
• 	Post-deploy: Perform small sanity transactions, verify on-chain source code, and document owner procedures.

Contribution and Governance
• 	Branches: Use feature branches and PRs targeting .
• 	Code style: Keep Solidity at  for this repo; follow existing patterns for SafeMath and reentrancy guards.
• 	Reviews: Require at least one reviewer for merges to . For mainnet deploys, require environment approvers.

FAQ
• 	How to revert test lock to production? Edit  to set , remove test migration or keep it on a separate branch, then commit and tag.
• 	Where are artifacts after compile?  (TronBox output).
• 	How to run tests locally?  then  with  env set.

Next Steps
• 	Tag a release after tests and audit:  and push tags.
• 	Configure GitHub  environment with required reviewers.
• 	When ready, run the mainnet workflow and approve via the GitHub Actions environment.