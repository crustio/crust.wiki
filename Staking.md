In staking, you can be either a guarantor or a validator.
As a guarantor, you can guarantee one or more (up to 16) validator candidates that you trust to help you earn rewards in CRUs. 

A validator node is required to be responsive 24/7, perform its expected duties in a timely manner, and avoid any slashable behavior. You can check the validator guide page in *future release*.

## GPoS(Guaranteed Proof of Stake)

> Now, GPoS in Alphanet for guarantor is not the final effect, you can find the known issue here

Crust uses **GPoS(Guaranteed Proof of Stake)** as its mechanism for selecting the validator set. to maximize chain security. Actors who are interested in maintaining the network can run a validator node. At genesis, Crust will have a limited amount of slots available for these validators, but this number will grow over time to over one thousand.

The system encourages CRU holders to participate as guarantors. Guarantors may back up to 16 validators as trusted validator candidates.

Validators assume the role of producing new blocks in BABE, validating parachain blocks, and guaranteeing finality. Guarantors can choose to back select validators with their stake.

### Valid Stakes

GPoS limited validators' stakes according to the formula below:

```
v_stake_limit = v_workload * (total_CRUs * 50%) / total_workload
```

> `v_stake_limit` means the stake limit of validator, `v_workload` means the storage amount of validator, `total_CRUs` means the total issurance, `total_workload` means the total storage amount

The stake limitation will convert into `valid stakes` in both *Validator* and *Guarantor*. This will be used for the reward calculation.

Based on the stake limitation, GPoS contains 2 types of checking mechanism

### Active Checking

Active Checking will decided the `valid stakes` in your ledger and happens on several actions, these actions are like the actions in Polkadot's *[NPoS](https://wiki.polkadot.network/docs/en/learn-staking)* mechanism, which contains 4 actions:

- Bonded

    Both (wanna be) `validator` and (wanna be) `guarantor` can bond stakes from their `stash` account, this action won't do any active checking.
- Bond Extra

    Bond Extra will do active checking on `validator`, it will judge if the extra stake exceeds the stake limit.  
    For example, if the validator's stake limit is 5000 CRUs, he already bonded 2000 CRUs, then he can *MAX* add 3000 CRUs.
- Validate

    If a bonded controller want to be a *Validator*, Active Checking will check if his stake limit >= 0.
- Guarantee

    Guarantee's checking is a little bit complex, it contains 3 types of checking, and:
    > `g_vote_stakes` is guarantor's voting stakes, `v_stake_limit` is validator's stake limit, `v_own_stakes` is validator's own bonded stake, `v_remain_stakes = v_stake_limit - v_own_stakes`, means validator's remain stakes, `g_old_vote_stakes` is the former `g_vote_stakes`.

  - **Add new guarantee**: if `g_vote_stakes` <= `v_remain_stakes`, add directly; else, `g_vote_stakes` = `v_remain_stakes`. Specially, if `v_remain_stakes = 0`, the adding will failed.
  - **Update guarantee**: if `g_vote_stakes` < `g_old_vote_stakes` update directly; if `g_vote_stakes` > `g_old_vote_stakes`: first of all, it will judge the `v_remain_stakes` like *add new guarantee* does; if `v_remain_stakes > 0`, it will change the sequence of this validator's guarantor, push it into last(sequence will influent **Passive Checking**).
  - **Delete guarantee**: Just delete it(including validator's guarantor, guarantor and guarantee relationship).

    There is an example shows the `guarantee` action:

    If there is a guarantee map shows below:

    | Name | Role      | Bonded Stakes | Valid Stakes | Stake Limit | Vote Targets                 |
    |------|-----------|---------------|--------------|-------------|------------------------------|
    | V1   | Validator | 20,000        | 20,000       | 40,000      | /                            |
    | V2   | Validator | 40,000        | 40,000       | 60,000      | /                            |
    | G1   | Guarantor | 900,000       |              | /           | [(V1, 15,000), (V2, 20,000)] |
    | G2   | Guarantor | 40,000        |              | /           | [(V1, 2,000), (V2, 20,000)] |

    The result will be like this:

    | Name | Role      | Bonded Stakes | Valid Stakes | Stake Limit | Vote Targets                 | Real Targets                     |
    |------|-----------|---------------|--------------|-------------|------------------------------|----------------------------------|
    | V1   | Validator | 20,000        | 20,000       | 40,000      | /                            | /                                |
    | V2   | Validator | 40,000        | 40,000       | 60,000      | /                            | /                                |
    | G1   | Guarantor | 900,000       | ***35,000***       | /           | [(V1, 15,000), (V2, 25,000)] | ***[(V1, 15,000), (V2, 20,000)]*** |
    | G2   | Guarantor | 40,000        | ***2,000***         | /           | [(V1, 2,000), (V2, 20,000)] | ***[(V1, 2,000)]***                |

    Then, if G1 want to add more stakes on V1, it will change the sequence of V1 from `[V1, V2]` to `[V2, V1]`:

    | Name | Role      | Bonded Stakes | Valid Stakes | Stake Limit | Vote Targets                 | Real Targets                     | Validator's Guarantors |
    |------|-----------|---------------|--------------|-------------|------------------------------|----------------------------------|------------------------|
    | V1   | Validator | 20,000        | 20,000       | 40,000      | /                            | /                                | **[V2, V1]**           |
    | V2   | Validator | 40,000        | 40,000       | 60,000      | /                            | /                                | **[V1]**               |
    | G1   | Guarantor | 900,000       | **38,000**             | /           | [(V1, 18,000), (V2, 25,000)] | **[(V1, 18,000), (V2, 20,000)]** | /                      |
    | G2   | Guarantor | 40,000        |  2,000            | /           | [(V1, 2,000), (V2, 20,000)]  | **[(V1, 2,000)]**                | /                      |

### Passive Checking

Passive Checking will check the stake limitation and re-arrage guarantor's voting stakes, it happens in the end of era, and contains 2 rules:

- Validator's own stake has the highest priority, which means if validator reach his stake limit, he will remove all his guarantors;
- Guarantor will satisfaction by priority(this priority is **Validator's Guarantors** sequence);

For example, if there is a guarantee map shows below:

| Name | Role      | Bonded Stakes | Valid Stakes | Stake Limit | Vote Targets   | Real Targets   | Validator's Guarantors |
|------|-----------|---------------|--------------|-------------|----------------|----------------|------------------------|
| V1   | Validator | 20,000        | 20,000       | 40,000      | /              | /              | [V1, V2]               |
| G1   | Guarantor | 900,000       | 18,000       | /           | [(V1, 18,000)] | [(V1, 18,000)] | /                      |
| G2   | Guarantor | 40,000        | 2,000        | /           | [(V1, 2,000)]  | [(V1, 2,000)]  | /                      |

And V1 bond extra stakes up to 21,000 CRUs, then the guaratee map will look like this:

| Name | Role      | Bonded Stakes | Valid Stakes | Stake Limit | Vote Targets   | Real Targets      | Validator's Guarantors |
|------|-----------|---------------|--------------|-------------|----------------|-------------------|------------------------|
| V1   | Validator | **21,000**        | **21,000**   | 40,000      | /              | /                 | [V1, V2]               |
| G1   | Guarantor | 900,000       | 18,000       | /           | [(V1, 18,000)] | [(V1, 18,000)]    | /                      |
| G2   | Guarantor | 40,000        | **1,000**    | /           | [(V1, 2,000)]  | **[(V1, 1,000)]** | /                      |

Then if V1 bond extra stakes up to 30,000 CRUs, then the guarantee map will look like this:

| Name | Role      | Bonded Stakes | Valid Stakes | Stake Limit | Vote Targets   | Real Targets       | Validator's Guarantors |
|------|-----------|---------------|--------------|-------------|----------------|--------------------|------------------------|
| V1   | Validator | **30,000**    | **30,000**   | 40,000      | /              | /                  | **[V1]**               |
| G1   | Guarantor | 900,000       | 10,000       | /           | [(V1, 18,000)] | **[(V1, 18,000)]** | /                      |
| G2   | Guarantor | 40,000        | **0**        | /           | [(V1, 2,000)]  | **None**           | /                      |

### TopDown Election

After the Passive Checking in the end of era, GPoS will select next era's validator set based on validator's `total_staker_stakes` = `Valid Stakes` + `Validator's Guarantors voted total stakes`. Then the TopDown will sort the candidates by `total_staker_stakes`, and choose from high to low.

## Staking rewards distribution
To explain how rewards are paid to validators and guarantors, we need to consider validator pools, where a validator pool consists of an elected validator together with the guarantors backing it. (Note: if a guarantor n with stake s backs several elected validators, say k, the NPoS election mechanism will split its stakes into pieces s_1, s_2, …, s_k, so that it backs validator i with stake s_i. In that case, guarantor n will be rewarded the same as if there were k guarantors in different pools, each backing a single validator i with stake s_i). For each validator pool, we keep a list of guarantors with the associated stakes.

The general rule for rewards across validator pools is that two validator pools get paid the same amount of CRUs for equal work, i.e. they are NOT paid proportional to the stakes in each pool. Within a validator pool, a (configurable) part of the reward goes to pay the validator's commission fees and the remainder is paid pro-rata (i.e. proportional to stake) to the guarantors and validator. Notice in particular that the validator is rewarded twice: once as commission fees for validating, and once for nominating itself with stake.

Staking and NPOS mechanism referenced from: https://wiki.polkadot.network/docs/en/learn-staking