# The Volatility Index (VIX)

# This talk:

- We will introduce something called the Volatility Index. It's an index commonly referred to as "the fear index". Originally introduced in 1993, it was later overhauled using a new formula in 2003. 
- I'll tell a little of the story behind why this change was made and why it's interesting from a mathy perspective. 
- Assume you have 0 finance knowledge.
- Assume you're comfortable with undergraduate calculus (II)
- We'll do a little stochastic calculus together (I'll introduce Ito lemma in an intuitive way)

# Introduction and motivation: financial markets and fear
- The fundamental question we're trying to answer is "how do we measure future-facing uncertainty in financial markets?" 
- One intuitiion is to use historical data to observe trends, then assume those trends carry information about future volatility, and then call it a day. 
- Any attempt to do this either (or both) 1) assumes a particular model and 2) only looks backward, not ahead.

# No arbitrage -- why we don't need to model the future to price things fairly

- Consider a Future contract
- Show that the unambiguous price (assuming there is a risk free rate $r$) is $S_0 e^{-r T}$, with no ambiguity, and you don't need to assume anything about how the stock price will move!
- You can extend this argument, in a more complicated way, to options... however you do need to assume a model for stock prices (Black-Scholes assumes constant volatility Brownian motion in the log of the stock) // wait so earlier I said you dont need to assume a model for futures, why do we need to assume a model for options? Is it because of the risk-neutral expectation part? I think I don't understand why risk-neutral valuation shows up. Also, I think Black-Scholes introduced it like the random walk is the assumption for how the stock ACTUALLY moves, not some abstract risk-neutral measure, so what does it really mean to say it's a risk neutral measure?

- Big takeaway: assuming no arbitrage fixes prices.
- No arbitrage => risk neutral measure exists.
- In fact the opposite is also true (not sure if this is relevant for the talk) 

# Okay, so let's write down an expression for what we want to compute

- We want something that measures future volatility.
- So let's denote the continuous time series as $\sigma_t^2$
- What we want is something like Average of $\sigma_t^2$ over a future time period. 
- Let $t$ be the current time and $T$ be the future time horizon we're interested in.
- What we want: $\frac{1}{T - t} \int_t^T \sigma_t^2 \dd t$. 

# That's cool. How do we calculate that?

- Assume a model for $\sigma_t^2$ and estimate? -- Indeed, people have written papers about this!
- Another approach is the Old 1993 VIX (VXO) which uses the fact that options prices contain information about future volatility and synthesizes a number which has units of volatility, and is averaged over options contracts. It's intuitive, and has the right 'units' but its theoretical bones are wobbly. The justification is more empirical. 

# A detour? 

- The Neuberger paper (1994) "the log contract" 
  - Comment on its original motivation toward volatility modeling
  - its significance not fully realised until almost 10 years later when people realised no one cares about the thing its modeling (log F) we care about what it's equal to on the RHS (where average future volatility appears in a model independent way!)
- End the slide by showing the formula rearranged with the expected future volatility on the left and the 2 (log F_t - E[log F_T]) on the right
  
# We have this nice formula, but what can we do with it? 

- Notice that on the LHS we've singled out the thing we want. Beautiful.
- But the thing on the right? That requires us to take an average which gives today's market price for the log F_t contract. We don't know that probability distribution. So we're screwed? 
- Take a second to think about what information is used to _price_ log F_t contract... 
- Remember the author's original motivation was to devise a volatility hedging instrument.
- What other contracts care about volatility? Options. So let's just assume that markets don't allow arbitrage, then that means the option prices are also given by a risk neutral measure. 
  - // side note for me: you could argue that futures care about volatility too (seems intuitive) but if you go back to our no arbitrage argument, the final formula doesn't have volatility show up at all, so actually volatility is apparently not something we care about when pricing futures. 
- So if we can express the log contract payoff in terms of options, then as long as we have access to option prices we can compute the RHS.
  
# The Carr-Maddan formula to the rescue. 

// Things I need to include:
- some actual practical stuff about the VIX.
- show a time series of what the VIX looks like historically
- show that it spikes in uncertain times (Jul/Aug 2024 there was a spike I think, because of Donald Trump shooting?)
- In practice does it really measure future volatility? How good is it? Does it matter?