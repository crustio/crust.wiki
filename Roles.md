There are three roles in Crust network: validator, candidate, and guarantor.

## Validator
Validators responsible for block generation based on [BABE&GRANDPA algorithm](https://wiki.polkadot.network/docs/en/learn-consensus). In the meanwhile, validator are also storage providers. Following are some basic requirements for validators:
- Keep online and responsive 24/7. Any behavior such as offline or absent of consensus will be stashed.
- Storage provider. **The storage capacity of one validator will determine the upper limit of the staking capacity of it.**

## Candidate
Candidates also act as storage providers. In each era, candidates will run for a validator election based on [Phragmen algorithm](https://arxiv.org/pdf/1611.08826.pdf). Following are some basic requirements for candidates:
- Keep online and responsive 24/7. Any behavior such as offline or absent of consensus will be stashed.
- Storage provider. **The storage capacity of one candidate will determine the upper limit of the staking capacity of it.**

## Guarantor
Unlike candidate and validator, guarantor only need a Crust wallet and some CRUs to staking and get reward back.