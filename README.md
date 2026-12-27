# KurveRSC review for RelArena PR #101

**No blocker found in the local submission audit.** Independent Linux reproduction is pending. The review covered [the submitted code at 7932789](https://github.com/wesmadrigal/relarena/tree/7932789bbfe94ce66f739d2cfa8e545064019d38), its pinned packages and all 21 seed-0 runs of `kurversc-2026-12-26`. The author ran the [experimental submission-audit checklist](https://github.com/PriorLabs/relarena/blob/eed0fe89511c8a557892c4051a7b5132426faf89/.claude/skills/relarena-submission-audit/SKILL.md) with three read-only reviews of generality, leakage and packaging with runtime. This is an author assessment.

[Download the 63 decision files](decisions.zip). Each dataset and task has the original `selection.json` and two extracts, `decision.json` from the selection and `support.json` from the worker record. The archive excludes prediction files and labels. Its SHA-256 is `6e74eed8832a9e43a1e864dee5a0f4af32f4e8691889eb08289ada8705624388`.

All 1,852,294 aligned predictions matched the December 26 implementation byte for byte. Independent scoring reproduced all 21 scores. All final choices, weights and validation decisions matched. Twenty selection files were byte-identical. On `rel-hm/item-sales`, the rejected histogram candidate’s calibration MAE changed from 0.08070813 to 0.08072023. The two histogram fits used the same 250,000 training rows by digest, the same cell counts, 278 columns and seed 0. We did not isolate the reason for this difference. The context digest includes export time, so it can change across runs. Both runs chose the hurdle model at 0.04255656 calibration MAE. Nine additional checks found no differences across 40,961 comparisons, some overlapping.

## Before reproduction

No outstanding code change identified by the local review. Use the [dated registration and pinned environment](https://github.com/wesmadrigal/relarena/blob/7932789bbfe94ce66f739d2cfa8e545064019d38/docs/models/kurversc-optimized.md). The published wheels matched the lock. Their Python source matched the benchmark environment. Build details appear below.

## Before merge

The change to CI requires [release-maintainers approval](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/AGENTS.md#L13-L21). The maintainers run the benchmark and add the verified rows under the [submission process](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/docs/adding-a-model.md#10-submitting).

## Minor (no action needed)

- Only F1 had natural delay beyond the snapshot cutoff. The reference uses the same continuous weighting function on all tasks. Its generalization is uncertain. See the sensitivity analysis below.
- The schema and field profile use the censored inner snapshot. A changed schema or metadata can change the plan. Names can break exact structural ties. A magnitude tolerance of 1e-12 in compacted numeric blocks can suppress small-unit measurements.
- The validation outcomes are familiar from repeated development. The paired intervals do not account for that repeated use. The full-validation check overlaps confirmation.

## Measured rule coverage

21 completed tasks. Numbers follow the task key below. Offered fits and final selections are counted separately.

| # | Trigger | Action | Tasks and IDs | Databases |
|---|---|---|---|---|
| 1 | Both losses, harness seed 0 | Freeze the inner schema, use strict event clocks and mature labels, then forecast at three observation ages. | 21/21 all | 7/7 |
| 2 | A single adapter | Pin identity, settings, source digests and objectives through both phases. Check every recorded training call. | 21/21 all | 7/7 |
| 3 | Bounded learner | Apply its row limit to the ordinary supports, three-age grid and text. Disable extended fits. | 0/21  | 0/7 |
| 4 | Alternative bounded sample | A second seed supplies the capped context when the chosen learner requires it. Identical inputs are deduplicated. | 0/21  | 0/7 |
| 5 | Native ranking | Rank numeric inputs using the selected adapter. | 21/21 all | 7/7 |
| 6 | Native screening | Run the selected adapter with its lighter training budget. | 21/21 all | 7/7 |
| 7 | Extra regularized history fits | Apply the same tree adapter with greater regularization on the identical windows. | 9/21 1, 2, 3, 4, 14, 15, 16, 17, 18 | 3/7 |
| 8 | Native multiclass cells | Estimate the empirical distribution with a multiclass loss on the selected learner. | 9/21 2, 4, 5, 8, 12, 14, 16, 19, 20 | 7/7 |
| 9 | Cell reduction to binary events | Without a multiclass objective, fit cumulative cell membership with the chosen binary learner. | 0/21  | 0/7 |
| 10 | Binary ordered reduction | In the absence of native ordered losses, use binary threshold fits on the same learner. | 0/21  | 0/7 |
| 11 | Ordered positive amounts | Use ordered positive outcomes if the learner lacks native quantile support. | 0/21  | 0/7 |
| 12 | Peer rate requests exceed 500,000 with an active route | Partition the rate computation by date to bound the join. Count actual executions from the job log. | 2/21 2, 14 | 2/7 |
| 13 | Native conditional quantiles | Fit positive amounts with a joint quantile loss under the same adapter. | 6/21 4, 8, 14, 16, 19, 20 | 5/7 |
| 14 | Source profiles | Rank parallel foreign keys and payload aliases by training coverage, distinct values and tie signatures. Keep that ranking for refit. | 21/21 all | 7/7 |
| 15 | Pooled support exceeds 16,384 | Draw mature labels before replicating the lead grid. | 15/21 1, 2, 3, 4, 6, 7, 8, 9, 14, 15, 16, 17, 18, 19, 20 | 6/7 |
| 16 | Three information ages | Fit depths 5 and 7 on all ages with seeds 0 and 1, then 5 and 7 on fresh rows with seeds 2 and 3. | 21/21 all | 7/7 |
| 17 | Classification | Use Logloss and rank by validation AUROC. | 12/21 1, 3, 6, 7, 9, 10, 11, 13, 15, 17, 18, 21 | 7/7 |
| 18 | Regression | Use absolute error and rank by validation MAE. | 9/21 2, 4, 5, 8, 12, 14, 16, 19, 20 | 7/7 |
| 19 | Projected support exceeds 250,000 rows | Limit each ordinary fit, keeping event history and the released label ledger. | 9/21 1, 2, 3, 4, 14, 15, 16, 17, 18 | 3/7 |
| 20 | Materialized requests exceed 180,000 in either ordinary graph phase | Spill blocks to disk and chunk reductions. | 10/21 1, 2, 3, 4, 14, 15, 16, 17, 18, 19 | 4/7 |
| 21 | More than eight eligible propagation paths | Keep eight paths up to depth four, at most two visits per table and twelve history links. | 5/21 6, 7, 16, 17, 18 | 2/7 |
| 22 | Numeric event profile fills twelve slots | Limit event fields, separately allowing five categorical profiles. Equality includes a possible exact fit. | 3/21 8, 9, 10 | 1/7 |
| 23 | Search and controls | Screen graph views with and without target histories on pooled and 1/2/3/5-period windows. Include recent and pooled controls plus up to three leaders. | 21/21 all | 7/7 |
| 24 | Pool exceeds 10,000 labels | Use the smaller screening sample. | 17/21 1, 2, 3, 4, 6, 7, 8, 9, 11, 14, 15, 16, 17, 18, 19, 20, 21 | 7/7 |
| 25 | Screen reaches 12,000 queries | Cap the calibration query sample. | 9/21 1, 2, 3, 4, 14, 15, 16, 17, 18 | 3/7 |
| 26 | More than 40,000 materialized graph rows | Process edges in chunks, then restore each row by its request index. | 13/21 1, 2, 3, 4, 6, 7, 14, 15, 16, 17, 18, 19, 20 | 5/7 |
| 27 | Event profile fills 10,000 rows | Cap planning data from each source. | 10/21 5, 6, 7, 8, 9, 10, 13, 14, 15, 17 | 5/7 |
| 28 | Five categorical event slots | Limit event category summaries. | 6/21 8, 9, 10, 11, 20, 21 | 3/7 |
| 29 | More than 4 clocked direct links | Cap wait paths to bound intermediate tables. | 5/21 16, 17, 18, 20, 21 | 2/7 |
| 30 | More than 8 clocked direct links | Cap tempo paths to bound intermediate tables. | 2/21 20, 21 | 1/7 |
| 31 | Pooled direct model plus multi-horizon ensemble | Normalize weights sqrt(1+d), 1 and 2 for the multi-age pair, fresh pair and pooled fit. The lag d is measured in target horizons. | 21/21 all | 7/7 |
| 32 | Numeric block | Treat magnitude below 1e-12 as zero before any learned split in a compacted numeric block. Counts measure application of the filter. | 21/21 all | 7/7 |
| 33 | Positive validation age | Downweight the fresh-only pair and direct fit using time since the snapshot. | 3/21 11, 12, 13 | 1/7 |
| 34 | Positive age in final reference | Apply the same decay at refit on requests later than the snapshot. | 3/21 11, 12, 13 | 1/7 |
| 35 | Candidate terminal available | Choose the route with the most eligible fields. Prefer shorter paths and more history links on ties. | 21/21 all | 7/7 |
| 36 | Top terminal routes tie | Use frozen traversal order after width, length and history counts tie. | 13/21 5, 6, 7, 8, 9, 10, 11, 12, 13, 17, 18, 20, 21 | 5/7 |
| 37 | Three equally ranked top routes | Record the exact three-way tie within the preceding row. | 5/21 11, 12, 13, 17, 18 | 2/7 |
| 38 | Dictionary without usable fields | Keep the ordinary summaries when the profile finds no fields. | 2/21 5, 11 | 2/7 |
| 39 | Static terminal | Require membership at the earliest materialized training origin for fitting. | 12/21 1, 2, 3, 4, 5, 6, 7, 11, 12, 13, 14, 15 | 4/7 |
| 40 | Annotation sample hits its cap | Fit on up to 12,000 visible records, with linked records required on static sources. | 3/21 8, 9, 10 | 1/7 |
| 41 | Numeric data at the first origin | Use up to four numeric terminal fields. | 17/21 3, 4, 6, 7, 8, 9, 10, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21 | 7/7 |
| 42 | Small category dictionary | Encode up to two fields with at most 20 levels. Retain three common values plus a residual indicator. | 10/21 12, 13, 14, 15, 16, 17, 18, 19, 20, 21 | 4/7 |
| 43 | Training text vocabulary | Profile up to four text fields, 1,024 characters each. Fit word unigrams and bigrams at document frequency 2 through 99.5%, then at most twelve SVD components. | 17/21 1, 2, 3, 4, 8, 9, 10, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21 | 6/7 |
| 44 | Text vocabulary reaches 8,192 entries | Retain a bounded dictionary per task. | 4/21 17, 19, 20, 21 | 2/7 |
| 45 | Twelve latent coordinates | Retain at most twelve components of the training TF-IDF matrix. | 14/21 1, 2, 3, 4, 8, 9, 10, 13, 14, 15, 17, 19, 20, 21 | 6/7 |
| 46 | Generated terminal attributes | Compute mean, sum, maximum and sample deviation of distinct historical records at each request. | 19/21 1, 2, 3, 4, 6, 7, 8, 9, 10, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21 | 7/7 |
| 47 | Attributes used in final fit | Apply the frozen dictionary to eligible records at refit. | 2/21 8, 19 | 2/7 |
| 48 | Varying neighborhood spread or attributes | Model the distribution of linked histories at matched times. Allocate up to 64 measures across all routes. | 21/21 all | 7/7 |
| 49 | Spread allocation fills all 64 slots | Compute four reductions per source measure. Integer division can leave slots unused. | 12/21 5, 6, 7, 8, 9, 10, 11, 12, 13, 16, 17, 18 | 4/7 |
| 50 | Spread retained by any estimator | Use neighborhood attributes at refit, including any histogram that inherits them. | 2/21 8, 19 | 2/7 |
| 51 | Relative target in screening | Apply training limits to finite positive exposures. Counts indicate fitted limits. The number of values changed is unavailable. | 4/21 2, 5, 14, 20 | 4/7 |
| 52 | Relative target in full fits | Apply training limits to finite positive exposures. Counts indicate fitted limits. The number of values changed is unavailable. | 2/21 2, 20 | 2/7 |
| 53 | Relative target in refit | Apply training limits to finite positive exposures. Counts indicate fitted limits. The number of values changed is unavailable. | 2/21 2, 20 | 2/7 |
| 54 | Clocked direct link exceeds eight fields | Rank visible payloads by training profile and retain eight. | 8/21 8, 9, 10, 11, 12, 13, 20, 21 | 3/7 |
| 55 | Propagation source exceeds eight eligible fields | Retain up to eight source payloads per terminal or history table. | 10/21 8, 9, 10, 11, 12, 13, 15, 19, 20, 21 | 4/7 |
| 56 | Menu duplicates | Remove structurally identical feature/support combinations before scoring. | 5/21 5, 6, 7, 20, 21 | 2/7 |
| 57 | Numeric ranking fills 128 slots | Enforce the compact column budget. | 12/21 6, 7, 8, 9, 10, 11, 12, 13, 16, 17, 18, 21 | 5/7 |
| 58 | Parent text fills the training budget | Use at most 100,000 mature examples. | 8/21 1, 2, 14, 15, 16, 17, 18, 19 | 4/7 |
| 59 | Vocabulary fills 16,384 slots | Limit the training vocabulary width. | 10/21 1, 2, 14, 15, 16, 17, 18, 19, 20, 21 | 4/7 |
| 60 | Fourth vote | Stop the calibration search at four votes. | 2/21 15, 18 | 2/7 |
| 61 | Shortlist | Weight members by relative validation quality with 15% uniform shrinkage. | 21/21 all | 7/7 |
| 62 | Ordered regression | Compare the last two periods with 8 bins in screening and 16 at full size. | 9/21 2, 4, 5, 8, 12, 14, 16, 19, 20 | 7/7 |
| 63 | Available positive scale | Rank eligible numeric attributes by positive coverage and log spread. Offer direct and relative regression using exposures. | 4/21 2, 5, 14, 20 | 4/7 |
| 64 | Numeric view | Rank at most 128 direct numeric features and compare recent, five-period and pooled windows. | 21/21 all | 7/7 |
| 65 | Compact view | Rank a broader feature set using agreement across two training halves. | 21/21 all | 7/7 |
| 66 | Wait and tempo inputs | Use a regularized fit with event timing features from up to four wait and eight tempo paths. | 21/21 all | 7/7 |
| 67 | Ordinary budget would truncate history | Use the compact numeric projection with up to five times the ordinary budget for the last five periods and the full pool. | 9/21 1, 2, 3, 4, 14, 15, 16, 17, 18 | 3/7 |
| 68 | Regression labels | Partition empirical quartiles with ties as separate cells. Invert a predicted distribution at the median. | 9/21 2, 4, 5, 8, 12, 14, 16, 19, 20 | 7/7 |
| 69 | Nonnegative labels with at least 20 zeros and 20 positives | Estimate occurrence and conditional amount quantiles to obtain a median. | 6/21 4, 8, 14, 16, 19, 20 | 5/7 |
| 70 | Parent text support | Fit TF-IDF unigrams and bigrams on up to 100,000 mature rows, document frequency 2 through 98%. Use the selected learner on up to 128 SVD dimensions. Text fields need 20 unique values and mean length 32. | 11/21 1, 2, 5, 14, 15, 16, 17, 18, 19, 20, 21 | 5/7 |
| 71 | Parent text fills eight field slots | Retain up to eight eligible fields by average nonempty training length. An exact fit counts. | 0/21  | 0/7 |
| 72 | Parent text uses a 2,048-character cap | Limit each document field before tokenization. The count covers applications of slicing. Actual truncation is not recorded. | 11/21 1, 2, 5, 14, 15, 16, 17, 18, 19, 20, 21 | 5/7 |
| 73 | Parent text fills 128 dimensions | Bound the dense feature width after SVD. | 11/21 1, 2, 5, 14, 15, 16, 17, 18, 19, 20, 21 | 5/7 |
| 74 | Calibration split | Use one third of entities for nomination. Greedily add votes from any eligible candidate up to four, stopping without improvement. | 21/21 all | 7/7 |
| 75 | More than one family in proposal | Combine component forecasts. | 9/21 1, 3, 5, 6, 7, 9, 10, 15, 18 | 5/7 |
| 76 | Ordered screen advances | Refit the shortlisted ordered member on the larger support. | 3/21 8, 16, 19 | 3/7 |
| 77 | Repeated family vote | The calibration metric improves by adding another copy of a previous family. | 4/21 3, 10, 15, 18 | 4/7 |
| 78 | More than 4,000 rows for compact scoring | Draw 4,000 observations for agreement ranking. | 19/21 1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 12, 14, 15, 16, 17, 18, 19, 20, 21 | 7/7 |
| 79 | Confirmation no gain | Retain the fixed reference. | 4/21 10, 11, 12, 13 | 2/7 |
| 80 | Confirmation inconclusive | Retain the fixed reference. | 3/21 5, 6, 7 | 1/7 |
| 81 | Confirmation insufficient entities | Retain the fixed reference. | 0/21  | 0/7 |
| 82 | Full inconclusive | Retain the fixed reference. | 0/21  | 0/7 |
| 83 | One preselected proposal | Require positive paired 95% lower bounds on confirmation and full validation. Resample entities 1,000 times, at least 990 valid draws, ten entities and five per class. | 21/21 all | 7/7 |
| 84 | Both checks passed | Refit exactly the nominated recipe. | 14/21 1, 2, 3, 4, 8, 9, 14, 15, 16, 17, 18, 19, 20, 21 | 5/7 |
| 85 | Insufficient evidence | Retain the prespecified reference. | 7/21 5, 6, 7, 10, 11, 12, 13 | 3/7 |
| 86 | Selected graph | Include this family in the refit, possibly in a blend. | 4/21 2, 9, 20, 21 | 3/7 |
| 87 | Selected neighbors | Include this family in the refit, possibly in a blend. | 0/21  | 0/7 |
| 88 | Selected timing | Include this family in the refit, possibly in a blend. | 5/21 1, 3, 9, 15, 18 | 4/7 |
| 89 | Selected compact | Include this family in the refit, possibly in a blend. | 4/21 1, 3, 15, 18 | 3/7 |
| 90 | Selected ranked | Include this family in the refit, possibly in a blend. | 0/21  | 0/7 |
| 91 | Selected extended | Include this family in the refit, possibly in a blend. | 2/21 17, 18 | 1/7 |
| 92 | Selected histogram | Include this family in the refit, possibly in a blend. | 2/21 8, 19 | 2/7 |
| 93 | Selected hurdle | Include this family in the refit, possibly in a blend. | 3/21 4, 14, 16 | 3/7 |
| 94 | Selected text | Include this family in the refit, possibly in a blend. | 1/21 15 | 1/7 |
| 95 | Selected relative estimator | Use this target representation at refit. | 2/21 2, 20 | 2/7 |
| 96 | Selected ordered estimator | Use this target representation at refit. | 0/21  | 0/7 |
| 97 | Old 4,000-row comparator fits | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 98 | Same-date compact alternative | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 99 | No-rate 40k conditional median split | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 100 | Cohort prediction calibration | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 101 | Snapshot replay and ordered-event ratings | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 102 | Unit-interval boundary model | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 103 | Conditional resampling in the extended plan | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 104 | Exposure fallback | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 105 | Separate history admission | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 106 | Secondary supervised text learner | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 107 | Secondary learner for ranking or screening | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 108 | Independent regularization adapter | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 109 | Neural or LightGBM companion | Bypassed in the submitted worker. | 0/21  | 0/7 |
| 110 | Timestamp on the root | Construct age only for earlier instants from up to eight non-key timestamps in the reference. Count retained varying fields. | 11/21 8, 9, 10, 11, 12, 13, 16, 17, 18, 20, 21 | 4/7 |
| 111 | More than eight root timestamps | Take the first eight in frozen schema order. | 0/21  | 0/7 |
| 112 | Released target history | Center, standardize and rank outcomes within release time. Summarize the last three, five and ten releases per entity. Two of four vintage fits receive this view. | 21/21 all | 7/7 |
| 113 | Varying release summaries | Retain only varying release summaries from training. | 19/21 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19 | 7/7 |
| 114 | Root strings | Preserve short categories and map nulls and strings over 24 characters to an underscore. Count applications of the transform, irrespective of replacement. | 19/21 1, 2, 3, 4, 5, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21 | 7/7 |
| 115 | Regression with numeric root candidates | Check for nonnegative training targets before looking for an exposure among up to 16 fields and 20,000 historical root records. The count is eligibility for this check. | 6/21 2, 5, 8, 14, 16, 20 | 6/7 |
| 116 | More than sixteen eligible fields for rate discovery | Limit numeric columns before computing exposure evidence. | 0/21  | 0/7 |
| 117 | Vote improvement at most 1e-12 | Stop when the next calibration gain is negligible or negative, before the four-vote maximum. | 19/21 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 16, 17, 19, 20, 21 | 7/7 |
| 118 | Confirmation passed | Run the full-validation check on the same nominee only after confirmation passes. | 14/21 1, 2, 3, 4, 8, 9, 14, 15, 16, 17, 18, 19, 20, 21 | 5/7 |
| 119 | Ordered fit reaches its 100,000-row limit | Cap the two-period ordered support to bound training on a multi-output objective. Count actual inner full fits, including possible exact fills. | 1/21 16 | 1/7 |
| 120 | Parent text sample exceeds 100,000 before eligibility | Sample the complete mature training ledger before checking for reusable text. This includes unsuccessful attempts. | 10/21 1, 2, 3, 4, 14, 15, 16, 17, 18, 19 | 4/7 |
| 121 | Control supports in the inner projection | Include pooled and recent supports of up to 4,000 examples in the materialized union. The older separate comparator fits remain disabled. | 21/21 all | 7/7 |
| 122 | Event table without eligible payloads | Skip the event attribute profile for a source with no eligible non-key fields. Time, keys and other available features remain usable. | 3/21 19, 20, 21 | 1/7 |
| 123 | More than 128 eligible event fields | Skip this event attribute profile to bound the width of the planning query. | 0/21  | 0/7 |

The reference key represents five fits. See the packaged [vintage fits](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/vintage.py#L95-L147), [reference](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/portfolio.py#L558-L581) and the pinned GraphReduce [root](https://github.com/wesmadrigal/graphreduce/blob/833f7072f44fdc56de9ff5a63923519286f4548a/graphreduce/request_graph.py#L275-L302) and [rate](https://github.com/wesmadrigal/graphreduce/blob/833f7072f44fdc56de9ff5a63923519286f4548a/graphreduce/request_rates.py#L76-L110) logic. At lag zero the pooled fit has one half of the weight and each vintage fit has one eighth. The reference uses one continuous weighting formula on every task. Only one database has late requests in this benchmark. A separate check below uses historical dates on all seven databases. Family counts track proposal labels. An estimator can inherit attributes from another family. A full four-vote sequence means the maximum length was reached. No fifth vote was tested.

## Generality review

Rules observed on at most two tasks or within one database include 12, 22, 30, 33, 34, 38, 40, 47, 50, 52, 53, 60, 80, 91, 92, 94, 95, 119, 122.
Borderline rules observed on exactly three tasks spanning multiple databases include 76, 93.
Rows with zero triggers report unobserved or bypassed paths. A rare final choice alone gives little evidence of transfer. Counts in the table distinguish eligibility, selection and cases where a feature budget fills.

<details><summary>Reasons for retaining narrowly observed behavior</summary>

| Rule | Condition | Motivation and limitations |
|---|---|---|
| 12 | Peer rate requests exceed 500,000 with an active route | A common resource limit constrains memory, feature width or fit time. Binding depends on source size or schema width. This does not admit an estimator. Its numerical value is a heuristic. |
| 22 | Numeric event profile fills twelve slots | A common resource limit constrains memory, feature width or fit time. Binding depends on source size or schema width. This does not admit an estimator. Its numerical value is a heuristic. |
| 30 | More than 8 clocked direct links | A common resource limit constrains memory, feature width or fit time. Binding depends on source size or schema width. This does not admit an estimator. Its numerical value is a heuristic. |
| 33 | Positive validation age | Only F1 has naturally delayed requests. The same function of elapsed horizons gives more weight to the models trained at several ages. The artificial delay results below are mixed. This remains a transfer risk. |
| 34 | Positive age in final reference | Only F1 has naturally delayed requests. The same function of elapsed horizons gives more weight to the models trained at several ages. The artificial delay results below are mixed. This remains a transfer risk. |
| 38 | Dictionary without usable fields | An empty dictionary drops unavailable inputs. Ordinary aggregates can still be computed without fitting a dictionary on later records. |
| 40 | Annotation sample hits its cap | A common resource limit constrains memory, feature width or fit time. Binding depends on source size or schema width. This does not admit an estimator. Its numerical value is a heuristic. |
| 47 | Attributes used in final fit | Historical linked records can differ in attributes even at the same count. Inputs require an eligible source and a training dictionary where applicable. The shared gate governs final use, including inherited columns. |
| 50 | Spread retained by any estimator | Historical linked records can differ in attributes even at the same count. Inputs require an eligible source and a training dictionary where applicable. The shared gate governs final use, including inherited columns. |
| 52 | Relative target in full fits | When exposure varies, fitting the amount per unit can stabilize the conditional scale. Coverage, variation and the frozen training limits guard against unusable denominators. The direct estimator stays available. |
| 53 | Relative target in refit | When exposure varies, fitting the amount per unit can stabilize the conditional scale. Coverage, variation and the frozen training limits guard against unusable denominators. The direct estimator stays available. |
| 60 | Fourth vote | This records an outcome of the same greedy nomination and evidence checks. Repeated votes approximate fractional weights. Four votes bound search on reused entities. |
| 76 | Ordered screen advances | Conditional distributions estimate a median for absolute loss. The histogram uses empirical cells with ties and allows arbitrary outcome units. Ordered fits and histograms face the same evidence tests as the other proposals. |
| 80 | Confirmation inconclusive | A recorded reason for retaining the reference. The evidence requirement applies to every nominee and does not enable an alternative fallback. |
| 91 | Selected extended | Extra history can lower variance when the ordinary sample discards mature labels. The larger projection is offered on either loss whenever the cap truncates data. There is no upper row-count band or special class resampling. |
| 92 | Selected histogram | Conditional distributions estimate a median for absolute loss. The histogram uses empirical cells with ties and allows arbitrary outcome units. Ordered fits and histograms face the same evidence tests as the other proposals. |
| 93 | Selected hurdle | For a mass at zero, the chance of a positive result and the size if positive determine the median. Fitting requires enough cases on each side. |
| 94 | Selected text | Repeated words in varied parent records can transfer across entities. The training corpus determines eligibility and vocabulary. The common validation rule controls use. |
| 95 | Selected relative estimator | When exposure varies, fitting the amount per unit can stabilize the conditional scale. Coverage, variation and the frozen training limits guard against unusable denominators. The direct estimator stays available. |
| 119 | Ordered fit reaches its 100,000-row limit | The ordered objective estimates a vector of probabilities for every example. The lower memory cap applies across all eligible datasets. Its numerical value is a compute heuristic. No final refit reached the cap. |
| 122 | Event table without eligible payloads | An event table containing only keys and timestamps cannot supply numeric or categorical attributes. This follows directly from the source schema. |

</details>

**6 of 10 sorted family vote patterns** appeared in exactly one refit. Singletons include compact+compact+text+timing, compact+compact+timing, compact+extended+extended+timing, compact+timing, extended, graph+timing.

**8 of 12 distinct sets of positive-weight members** appeared in exactly one refit, ignoring coefficient magnitude. The family counts above group together members that can use different training windows and representations.

**1 of 8 component families** appeared in exactly one refit. Singletons include text.

**12 of 22 positive-weight member keys** appeared in exactly one refit. Singletons include base-pool-history-native, base-pool-history-text, base-recent-signals-native, events-pool-history-native, events-recent-signals-native, joint-pool-history-native, propagated-pool-history-native, ranked-two-history-hurdle, rates-pool-history-relative, rates-three-history-native, shared-five-history-native, shared-pool-history-native.

<details><summary>Task key, selections and measured support</summary>

| ID | Dataset and task | Training labels | Calibration nominee | Final | Evidence |
|---|---|---:|---|---|---|
| 1 | rel-amazon_item-churn | 2,536,014 | timing+compact | timing+compact | positive_confirmation_and_full |
| 2 | rel-amazon_item-ltv | 2,707,679 | graph | graph | positive_confirmation_and_full |
| 3 | rel-amazon_user-churn | 4,708,383 | compact+timing+compact | compact+timing+compact | positive_confirmation_and_full |
| 4 | rel-amazon_user-ltv | 4,708,383 | hurdle | hurdle | positive_confirmation_and_full |
| 5 | rel-avito_ad-ctr | 5,100 | ranked+graph | reference | confirmation_inconclusive |
| 6 | rel-avito_user-clicks | 59,454 | compact+neighbors | reference | confirmation_inconclusive |
| 7 | rel-avito_user-visits | 86,619 | graph+timing+ranked | reference | confirmation_inconclusive |
| 8 | rel-event_user-attendance | 18,984 | histogram | histogram | positive_confirmation_and_full |
| 9 | rel-event_user-ignore | 18,984 | timing+graph | timing+graph | positive_confirmation_and_full |
| 10 | rel-event_user-repeat | 3,797 | graph+neighbors+graph | reference | confirmation_no_gain |
| 11 | rel-f1_driver-dnf | 11,411 | graph | reference | confirmation_no_gain |
| 12 | rel-f1_driver-position | 7,453 | graph | reference | confirmation_no_gain |
| 13 | rel-f1_driver-top3 | 1,353 | graph | reference | confirmation_no_gain |
| 14 | rel-hm_item-sales | 5,488,184 | hurdle | hurdle | positive_confirmation_and_full |
| 15 | rel-hm_user-churn | 3,832,692 | compact+timing+compact+text | compact+timing+compact+text | positive_confirmation_and_full |
| 16 | rel-stack_post-votes | 2,453,921 | hurdle | hurdle | positive_confirmation_and_full |
| 17 | rel-stack_user-badge | 3,386,276 | extended | extended | positive_confirmation_and_full |
| 18 | rel-stack_user-engagement | 1,360,743 | extended+timing+extended+compact | extended+timing+extended+compact | positive_confirmation_and_full |
| 19 | rel-trial_site-success | 151,407 | histogram | histogram | positive_confirmation_and_full |
| 20 | rel-trial_study-adverse | 43,335 | graph | graph | positive_confirmation_and_full |
| 21 | rel-trial_study-outcome | 11,994 | graph | graph | positive_confirmation_and_full |

</details>

<details><summary>Positive-weight components</summary>

| Name | Tasks | Databases |
|---|---|---|
| base-pool-history-native | 1/21 9 | 1/7 |
| base-pool-history-text | 1/21 15 | 1/7 |
| base-recent-signals-native | 1/21 2 | 1/7 |
| compact-five-history-native | 4/21 1, 3, 15, 18 | 3/7 |
| compact-pool-history-native | 4/21 1, 3, 15, 18 | 3/7 |
| compact-recent-history-native | 4/21 1, 3, 15, 18 | 3/7 |
| events-pool-history-native | 1/21 9 | 1/7 |
| events-recent-signals-native | 1/21 2 | 1/7 |
| joint-pool-history-native | 1/21 21 | 1/7 |
| neighbors-pool-history-histogram | 2/21 8, 19 | 2/7 |
| propagated-pool-history-native | 1/21 21 | 1/7 |
| ranked-pool-history-extended | 2/21 17, 18 | 1/7 |
| ranked-three-history-hurdle | 2/21 4, 16 | 2/7 |
| ranked-two-history-hurdle | 1/21 14 | 1/7 |
| rates-pool-history-relative | 1/21 20 | 1/7 |
| rates-three-history-native | 1/21 20 | 1/7 |
| rates-three-history-relative | 2/21 2, 20 | 2/7 |
| reference | 7/21 5, 6, 7, 10, 11, 12, 13 | 3/7 |
| shared-five-history-native | 1/21 9 | 1/7 |
| shared-pool-history-native | 1/21 21 | 1/7 |
| timing-pool-history-timing | 2/21 9, 18 | 2/7 |
| timing-recent-history-timing | 3/21 1, 3, 15 | 2/7 |

</details>

<details><summary>Interpretation and implementation evidence</summary>

The [0.3.1 package](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/forecast.py) owns input planning, the [learner binding](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/backend.py), [search](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/portfolio.py), [reference](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/vintage.py) and [worker](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/inductive.py). The four worker modules match the December 26 versions byte for byte. All 136 KurveRSC Python files in the benchmark installation match the PyPI wheel and tagged source after the documented staging transformation. Only README metadata and the wheel record changed between the candidate used for measurement and publication. The 43 GraphReduce files match the locked public wheel and source.

This entry is a [system](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/docs/adding-a-model.md#model-or-system). It has no harness hyperparameter grid. Seed 0, the same feature planner and one validation decision apply across databases. Cap sizes constrain computation. Training examples are sampled with class proportions preserved for binary data. The ordinary cap splits the 21 published training counts 12 below and nine above. The earlier 1.5 million row interval does not control resampling. See the [common admission precedent](https://github.com/PriorLabs/relarena/pull/80#issuecomment-6466025346), [size tiers and task identifiers](https://github.com/PriorLabs/relarena/pull/82#issuecomment-6659529763) and [generality review](https://github.com/PriorLabs/relarena/pull/91#issuecomment-7288399189).

The internal search enumerates [native and ordered forecasts](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/recovery_search.py#L56-L101). Structural duplicates are removed. [Weights](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/fast.py) shrink toward uniform to reduce variance. [Paired evidence](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/fast_selection.py#L45-L108) resamples entities. The [admission code](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/recovery_context.py#L122-L160) must accept the same nominee at both checks. The full-validation check overlaps calibration and confirmation. It is a consistency check.

An exposure must have positive coverage of at least one half, three distinct positive values and nonzero log interdecile range under [GraphReduce](https://github.com/wesmadrigal/graphreduce/blob/833f7072f44fdc56de9ff5a63923519286f4548a/graphreduce/base_rates.py#L56-L117). Its purpose is to predict amounts on a scale where the denominator varies substantially. The [hurdle fit](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/zero_aware_regression.py#L66-L105) requires both occurrence and magnitude data. An ordered distribution estimates conditional medians for arbitrary outcome units. The parent text view reuses [point-in-time retrieval](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/recovery_text.py) and fits a TF-IDF vocabulary and SVD on mature training documents. The bound learner fits the resulting numeric features. A policy selected once can still be offered broadly. A singleton is a transfer risk that needs evidence beyond these databases.

The adapter supplies [censored splits](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/docs/temporal-validation.md) to the worker. The pinned [graph](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc/fast_graph.py#L152-L225) aligns labels by release time. The [route engine](https://github.com/wesmadrigal/graphreduce/blob/833f7072f44fdc56de9ff5a63923519286f4548a/graphreduce/request_propagation.py#L182-L224) tracks historical links. Membership and event aggregation use source observations, with readiness propagated through ancestors. No external model or pretrained weights were fetched. The offline scorer and diagnostic scripts are outside the adapter.

</details>

<details><summary>Probes and resource evidence</summary>


### Learner substitution

The default worker recorded 874 supervised calls across the 21 jobs, all through one CatBoost adapter. The support files include per-phase calls, declared capabilities and the learner implementation digest. Each training call owns its own fitted state. Text preprocessing is unsupervised. No separate supervised text or ranking backend is configured. The worker also checks the binding after each phase.

Two replacement learners, the built-in scikit-learn adapter and an installed point-only factory, passed both losses in a separate synthetic worker. Each retained all 12 shared predictions exactly when the other 68 requests were removed. The custom factory blocks CatBoost. Additional in-process tests block independent linear fits, exercise a 100-row adapter for each loss and check class order and index handling. Plugins execute trusted code. These checks do not establish the behavior of other implementations.

On masked rel-f1/driver-position the independent scikit-learn run used 39 inner and 5 outer calls. All 200 sampled requests kept exactly the predictions seen in the full set of 760. No scores from this learner enter the benchmark.
On masked rel-f1/driver-top3 the independent scikit-learn run used 32 inner and 5 outer calls. All 200 sampled requests kept exactly the predictions seen in the full set of 726. No scores from this learner enter the benchmark.

- rel-avito / user-visits / fields changed 0 of 36129 predictions. Maximum absolute change 0.
- rel-avito / ad-ctr / rename changed 0 of 1816 predictions. Maximum absolute change 0.
- rel-avito / ad-ctr / reverse changed 0 of 1816 predictions. Maximum absolute change 0.
- rel-f1 / driver-position / subset changed 0 of 200 predictions. Maximum absolute change 0.
- rel-event / user-attendance / subset changed 0 of 200 predictions. Maximum absolute change 0.
- rel-event / user-ignore / subset changed 0 of 200 predictions. Maximum absolute change 0.
- rel-hm / user-churn / subset changed 0 of 200 predictions. Maximum absolute change 0.
- rel-trial / site-success / subset changed 0 of 200 predictions. Maximum absolute change 0.
- rel-trial / study-outcome / subset changed 0 of 200 predictions. Maximum absolute change 0.

The synthetic mutation check selected the reference on unmodified inputs. The earlier control changed 80 predictions. Future, boundary and subset checks showed zero changes.

At an earlier anchor within each snapshot, the two fixtures also test ordinary and multi-age features. A separate check fits one fixed regression predictor per view and phase using labels mature by the anchor. Adding events exactly at the anchor or later changed none of the 960 predictions in either comparison. Adding earlier control events changed all 960. These comparisons overlap. They isolate feature visibility with the predictors held fixed. The end-to-end tests above cover phase cutoffs and request subsets.

The local CPU run samples wall time and process-tree RSS and allocated scratch every two seconds. It includes dataset loading, both phases, refit, evidence export and cleanup. Shared pages may be counted twice. Short peaks can be missed. There is no separate cache warmer or GPU use.

| Task | Wall minutes | RSS GiB | Scratch GiB |
|---|---:|---:|---:|
| rel-stack / user-badge | 30.52 | 23.60 | 12.12 |
| rel-stack / post-votes | 25.65 | 23.68 | 10.07 |
| rel-stack / user-engagement | 24.97 | 28.51 | 7.47 |
| rel-hm / item-sales | 19.10 | 29.33 | 42.63 |
| rel-amazon / item-ltv | 17.20 | 30.69 | 10.50 |
| rel-amazon / user-ltv | 13.25 | 24.79 | 11.39 |
| rel-amazon / item-churn | 11.98 | 25.51 | 10.71 |
| rel-amazon / user-churn | 11.97 | 25.11 | 11.55 |
| rel-hm / user-churn | 8.25 | 27.69 | 19.94 |
| rel-trial / study-adverse | 8.16 | 11.95 | 1.13 |
| rel-trial / site-success | 7.41 | 16.13 | 1.47 |
| rel-event / user-attendance | 3.41 | 15.93 | 0.20 |
| rel-avito / user-visits | 3.06 | 11.75 | 0.70 |
| rel-avito / user-clicks | 2.46 | 10.98 | 0.70 |
| rel-event / user-ignore | 2.41 | 13.99 | 0.20 |
| rel-trial / study-outcome | 2.10 | 8.78 | 1.12 |
| rel-f1 / driver-position | 1.93 | 4.95 | 0.00 |
| rel-avito / ad-ctr | 1.32 | 9.83 | 0.70 |
| rel-f1 / driver-dnf | 1.30 | 3.70 | 0.00 |
| rel-event / user-repeat | 1.30 | 12.96 | 0.20 |
| rel-f1 / driver-top3 | 0.60 | 2.03 | 0.00 |

The run follows the [end-to-end runtime rule](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/docs/adding-a-model.md#shared-end-to-end-runtime-constraint) and [tuning regime](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/docs/tuning-regime.md#rough-runtime-constraints). KurveRSC applies the smaller of 23 hours and the supplied time limit. Local sampling does not measure NFS cleanup.

The extra pins [KurveRSC 0.3.1](https://github.com/kurveai/kurversc/blob/c97daeb8a0e6702ce137d5b373ddf5e174821eac/kurversc) and [GraphReduce 1.10.25](https://github.com/wesmadrigal/graphreduce/blob/833f7072f44fdc56de9ff5a63923519286f4548a/graphreduce). The inspected distributions matched the source snapshots and lock hashes. Both licenses classified as permissive. The CI lane imports the worker explicitly before running the adapter tests. The dated legacy entries have a separate extra. See [optional dependencies](https://github.com/PriorLabs/relarena/blob/80788a220d846011a4e5e7f8e873673f4aea2b91/docs/adding-a-model.md#6-optional-dependencies).

</details>

<details><summary>Validation thresholds, runtime and checks</summary>

For sensitivity estimates I reused the December 26 reference and delay components after verifying the deployed forecasts and selections were unchanged. The full 0.3.1 run supplies all reported task scores.

The local panel adds exactly one complete system to the 20 published entries. The candidate earned 2009.8 Elo at rank 2. The 95% gate accepted 14 of 21 proposals. The table below varies an additional minimum relative validation error reduction with both gate intervals and nominations held fixed. It uses the smaller reduction on confirmation and full validation. Error is MAE or one minus AUROC. The diagnostic substitutes an independently refitted reference only when a stricter threshold rejects the proposal. The recorded run remains unchanged.

| Additional floor | Proposals | Local Elo | Rank |
|---|---:|---:|---:|
| 0% | 14 | 2009.8 | 2 |
| 0.5% | 14 | 2009.8 | 2 |
| 1% | 14 | 2009.8 | 2 |
| 2.5% | 14 | 2009.8 | 2 |
| 5% | 8 | 1910.9 | 5 |
| 10% | 4 | 1872.8 | 7 |
| 20% | 1 | 1806.7 | 9 |
| 50% | 0 | 1784.2 | 11 |
| 101% | 0 | 1784.2 | 11 |

The extreme 101% point forces all references. This check does not vary confidence, the four-vote cap, support budgets, or graph depth. The 95% rule is the package default. Greedy selection stops when a vote no longer improves the calibration metric. The vote cap limits optimization on reused evidence. The eight-field and path limits and four or eight timing links bound join and feature cost. The same budgets can bind on a single database because schema width differs. No statistical guarantee follows from those limits.

The 21 system calls totaled 3.24 hours. Summed end-to-end wall time was 3.31 hours compared with 3.43 in the December 26 run. Other diagnostics ran concurrently. The longest task took 30.52 minutes. Sampled process-tree RSS peaked at 30.69 GiB and scratch usage at 42.63 GiB. All per-task scratch directories were empty after cleanup.

The [Linux CI job](https://github.com/PriorLabs/relarena/actions/runs/52134026788/job/161207328681) installed the exact extra and passed all 25 focused tests, including a real subprocess forecast. The portable package suite passed 964 tests with one Linux-only skip on this Mac. A separate historical mode references an older RelArena interface. Its 19 failures and 11 collection errors also occurred on the 0.3.0 source. The standalone PyPI installation completed both task types with CatBoost and scikit-learn in separate runs, without RelArena or RelBench.

</details>

<details><summary>Delay sensitivity and historical transfer</summary>

At delay d the multi-age pair, fresh pair and pooled fit receive relative weights sqrt(1+d), one and two. This is a smooth heuristic based on root-time error growth under independent increments. Only one database has naturally late requests, so the transfer evidence is limited. A prior double discount was sensitive to delay and date.

The following post-run sensitivity calculation keeps each selected recipe fixed. The rows vary the exponent of (1+d) from zero through one in steps of one quarter. The deployed exponent is one half. Zero restores the original equal split between the four fits and the pooled model. It does not re-run selection or determine the reported model.

| Step or delay scale | Local Elo | Rank |
|---|---:|---:|
| off | 1962.6 | 3 |
| quarter | 1983.7 | 3 |
| deployed | 2009.8 | 2 |
| three_quarters | 2009.8 | 2 |
| linear | 2003.9 | 2 |

With final recipes held fixed, delay weighting contributed 47.2 local Elo in this run. Only F1 supplies naturally late requests. The rule changes the reliability assigned to a fresh-only fit as its inputs become stale. The training grid also exposes the other fits to older snapshots. The square-root curve is a modeling assumption. There is no proof that the relative error follows this curve.

An earlier stress test refitted the reference used in the previous prototype from older training snapshots for all 21 tasks. It reserved the final third of distinct training dates, rounded down and limited to two through eight dates. At the first reserved date, the test recensored all sources, retained only mature historical labels and forecast a uniform sample of up to 16,384 later requests. The same fitted predictions were combined with and without delay weighting. The diagnostic excluded official validation and test targets and the challenger stage. It used two threads. It does not measure the full system or provide independent transfer evidence for this candidate.

| Database | Tasks improved | Clear gains | Clear losses | Mean relative error reduction |
|---|---:|---:|---:|---:|
| rel-amazon | 3 of 4 | 2 | 1 | -0.386% |
| rel-avito | 1 of 3 | 1 | 0 | -0.060% |
| rel-event | 2 of 3 | 1 | 1 | -1.093% |
| rel-f1 | 2 of 3 | 1 | 0 | +0.111% |
| rel-hm | 1 of 2 | 0 | 0 | -0.004% |
| rel-stack | 0 of 3 | 0 | 0 | -0.178% |
| rel-trial | 2 of 3 | 1 | 1 | +0.381% |

Eleven of 21 scores improved, including seven of nine regressions and four of twelve classifications. Six paired 95% entity intervals favored weighting, all on regression. Three favored fixed weights. Mean relative error rose by 0.194% across tasks. Only two databases improved on average. These results do not establish a general benefit.

</details>
