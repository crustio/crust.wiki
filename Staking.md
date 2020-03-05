In staking, you can be either a guarantor or a validator.
As a guarantor, you can guarantee one or more (up to 16) validator candidates that you trust to help you earn rewards in CRUs. 

A validator node is required to be responsive 24/7, perform its expected duties in a timely manner, and avoid any slashable behavior. You can check the validator guide page in *future release*.

## Guaranteed proof of stake
> Now, GPoS in Alphanet for guarantor is not the final effect, you can find the known issue [here](https://github.com/crustio/crust/issues/39)

The staking mechanism in Crust is based on [NPOS](http://research.web3.foundation/en/latest/polkadot/NPoS/). To encourage more storage to be provided, CRUST set a positive correlation between node's staking limit and storage capacity it provides, so the algorithm named is **GPoS**(Guaranteed Proof of Stake). 

GPoS Mechanism runs **in Alphanet** with 2 basic rules:
1. `v_stash >= limitation` -> remove all guarantors and reduce *v_stash*;
2. `v_stash < limitation` -> reduce guarantors' stash(**by time order(FILO, first in last out)**) until `limitation_remains` run out;

For example, **limitation = 5000 CRUs**
1. if the stash is: **`v_stash = 6000` + `guarantors = {(g_stash1 = 2000), (g_stash2 = 3000)}`**, it will become into **`v_stash = 5000`**.
2. If the stash is: **`v_stash = 4000` + `guarantors = {(g_stash1 = 1500), (g_stash2 = 1000)}`**, it will become into **`v_stash = 4000` + `guarantors = {(g_stash1 = 1000)}`**, at the same time, `g_stash1.locks.amount -= 500`.

## Staking limit calculation
> NOTES: this following formula only used for our Alphanet, Mainnet may change in a better way

The staking limit is calculated by following formula, while:
- `v_stake_limit`: the validator's stake limit;
- `v_workloads`: the validator's workloads(aka. storage space);
- `total_CRUs`: the current issued CRUs;
- `total_workloads`: the current whole network's workloads;

```
v_stake_limit = v_workloads * (total_CRUs * 50%) / total_workloads
```

## Staking rewards distribution
To explain how rewards are paid to validators and guarantors, we need to consider validator pools, where a validator pool consists of an elected validator together with the guarantors backing it. (Note: if a guarantor n with stake s backs several elected validators, say k, the NPoS election mechanism will split its stakes into pieces s_1, s_2, …, s_k, so that it backs validator i with stake s_i. In that case, guarantor n will be rewarded the same as if there were k guarantors in different pools, each backing a single validator i with stake s_i). For each validator pool, we keep a list of guarantors with the associated stakes.

The general rule for rewards across validator pools is that two validator pools get paid the same amount of CRUs for equal work, i.e. they are NOT paid proportional to the stakes in each pool. Within a validator pool, a (configurable) part of the reward goes to pay the validator's commission fees and the remainder is paid pro-rata (i.e. proportional to stake) to the guarantors and validator. Notice in particular that the validator is rewarded twice: once as commission fees for validating, and once for nominating itself with stake.

Staking and NPOS mechanism referenced from: https://wiki.polkadot.network/docs/en/learn-staking