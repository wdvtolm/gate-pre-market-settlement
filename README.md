# gate.io pre market: what you're buying, when the tokens arrive, and what happens if the seller never delivers (rules, payouts, and past listings)

Gate.io's Pre-Market is an over-the-counter market for tokens that aren't listed on spot yet, quoted in USDT. Sellers post collateral to guarantee they deliver, and if they miss the delivery deadline the platform keeps 10% of that collateral as a fee and pays the other 90% to the buyer. Buyers pay the full order value upfront and then wait.

What follows is the part that decides whether this is worth your money: how orders are matched, the four ways a position can end (delivery, default, listing delay, listing cancellation), what the 2024 listings show about the usual rhythm, and the cases where you should leave this alone.

> **Quick read**
> - **What it is:** an OTC order book for pre-listing tokens, priced in USDT, with both sides paying trading fees upfront and sellers posting refundable collateral.
> - **Suits:** traders with a view on a token before its spot listing who can leave funds locked until the delivery window closes.
> - **Doesn't suit:** anyone who might need that money back before delivery, or who won't read the delivery dates.
> - Live projects, collateral rates and fee rates are set per listing, so confirm them on the page: 👉 [Open Gate.io Pre-Market](https://www.gate.com/pre-market?ref=BVgVBl9c)

## How Gate.io pre market trading actually works

It's an order book, not a liquidity pool. Gate's own wording: "Gate Pre-Market Trading is an Over-the-Counter (OTC) trading service that allows investors to buy and sell new tokens before their official listing. It enables users to set prices and trade tokens at anticipated rates before public trading begins."

There are two ways to take a position. A **maker** posts an order at a price they choose and waits. A **taker** fills an order that's already sitting there. Both end up in the same contract with the same obligations, and you can be a buyer or a seller in either role.

Three mechanics carry all the risk:

- **Everything is priced in USDT.** The announcements state it plainly: all transactions are priced in USDT.
- **Both sides prepay the trading fee.** Buyer and seller each pay before the match settles, not out of proceeds afterwards.
- **Sellers post collateral.** The amount follows a collateral rate set for that token, and the full collateral is returned once delivery succeeds.

Order handling is strict. Only unfilled orders can be canceled. Once your order matches a counterparty it's locked, and unfilled orders are automatically canceled when the Pre-Market period for that token ends.

| Role | What you commit | Paid upfront | If the trade fails |
| --- | --- | --- | --- |
| Buyer (maker or taker) | A USDT price for tokens that aren't trading on spot yet | Order value + trading fee | What you paid is refunded, plus 90% of the seller's collateral as compensation |
| Seller (maker or taker) | Delivery of the tokens inside the delivery window | Collateral + trading fee | 10% of collateral kept by the platform as a fee, 90% paid to the buyer |

A seller has to hold enough tokens in their unified or spot account during the delivery window. The transfer to the buyer happens from there.

## Where the money goes in four scenarios

Most write-ups cover only the clean case. There are four outcomes that matter, and the difference between them is where your USDT ends up.

**1. Normal delivery.** The seller keeps the tokens funded, the delivery window opens, and the tokens move to the buyer's account. The seller's collateral is returned.

**2. The seller defaults.** This is the number to remember: 10% of the collateral is retained by the platform as a fee, and 90% is paid to the buyer. The buyer also gets back the full amount they paid. On the buy side, the delivery step is described as: if the seller delivers on time you receive tokens, otherwise you receive an indemnity and a full refund of what you paid. Note that the compensation arrives in USDT, not in the token. If the token ran up after listing, the clause doesn't make up the difference.

**3. The listing is delayed.** Orders that already executed stay valid. New delivery times go out through Gate announcements and email, so the position stays open until the revised window. Your capital stays committed for longer than you planned.

**4. The listing is canceled.** Every Pre-Market order is voided. Frozen collateral comes back within one working day and no trading fees are charged.

👉 [See the current Pre-Market listings and their delivery windows](https://www.gate.com/pre-market?ref=BVgVBl9c)

| Scenario | What happens to your order | Where the money goes |
| --- | --- | --- |
| Seller delivers on time | Settles as agreed | Tokens to buyer, collateral returned to seller |
| Seller misses the deadline | Buyer is compensated | 10% of collateral to the platform, 90% to the buyer, buyer's payment refunded |
| Listing postponed | Executed orders remain valid | Stays locked until the new delivery time, announced by email and announcement |
| Listing canceled | All orders voided | Collateral refunded within one working day, no trading fees charged |

## What the 2024 listings show about the rhythm

Gate opened these markets one project at a time rather than running a permanent board. In May 2024 the announcements came roughly a week apart.

EigenLayer (EIGEN) opened on 2 May 2024, with a max supply of 1,670,000,000. EigenLayer is an Ethereum restaking protocol that lets staked ETH or liquid staking tokens be reused on the consensus layer. LayerZero (ZRO) followed on 9 May 2024, an omnichain interoperability protocol built on gas-efficient, non-upgradable smart contracts. Its max supply was listed as **TBC** in the announcement, meaning it wasn't fixed at publication. Notcoin (NOT) opened on 10 May 2024, a Telegram tap game designed to pull non-crypto users in, with a max supply of 102,719,221,714.

The pace continued through the year: Orderly Network (ORDER) on 19 July 2024, Swell Network (SWELL) on 30 August 2024, and Major (MAJOR) on 17 October 2024.

| Token | Pre-Market launch | Max supply at announcement | What the project was |
| --- | --- | --- | --- |
| EIGEN | 2 May 2024 | 1,670,000,000 | Ethereum restaking protocol reusing ETH on the consensus layer |
| ZRO | 9 May 2024 | TBC (not fixed at announcement) | Omnichain interoperability protocol |
| NOT | 10 May 2024 | 102,719,221,714 | Telegram-based tap game |
| ORDER | 19 July 2024 | Not stated | Orderly Network |
| SWELL | 30 August 2024 | Not stated | Swell Network |
| MAJOR | 17 October 2024 | Not stated | Major |

Those are 2024 listings, not a list of what's available now. The Pre-Market page separates **Latest Projects** from **Historical Projects** and lists each one with price in USDT, issued amount, total and 24h volume, delivery start and end dates, and status, with a My Orders tab for your own positions. Treat that board as the only current source.

The other thing this history shows: a pre-market price is a guess about a token that doesn't trade yet. Gate's own marketing language uses "potentially acquire trending tokens at lower costs compared to the market listing price." Potentially is the operative word, and nobody on either side of the trade is obliged to be right.

## Risks, LTV, and the cost that isn't in the fee schedule

Gate's disclaimer is short and worth reading twice: "Pre-Market trading carries various risks, including limited liquidity, large bid-ask spreads, and price uncertainty."

Limited liquidity means your fill price can be far from where the token eventually opens. Price uncertainty means the entire premise of the trade, that the pre-listing price is a discount, can be wrong. Wide spreads mean a maker order at your price may sit unmatched until the period ends and gets auto-canceled.

LTV is set per token and isn't a fixed formula. Gate says it "takes into account various factors, including the riskiness of the token itself and the market conditions," and points users to the trading page for the specific token's terms. So the borrowing terms you see on one project tell you nothing about the next one.

Then there's the cost that no clause covers. A buyer whose seller defaults gets USDT back plus 90% of the collateral, which is a fair outcome on paper. If the token listed and doubled while you were waiting, you missed that move entirely and the compensation doesn't touch it. The same applies to a seller who locks tokens through a delivery window while the price moves against them.

Who should skip this:

- Anyone who may need the USDT before the delivery window closes. Matched orders cannot be canceled, full stop.
- Anyone who hasn't checked the delivery start and end dates for that specific token.
- Anyone buying on the assumption that pre-listing always means cheaper.

## FAQ

**Can I cancel an order after it's filled?** No. Only unfilled orders can be canceled. Filled orders stay open until delivery completes.

**Is there a fee if delivery fails?** Yes. The failed-delivery fee is the 10% slice of the seller's collateral, and it's only refunded if the order was never filled or the token's listing is canceled.

**How is LTV determined?** By the token's own risk profile and current market conditions, set per project. Check the individual token page rather than assuming a platform-wide rate.

**What happens if the token's listing is canceled?** All Pre-Market orders are voided, frozen collateral is refunded within one working day, and no trading fees are charged.

**What if the listing is just postponed?** Executed orders stay valid and you get the new delivery time by announcement and email.

The full terms sit in Gate's Pre-Market FAQ and beginner's guide: 👉 [Read the official Pre-Market FAQ](https://www.gate.com/help/pre-market_trading/pre-market/35226?ref=BVgVBl9c)

## How to decide before you place an order

Three profiles, three different moves.

**You want a small, defined-risk test.** Use a maker buy order at a price you'd be happy to hold at, sized so that locked funds until delivery don't affect anything else you're doing. Check which project is actually open first.

**You're hunting a pre-listing discount.** Compare the pre-market price against your own estimate of the listing price, then check how long the delivery window runs. A discount that ties up capital for weeks is a different trade from one that settles in days.

**You're considering the sell side.** The collateral is the risk. A 10% slice of it is what you lose on a missed deadline, and the only way to size that properly is to confirm the collateral rate on that token's page before you post.

Two things to confirm at the moment you order, every time: the delivery start and end dates, and the collateral rate for that specific token. Everything else on the page changes per listing.

👉 [Check live projects, delivery dates and terms on Gate.io Pre-Market](https://www.gate.com/pre-market?ref=BVgVBl9c)
