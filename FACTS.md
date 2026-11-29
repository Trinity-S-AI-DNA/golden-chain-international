# Company facts - the single source of truth

Status: authoritative. Last verified: 2026-10-09; sections 1, 3, 6, 7 and History
updated 2026-10-11; sections 1 to 7 and History updated 2026-10-31 for a
decentralised launch. Maintained in this repository, by pull request.

This file is the one place where facts about the company itself are recorded:
who owns what, the legal form, the funding, and the outcome of every programme
the company has applied to. It records no person's role in the company.

**Every other text must agree with this file.** That covers documents in this
repository, applications, decks, emails, posts, and anything an agent writes.
When another text disagrees, this file wins and the other text is corrected. If
this file is wrong, correct it here first, in a pull request that names where
the new fact comes from. Only after that may other texts change.

## Rules for anyone writing about the company, human or agent

1. **State only what is recorded here.** If a fact you need is not in this
   file, write "not established". Do not infer it, round it, or carry it over
   from an older document.
2. **Every fact carries a source and a date.** A statement with no source does
   not belong in this file.
3. **Private terms stay out of this public repository.** That means investment
   amounts, valuation caps, tax numbers, addresses, phone numbers and
   citizenship. They are held off-repo. Where one matters, this file says so and
   gives no value.
4. **Supersede, do not delete.** When a fact stops being true, move it to the
   History section with the date it stopped being true.
5. **Correct a known-wrong statement wherever it appears.** Section 7 lists
   wrong statements that have already reached outside readers. Never repeat
   them.

---

## 1. People and roles

This file records no person's role in the company, and no title such as
founder, director or decision-maker. The project launches decentralised
(Owner, 2026-10-31). Where a role is needed, write "not established".

Authorship is not a role in the company. It is recorded on the papers
themselves:

| Person | Authorship | Source |
|---|---|---|
| Dmitrii Vasilev | Author of TRI-27 / t27, GoldenFloat and the Golden Ruler numeric format catalog. ORCID 0009-0008-4294-6159 | The papers and the ORCID record |

**Full names only.** Always write a person's full name; never "Dmitrii" or
"Dima" alone, in any document, email or message. The arXiv author "D. Vasilev"
of arXiv:2607.09485 (hep-th, Ievlev / Vasilev / Yung) is an unrelated
namesake: Dmitrii Vasilev's own papers are the ones listed under ORCID
0009-0008-4294-6159.

## 2. Legal form

| Item | State as of 2026-10-31 | Source |
|---|---|---|
| Incorporated entity | **None.** The work is carried out under the Trinity S3AI / gHashTag name | Owner, 2026-10-09 |
| Planned entity | A company is planned. The vehicle under consideration is a **Delaware C-corporation**: it can register for US grants (EIN, SAM.gov UEI). Not yet filed. Who would hold its shares: **not established** | Owner, 2026-10-31 (supersedes Owner, 2026-10-09; see History) |
| ADGM / DIFC foundation | **Not pursued now.** ADGM's amendments of 2026-05-01 bar foundations used for non-profit purposes. Minimum initial assets are USD 50,000, in fiat only. The Hub71 route it was meant to serve closed on 2026-08-24 | Owner, 2026-10-09 |
| Armenia backup | Not pursued | Owner, 2026-10-09 |

Do not write "ADGM-registered", "UAE entity", "Abu Dhabi company" or
"relocating to Abu Dhabi". None of these is true.

## 3. Ownership and investment

| Item | Fact | Source |
|---|---|---|
| Equity | **No investors.** No company exists yet (section 2), so no equity has been issued | Owner, 2026-10-31; section 2 |

If an investor or adviser also does work for the company, that work goes in a
separate advisor agreement. It is never added to the investment terms.

### 3.1 Equity is not the token

Each row is a fact with its source. Where something is not yet a fact, the row
says "not established".

| Item | Fact | Source |
|---|---|---|
| Who holds equity | Nobody. There are no investors, and no equity has been issued (above) | Owner, 2026-10-31 |
| What equity carries | Equity carries no tokens and no token rights: no right to emission, to a pool, or to network payouts. Tokens are a separate incentive | Section 6, "Relation to equity" (Owner, 2026-10-09); `WHITE-PAPER.md` v0.9, section 7, legal posture (2026-10-10) |
| Money and the token | No investment money buys, supports or lists the token. There are no investors (above), no token sale is planned or authorised (section 6), and the project initiates no listing | Owner, 2026-10-11; section 6, "Token sale" (Owner, 2026-10-09); `WHITE-PAPER.md` v0.9, principle D9 (2026-10-10) |
| How anyone else gets $TRI | The token is not sold. Contributors and developers earn $TRI only as payment for verified work, through bounties and fees, never by buying | Owner, 2026-10-11; section 6, "Token sale" (Owner, 2026-10-09) |
| The five kinds of payment | BOUNTY, EXECUTOR_FEE, PROVIDER_FEE, VERIFIER_FEE and AUTHOR_ROYALTY. Each is payment for work, never a share of company profit, and each is tied to a verified receipt. A disagreeing receipt is slashed | Owner decision, 2026-10-10, on gHashTag/t27 issue 8613 (https://github.com/gHashTag/t27/issues/8613#issuecomment-6098242581); gHashTag/t27 `specs/verified/payout.t27` (a72281956, 2026-10-10) and `specs/network/pool.t27` (49461b70e, 2026-10-10) |
| Credits are non-transferable | Network credits are non-transferable until written counsel review opens a value gate, and are minted only on the chain of record | gHashTag/t27 issue 8613, the same comment; `specs/network/pool.t27` (49461b70e, 2026-10-10) |
| No token allocation | Neither the company nor any person holds a token allocation: no investor pool, no insider reserve, no airdrop | `WHITE-PAPER.md` v0.9, principle D7 (2026-10-10); section 6, "Deployed token" (ledger row E22) |
| Who may mint | **Not established.** How the authority to issue $TRI is held and bound is being restated for a decentralised launch. Until a row here says otherwise, write nothing about who mints | Owner, 2026-10-31 (supersedes Owner, 2026-10-11; see History) |
| Chain of record | TON is the only chain of record of $TRI. gHashTag/t27 `specs/trinet/tri-bridge.t27` makes TON the chain of record; other chains hold TRI only by lock-and-mint. Its claim status is DESIGN: no contract, vault, key or bridged token exists yet | Owner, 2026-10-11; `specs/trinet/tri-bridge.t27` (5fc049a2c, 2026-10-10), owner decision of 2026-10-09 |
| How the mint authority is bound on chain | Which key mints, and how the cap and the halving schedule bind it on TON: **not established** | - |
| The Base Sepolia testnet token | **Retired.** The TriToken contract on Base Sepolia (section 6) is a retired testnet experiment. It is not $TRI, and its supply is not $TRI supply. Its renounced ownership is a historical fact about that contract only: it does not bear on TON as the only chain of record. This answers gHashTag/t27 issue 8618 | Owner, 2026-10-11 |
| Value gates | Every value gate needs written counsel review first: a sale, a listing, transferable credits, a mainnet deployment. No counsel is engaged yet, so no value gate is open | Section 6; `FINANCE_AND_COMPLIANCE.md` sections 3 and 6 (2026-10-09); `WHITE-PAPER.md` v0.9, principle D6 (2026-10-10) |
| Counsel review of the issuing authority | **Not established.** No counsel has reviewed how the authority to issue $TRI is held | - |
| Price of one unit of work | **Not established.** Pricing by measured work units is open as gHashTag/t27 issue 8619 | gHashTag/t27 issue 8619 |

## 4. Funding and revenue

| Item | State as of 2026-10-31 | Source |
|---|---|---|
| Equity funding received into a company | None. No company account exists yet | Section 2 |
| Grants awarded | None | Section 5 |
| Revenue | Not established in this file. Claim revenue only after a source row is added here | - |

## 5. Programmes and applications

| Programme | Submitted | Outcome | Source |
|---|---|---|---|
| Hub71 Access Programme, Cohort 20 (Abu Dhabi) | Before the 21 August 2026 deadline | **Not selected**, notified 2026-08-24 | Hub71 email |

No other programme outcome is recorded here. A grant proposal once listed in
this section is in History.

## 6. Token

| Item | Fact | Source |
|---|---|---|
| Base Sepolia TriToken (retired) | **A retired testnet experiment. It is not $TRI, and its supply is not $TRI supply.** A historical fact about that contract only: its constructor mints the entire supply to MiningPool and renounces ownership in the same transaction. There is no founder, treasury or liquidity allocation | Owner, 2026-10-11; `paper/evidence_ledger.md` row E22 |
| Supply lock (retired contract only) | Historical, about the retired Base Sepolia contract above, not about $TRI. **100% of the supply is locked in MiningPool, by design, to keep the token out of securities-offering territory.** MiningPool holds 7,625,597,484,987 TRI, the full total supply. Ownership of both TriToken and MiningPool is renounced, so no key can mint, move or reallocate tokens. A token leaves the pool only as a reward for a verified compute proof from a registered chip, on a four-year halving curve set by EmissionController | Owner, 2026-10-09; ledger rows E22, E23; `plan/launch_readiness.md` |
| What the lock does not cover | $TRI is earned only by verified work: bounties, fees and royalties. Who mints, on TON, the chain of record: **not established** (section 3.1) | Owner, 2026-10-31 (supersedes Owner, 2026-10-11; see History) |
| Superseded token | TrinityToken on Ethereum Sepolia, from February 2026, carried a founder and treasury split. It is superseded and must not be cited as current | Audit addendum |
| Token sale | **None planned or authorised.** A public sale requires legal review first, and then a row in this file | Owner, 2026-10-09 |
| Relation to equity | Tokens are a separate incentive. Holding equity, or a SAFE, gives no right to tokens | Owner, 2026-10-09 |
| Issuing authority | **Not established.** Contributors and developers earn $TRI only as payment for verified work, through bounties and fees, never by minting. $TRI's only chain of record is TON (gHashTag/t27 `specs/trinet/tri-bridge.t27`). The Base Sepolia contract above is a retired testnet experiment and is not $TRI, so its renounced ownership does not bear on this authority | Owner, 2026-10-31 (supersedes Owner, 2026-10-11; see History) |

Some token configurations in other repositories carry a founder allocation or a
sale. They are not adopted, and they must not be cited.

## 7. Wrong statements already made - do not repeat

| Wrong statement | Where it appeared | Correct statement |
|---|---|---|
| "establishing the legal vessel at ADGM and relocating to Abu Dhabi" | `paper/hub71_form_answers.md`, an application that was not selected | No ADGM entity exists. The text is a historical record |
| "UAE ADGM / DIFC Foundation" as the planned legal vessel | This repository's README and description, until 2026-10-09 | See section 2 |
| That a business angel holds 0.5 percent of the equity under a SAFE, or that the company has any investor | This file until 2026-10-11; `README.md`, `GREEN-PAPER.md` v0.1, `WHITE-PAPER.md` v0.9 and `FINANCE_AND_COMPLIANCE.md` until the same date | There are no investors, and no equity has been issued (Owner, 2026-10-31) |

Two earlier rows, about a title given to a person and about a person's
location, were withdrawn on 2026-10-31. This file records neither (section 1).

## History

| Period | Statement that was then current | Superseded by |
|---|---|---|
| 2026-07-02 to 2026-10-09 | Planned legal vessel: UAE ADGM / DIFC Foundation, with Armenia as backup | Section 2, 2026-10-09 |
| 2026-07-29 to 2026-08-24 | Hub71 Cohort 20 application in preparation, closing 21 August 2026 | Section 5: not selected |
| 2026-10-09 to 2026-10-11 | A verbal equity arrangement was recorded in section 3 | Withdrawn on 2026-10-11; section 3 (Owner, 2026-10-11) |
| 2026-10-09 to 2026-10-11 | Section 6 described the TriToken contract on Base Sepolia as the deployed token, and how it related to the issuing authority was not established | Section 6, "Base Sepolia TriToken (retired)": a retired testnet experiment, not $TRI (Owner, 2026-10-11) |
| 2026-10-09 to 2026-10-11 | Section 6, "What the lock does not cover": the company and any investor receive tokens only the way anyone else does, by earning them through the pool (the retired contract's MiningPool); selling compute hardware with a promise of token income, selling or pre-selling tokens, listing them on an exchange, or marketing them as an investment would each change the legal analysis and need legal review first (Owner, 2026-10-09) | Section 6, "What the lock does not cover" (Owner, 2026-10-11). The legal-review red lines stand in `FINANCE_AND_COMPLIANCE.md` section 3 |
| 2026-10-09 to 2026-10-31 | Section 1 recorded the roles of three named people, and the founder's own role, residence and decision-making authority | Section 1: no person's role is recorded; the project launches decentralised (Owner, 2026-10-31) |
| 2026-10-09 to 2026-10-31 | Section 2 recorded that the company would be registered in one person's name, with that person holding all shares at formation; section 3 recorded that person as holder of 100% of the equity | Sections 2 and 3: who would hold shares is not established; no equity has been issued (Owner, 2026-10-31) |
| 2026-04-17 to 2026-10-31 | Section 5 recorded a US federal grant proposal (submitted 2026-04-17 through a partner organisation, returned 2026-08-08 as non-conforming because two administrative forms were missing) and a registration lesson from it | Section 5: only the Hub71 row remains (Owner, 2026-10-31). No other programme is a current fact |
| 2026-10-11 to 2026-10-31 | Sections 3.1 and 6 recorded that one named person held the sole authority to issue (mint) $TRI, on TON | Sections 3.1 and 6: **not established** (Owner, 2026-10-31). Open: how the authority is held under a decentralised launch; `gHashTag/t27` `specs/trinet/mint_authority.t27` still states the earlier rule |
