# Sentient Trading Society (STS): Psychology Frameworks, Cognitive Blindspots and Execution Discipline

## 1. Introduction: The STS Approach to Trading Psychology

The Sentient Trading Society (STS) approaches trading psychology through systematic reasoning, statistical evidence, behavioural awareness, and disciplined execution.

STS argues that psychological difficulties frequently originate from uncertainty surrounding an unverified trading strategy. When traders do not understand their system's expected performance, they are more likely to rely on intuition, emotional reassurance, and improvised decisions.

The STS framework addresses these problems by combining:

- Critical thinking and logical reasoning.
- Awareness of cognitive biases.
- Statistical understanding of trading outcomes.
- Mechanical strategy execution.
- Emotional regulation.
- Operational discipline.
- Environmental and social awareness.
- Continuous self-analysis and improvement.

The central objective is to develop a trading process in which important decisions are made before execution, supported by evidence and clearly defined rules.

STS distinguishes between having emotions and acting on them. Traders will inevitably experience fear, excitement, frustration, and uncertainty. The objective is to prevent these responses from changing an already validated trading process without a corresponding evidence-based reason.

### 1.1 The Need for Control

STS references the academic work *Born to Choose: The Origins and Value of the Need for Control* by Lauren A. Leotti, Sheena S. Iyengar, and Kevin N. Ochsner.

The research is used to support the observation that people place considerable psychological value on feeling that they influence their circumstances.

This preference can affect trading behaviour.

For example:

1. A trader experiences an uncomfortable drawdown.
2. The trader feels uncertain about the next outcome.
3. Making an additional decision creates a temporary feeling of control.
4. The trader modifies an entry, exit, stop, or position.
5. The resulting action may contradict the original testing.
6. The trader has introduced an untested variable into the strategy.

STS considers this desire for control an important source of unnecessary discretionary interference.

**Practical rule:** When uncertainty appears, investigate whether the trading system lacks sufficient evidence or whether an emotional response is creating pressure to intervene.

### 1.2 Psychology Must Be Built Around a Verified Edge

STS places strategy validity ahead of psychological reinforcement.

A trader cannot reliably execute a strategy with confidence when they do not know:

- Its historical expectancy.
- Its expected win rate.
- Its average winning and losing outcomes.
- Its maximum peak-to-trough drawdown.
- Its likely losing streaks.
- Its performance across different market conditions.
- Its actual trading costs.
- Its conditions for failure.

The trader should establish these figures before expecting psychological discipline to operate consistently.

STS therefore treats psychology as closely connected to the quality of the underlying trading process.

---

# 2. Logical Reasoning and Cognitive Blindspots

The STS **Logical Fallacy Handbook**, also known as **Cognitive Blindspots**, identifies reasoning errors that can interfere with strategy development, trading decisions, and interactions with other market participants.

The framework encourages traders to identify flawed reasoning before it becomes an execution problem.

## 2.1 Correlation Versus Causation

These are fundamentally different relationships.

**Correlation** describes an observed relationship in which two variables appear to change together.

**Causation** requires an explanation of how one factor produces or contributes to the other.

A relationship between two market variables does not establish that one drives the other.

### Example

Suppose a trader notices that a rise in Nasdaq futures has repeatedly occurred before an upward movement in gold during a limited observation period.

The trader concludes that algorithmic participants must be redirecting capital between the two markets.

The observations establish a possible correlation. They do not establish the proposed mechanism.

Other explanations may exist, including coincidence, separate market influences, or an insufficient sample.

### STS Decision Rule: Why Before What

Before accepting a trading relationship:

1. Identify the observed pattern.
2. Establish whether the relationship is statistically meaningful.
3. Investigate the proposed underlying mechanism.
4. Determine whether the mechanism is plausible in the selected markets.
5. Examine alternative explanations.
6. Establish what evidence would invalidate the explanation.
7. Only then consider constructing a trading rule.

Do not treat an attractive historical relationship as a causal explanation.

## 2.2 Inductive Reasoning

Inductive reasoning involves forming a broader conclusion from a collection of observations.

It can be useful for generating hypotheses, but it becomes unreliable when a small number of examples are treated as sufficient evidence.

For example, witnessing several successful occurrences of a candlestick formation does not establish that the formation has positive expectancy.

STS encourages moving beyond repeated observation towards a clearly defined mechanism and proper statistical testing.

### Practical Checklist

- [ ] Identify whether the conclusion comes from examples or established principles.
- [ ] Determine how many observations support the claim.
- [ ] Consider whether unsuccessful examples have been overlooked.
- [ ] Identify alternative explanations.
- [ ] Establish a suitable testing sample.
- [ ] Reject conclusions that cannot survive objective examination.

## 2.3 Statistical Laziness

STS uses **Statistical Laziness** to describe accepting limited observations when more rigorous investigation is required.

This can occur when traders:

- Evaluate strategies using a handful of trades.
- Rely on recent profitable periods.
- Ignore unsuccessful examples.
- Avoid collecting complete trade records.
- Fail to include transaction costs.
- Prefer visually convincing results over statistical evidence.

### Emotional Validation

STS identifies an additional problem: traders can become emotionally attached to an idea.

Once a trader has invested substantial time in developing a strategy, contradictory evidence may become uncomfortable.

The trader may then:

1. Reduce the sample being tested.
2. Delay completing the backtest.
3. Ignore unfavourable results.
4. Search for explanations that protect the original hypothesis.
5. Avoid creating an alternative system.

This behaviour protects the trader's existing belief rather than improving their understanding.

### STS Recommendation

The source recommends aiming for at least 100 trades per instrument and setup as a practical starting guideline.

The number should be considered alongside the strategy's complexity, outcome distribution, market conditions, and other validation requirements.

A larger sample is generally preferable to accepting a result based on insufficient observations.

## 2.4 Imbalanced Execution Priority

**Imbalanced Execution Priority** describes a source of statistical noise that can occur when multiple instruments and setups compete for a limited number of simultaneous trading positions.

STS associates this problem with path dependence and sensitivity to initial conditions.

### How It Develops

Consider a trader operating four instruments with two possible setups on each, while permitting only two open positions.

The sequence may develop as follows:

1. Two setups trigger and open positions.
2. Three additional opportunities form while those positions remain active.
3. The trader cannot take the additional trades because the exposure limit has been reached.
4. The missed opportunities are determined by which earlier trades happened to open first.
5. The initial trade outcomes then influence which subsequent opportunities can be taken.
6. The strategy's future execution path becomes dependent on its starting position and previous outcomes.

Two otherwise identical implementations can therefore generate different results because their initial trade sequences differ.

This introduces a source of variation that is unrelated to the intended strategy logic.

### Why It Matters

The problem affects both backtesting and live deployment.

A different starting point can produce a different sequence of occupied positions, missed entries, exits, and later opportunities.

The resulting performance difference may reflect execution scheduling rather than the quality of the underlying trading rules.

### STS Mitigation Framework

**1. Consistent Trading Windows**

- Define the permitted trading sessions.
- Use the same starting conditions consistently.
- Select hours that fit the trader's actual availability.

**2. Fixed Swing-Trading Cut-Offs**

- Establish a predetermined closing or reset point.
- Consider monthly or quarterly cut-offs.
- Combine these with maximum holding periods where appropriate.
- Account for financing and execution costs.
- Avoid searching historical data for an artificially optimal closing date.

**3. Separate Entry Triggers**

- Identify independently operating setups.
- Test them separately.
- Avoid cancelling one opportunity in favour of another through subjective selection.
- Where practical, isolate their execution and risk allocation.

**4. STS Style Risk Isolation**

- Allocate one strategy to one account where practical.
- Keep the market or asset-class scope clearly defined.
- Separate the performance records of different strategies.

**5. Consistent Session Starting Times**

A day-trading system should begin at its predefined time rather than an inconsistently chosen starting point.

**6. Maximum Holding Times**

Swing strategies may use a fixed maximum holding period.

STS gives a three-day holding period as an illustrative example, provided it is compatible with the strategy and its trading costs.

The value must be established through operating requirements, not repeatedly optimised to produce the most attractive historical results.

---

# 3. Learning to Think Independently

STS distinguishes between following instructions and understanding the reasoning that supports them.

A trader who copies a successful example may learn how to reproduce that particular action without understanding why it was selected.

Independent strategy development requires the trader to:

1. Understand the market behaviour.
2. Form a hypothesis.
3. Explain the relevant mechanism.
4. Translate the idea into rules.
5. Test its validity.
6. Analyse its weaknesses.
7. Improve or replace the system when evidence requires it.

### STS Principle: Independent Thinking

Trading development requires active reasoning rather than accumulating disconnected concepts.

A trader should be able to explain their decisions without relying on an educator's authority, a chart annotation, or an unexplained trading technique.

## 3.1 Learning from Trading Communities, Debates and Modern Society

STS applies logical reasoning beyond strategy construction.

The way traders interact with others can influence how they process information, respond to disagreement, and evaluate trading ideas.

Social environments can reinforce:

- Unsupported assumptions.
- Emotional responses.
- Overconfidence.
- Weak statistical standards.
- Poor risk practices.
- Dependence on external approval.

The trader should learn to recognise these influences instead of accepting every opinion encountered in trading communities.

---

# 4. Logical Fallacies: Recognition and Practical Responses

The following concepts retain their original STS names.

## 4.1 Posturing, False Assertions and Appeal to Authority

### Psychological Posturing

**Psychological Posturing** occurs when someone attempts to establish authority through confidence, aggression, or an exaggerated presentation of experience without providing adequate evidence.

A confident delivery does not establish that a trading conclusion is correct.

STS recommends distinguishing genuine expertise from reputation management.

### Evidence-Based Alternative

When assessing a trading claim, consider requesting:

- Unedited desktop trading footage.
- Statements from regulated trading environments.
- Reproducible historical testing.
- Independent evidence.
- Relevant peer-reviewed research.
- An explanation of the strategy's underlying mechanism.

### Behavioural Decision Rule

1. Remain composed during disagreements.
2. Evaluate the claim rather than the person's presentation.
3. Ask for evidence where the claim matters to your decisions.
4. Do not respond with personal attacks.
5. Disengage when the discussion becomes unproductive.

The person making the claim carries responsibility for supporting it.

## 4.2 Sunk Cost Fallacy

The **Sunk Cost Fallacy** occurs when traders continue supporting a failing method because they have already invested considerable time, effort, or money into it.

The emotional difficulty of abandoning previous work can become greater than the willingness to assess its present value.

### Example

A trader has spent several years developing an intuitive method.

Despite repeated poor performance, the trader continues because abandoning it would mean accepting that the earlier investment did not produce the desired result.

### Corrective Framework

1. Assess the current evidence independently of past effort.
2. Determine whether the strategy still has a valid mechanism.
3. Examine its expectancy and execution costs.
4. Identify whether the original assumptions remain relevant.
5. Replace the method where the evidence no longer supports it.

Previous effort cannot establish future profitability.

## 4.3 Straw Man Fallacy

The **Straw Man Fallacy** occurs when someone changes the meaning of another person's statement and responds to the altered version.

For example, a trader may explain that long positions in one particular futures instrument contribute substantially to their returns.

Another person may distort the statement into a suggestion that everybody should only trade that instrument in the long direction.

The original point has now been replaced by an easier claim to criticise.

### Corrective Framework

- Restate the original argument accurately.
- Identify whether the response addresses the actual statement.
- Correct misinterpretations immediately.
- Return the discussion to the original subject.
- Avoid allowing unrelated arguments to replace the question being investigated.

## 4.4 Appeal to Tradition

The **Appeal to Tradition** assumes that a method should remain effective because it has worked previously or has been used for a long time.

STS identifies this as particularly dangerous in financial markets because liquidity provision, participant behaviour, technology, and economic conditions evolve.

The Society describes declining strategy effectiveness as **Edge Decay**.

### Edge Decay

**Edge Decay** refers to the deterioration of a strategy's advantage as the conditions supporting its original effectiveness change.

Potential contributors include:

- Changes in algorithmic liquidity provision.
- Competition from other market participants.
- Changes in market structure.
- Shifts in macroeconomic conditions.
- Changes in how prices incorporate information.

### Decision Rule

Do not assume a strategy will continue working simply because it has performed well historically.

Monitor the mechanisms supporting the edge and evaluate performance against its expected statistical behaviour.

## 4.5 Loaded Question

A **Loaded Question** is structured around an assumption that has not been established.

It can be used to create pressure, restrict the available responses, or make someone defend a position they never actually adopted.

STS particularly warns about manipulative questions from educators who attempt to discourage independent experimentation.

### Example

An educator may suggest that a student should abandon independent testing and simply trust the educator's strategy.

This framing presupposes that the independent work is unnecessary and that the educator's method deserves unquestioned acceptance.

### Corrective Framework

1. Identify the assumption contained in the question.
2. Determine whether the assumption is true.
3. Refuse to accept an unsupported premise.
4. Reframe the question accurately.
5. Retain responsibility for independent analysis and testing.

## 4.6 Begging the Question

**Begging the Question** occurs when an explanation assumes the conclusion it is supposed to establish.

For example, describing a strategy as dependable because its entries are supposedly precise does not demonstrate that those entries provide positive expectancy.

The claim needs independent evidence.

### Corrective Framework

Ask:

- What is being claimed?
- What evidence supports it?
- Is the evidence independent of the original claim?
- Has the strategy been tested objectively?
- Does its performance survive realistic costs?

## 4.7 Circular Reasoning

**Circular Reasoning** uses a conclusion as its own justification.

A statement that a strategy works because its setup appears, or because an educator says the pattern is effective, provides no independent explanation.

### STS Alternative

A defensible explanation should connect:

1. An established market behaviour.
2. The mechanism responsible for that behaviour.
3. The instrument and conditions in which it occurs.
4. The strategy rules designed to exploit it.
5. Supporting historical and execution evidence.

The explanation must introduce information that can be evaluated independently.

## 4.8 Techno-solutionism

**Techno-solutionism** is the assumption that technology can independently resolve the difficult parts of trading.

STS applies this particularly to AI and automated research.

Technology cannot replace the knowledge needed to determine:

- Whether market data is reliable.
- Whether a hypothesis makes economic sense.
- Whether a test contains bias.
- Whether a strategy is overfitted.
- Whether execution assumptions are realistic.
- Whether the system's risk is acceptable.

### Appropriate Use of Technology

AI and automation can assist with:

- Research organisation.
- Statistical calculations.
- Testing workflows.
- Technical documentation.
- Programming assistance.
- Data handling.

The trader must still understand the market, evaluate the outputs, and validate the results.

## 4.9 False Equivalence

**False Equivalence** treats two activities as identical despite important differences in their underlying mechanics.

STS uses the comparison between gambling and trading.

Both involve financial risk and statistical outcomes, but the source distinguishes games with predetermined odds from trading strategies whose outcomes depend on market conditions, execution, risk, and the effectiveness of the underlying edge.

### Corrective Framework

When comparing two activities:

1. Identify what they have in common.
2. Identify where their mechanics differ.
3. Examine how their probabilities are determined.
4. Consider whether the participant can establish a genuine advantage.
5. Avoid treating a shared characteristic as proof that the activities are equivalent.

STS's position is that rigorously tested trading can have positive expectancy, while an unsupported trading method may be functionally indistinguishable from a negative-expectancy speculative activity.

### Social Response

Where someone is unwilling to examine the distinctions, STS recommends avoiding prolonged arguments.

The practical sequence is:

**Disengage → Research Privately → Improve.**

---

# 5. Real-Time Emotional Regulation

STS's **Real Market Psychology** material focuses on recognising emotional responses before they alter execution.

The objective is to identify triggers, understand their effect, and introduce a predefined response.

## 5.1 Recognising Panic

Panic can arise when a trader experiences a sudden increase in perceived financial risk.

This may be particularly relevant to short-term traders, especially when position sizes increase or volatility becomes uncomfortable.

### Physical and Cognitive Indicators

STS identifies the following warning signs:

- Elevated heart rate.
- Tightness in the chest.
- Rapid or repetitive thoughts.
- Difficulty making decisions.
- Freezing or hesitation.
- A sense of helplessness.
- A sudden feeling of heat associated with stress.

After a session, the trader may also experience:

- Shakiness.
- Restlessness.
- Embarrassment.
- Uncertainty.
- Emotional exhaustion.

### Real-Time Response Protocol

When these symptoms appear:

1. Recognise that an emotional response is developing.
2. Stop making unplanned trading decisions.
3. Take a brief pause where the strategy and execution conditions permit.
4. Regulate breathing and allow the immediate reaction to settle.
5. Return to the predefined trading rules.
6. Do not modify an active position solely to obtain emotional relief.
7. Review the incident after the session.

If a valid setup remains active after the pause, its execution should still follow the original rules.

The trader should not interpret panic as evidence that the market or strategy has changed.

## 5.2 Identify Personal Emotional Triggers

STS recommends recording the circumstances that repeatedly produce strong emotional responses.

Examples include:

- Several consecutive stop losses.
- Large monetary drawdowns.
- Sudden increases in volatility.
- A missed opportunity.
- An unusually large winning trade.
- Unexpected position exposure.
- A trade moving rapidly towards its stop.

### Trigger Management Checklist

- [ ] Record the event that produced the reaction.
- [ ] Identify the physical and cognitive symptoms.
- [ ] Determine whether the response influenced execution.
- [ ] Review the strategy's expected behaviour under those conditions.
- [ ] Establish a specific response for future occurrences.
- [ ] Check whether the strategy's operating demands are sustainable.

Repeated recognition and correct responses can help weaken the connection between an emotional trigger and an impulsive action.

## 5.3 Assess Timeframe and Session Compatibility

STS argues that a strategy can be statistically valid while being operationally unsuitable for a particular trader.

For example, a highly demanding intraday strategy may require more continuous attention than the trader can comfortably provide.

The solution may involve changing the strategy's operating conditions through proper research.

Possible adjustments include:

- Using a higher timeframe.
- Reducing the number of trading hours.
- Selecting a more manageable session.
- Reducing position size.
- Designing a less demanding execution process.

These changes must be incorporated into the testing process before deployment.

**Decision rule:** Do not sacrifice long-term wellbeing to maintain an unnecessarily demanding trading schedule.

---

# 6. Narrative Building and Emotional Reasoning

## 6.1 Narrative Building

**Narrative Building** occurs when the trader invents an explanation to make an uncomfortable or unpredictable outcome feel understandable.

For example, following several losing trades, a trader may begin attributing ordinary market movements to hidden intentions or deliberate institutional interference.

STS considers this a form of psychological self-reassurance.

The explanation can temporarily reduce uncertainty while distracting the trader from the actual evidence.

## 6.2 Micro-Coping Mechanisms

**Micro-Coping Mechanisms** are small mental adjustments used to relieve discomfort without resolving the underlying problem.

In trading, they may include:

- Creating an explanation for an unexpected loss.
- Reinterpreting failed setups.
- Searching for reassuring market narratives.
- Avoiding unfavourable statistics.
- Repeatedly analysing imagined participant intentions.

These behaviours can reinforce emotional reasoning.

## 6.3 Recognising Narrative Building

STS identifies several warning signs:

1. Excessive attention to the supposed intentions of market participants.
2. Repeated explanations unsupported by order-flow or market data.
3. Uncertainty about maximum drawdown.
4. Inability to identify expected losing sequences.
5. Uncertainty about the strategy's normal return distribution.
6. A growing desire to change trading rules during a drawdown.

### Corrective Protocol

When narrative building appears:

- Stop speculating about unobservable motives.
- Return to measurable market information.
- Review the original strategy hypothesis.
- Examine whether the current behaviour is consistent with previous testing.
- Check the maximum peak-to-trough drawdown.
- Compare current performance with historical expectations.
- Identify whether there is genuine evidence of strategy deterioration.

STS's preferred alternative is to replace imagined explanations with first-party data.

---

# 7. Common Cognitive Biases and Their Mitigation

## 7.1 Dunning-Kruger Effect

The **Dunning-Kruger Effect** describes a tendency for people with limited competence in a subject to overestimate their understanding.

STS applies this to traders who experience an early profitable period and assume that they have already developed substantial trading skill.

A short winning sequence may occur through chance.

### Mitigation

1. Treat early profitability as preliminary evidence.
2. Continue testing across a suitable number of trades.
3. Examine losing periods as closely as winning periods.
4. Avoid increasing confidence purely because of recent returns.
5. Assess long-term expectancy and drawdown characteristics.

## 7.2 Loss Aversion

**Loss Aversion** describes the discomfort associated with financial losses and the tendency to prioritise avoiding them.

In trading, it can produce:

- Holding losing trades beyond their planned exits.
- Refusing to accept a stop loss.
- Closing profitable trades prematurely.
- Reducing risk inconsistently after losses.
- Avoiding objectively valid opportunities.

### Mitigation

- Define stop placement in advance.
- Use position sizing consistent with the risk limit.
- Test the consequences of losing sequences.
- Avoid modifying exits for emotional reassurance.
- Evaluate decisions according to their rules.

## 7.3 Survivorship Bias and Anecdotal Evidence

**Survivorship Bias** occurs when attention is concentrated on the people or methods that appear successful while unsuccessful examples are overlooked.

STS warns that educators can exploit this bias by presenting selected profitable traders as evidence that a particular discretionary method is reproducible.

A successful individual example does not establish that another trader can reproduce the same result.

### Mitigation

- Examine complete performance evidence where available.
- Avoid relying on isolated testimonials.
- Investigate the number of unsuccessful participants.
- Request reproducible testing.
- Distinguish individual success from general strategy validity.

## 7.4 Appeal to Ignorance

**Appeal to Ignorance** assumes that something must be valid because nobody has demonstrated that it is false.

For example, a trader may continue using an indicator because they have seen it work occasionally and have not encountered convincing evidence against it.

The absence of a disproof does not establish a positive edge.

### Mitigation

Demand affirmative evidence supporting the strategy.

## 7.5 Confirmation Bias

**Confirmation Bias** occurs when a trader prioritises evidence that supports an existing belief while overlooking information that challenges it.

This can appear in research, strategy development, and live execution.

### Mitigation

1. Search for contradictory results.
2. Investigate alternative explanations.
3. Examine unsuccessful historical examples.
4. Review the quality of the underlying data.
5. Test the hypothesis using independent observations.
6. Document reasons for rejection as well as acceptance.

## 7.6 Ad Hoc Reasoning

**Ad Hoc Reasoning** involves constructing an explanation after an outcome has already occurred.

For example, a trader may claim to have anticipated the correct direction despite the actual entry conditions failing to develop as required.

The explanation retrospectively protects the trader's original belief.

### Mitigation

- Define rules before execution.
- Record decisions at the time they occur.
- Do not modify historical interpretations to improve the apparent result.
- Treat missed trades as missed trades.
- Evaluate the actual executed strategy.

## 7.7 Hindsight Bias

**Hindsight Bias** occurs when an outcome appears more predictable after it has happened.

A successful deviation may cause the trader to believe that the decision was obvious beforehand.

### Mitigation

Record the information available at the moment of decision and compare it with the predefined rules.

## 7.8 Recency Bias

**Recency Bias** gives excessive importance to recent outcomes.

A trader may avoid a valid setup because several similar trades have recently lost.

### Mitigation

Compare the current experience with the strategy's entire tested distribution rather than using a small recent sample.

## 7.9 False Cause

**False Cause** involves assuming that an observed association establishes a cause-and-effect relationship.

STS challenges the retail claim that trading success requires selecting a strategy that matches a particular personality type.

The Society's preferred explanation focuses on measurable operational suitability.

The relevant factors include:

- Available time.
- Attention requirements.
- Risk tolerance.
- Ability to follow predefined rules.
- Financial objectives.
- Practical execution limitations.

Personality may correlate with some of these characteristics, but STS does not regard it as the independent causal determinant of profitability.

## 7.10 Revenge Trading and Other Execution Errors

STS acknowledges common emotional deviations such as revenge trading and hindsight-driven decisions.

The source's primary emphasis is on prevention through a tested process.

The trader should establish clear restrictions on when new trades may be taken, how risk is controlled, and which conditions require the session to end.

---

# 8. Real Market Psychology: The Averaging Machine

## 8.1 Understanding the Averaging Machine

STS describes the market as an **Averaging Machine** to explain why individual trade outcomes provide limited information about a strategy's true performance.

A trading strategy operates through a distribution of outcomes.

A small sample can differ substantially from the underlying probabilities.

As more trades are completed, the observed results can become more representative of the strategy's long-term statistical behaviour, assuming the relevant conditions remain sufficiently stable.

## 8.2 Coin-Toss Analogy

A fair coin does not need to alternate between heads and tails.

Several consecutive heads or tails may occur naturally, even when the underlying probability remains unchanged.

Likewise, a trading system can experience unusual winning or losing sequences.

A short historical sample should therefore not be treated as a reliable estimate of the strategy's full distribution.

## 8.3 Understanding Losing Streaks

STS highlights the possibility of extended losing sequences even in profitable systems.

Its illustrations include:

- A strategy with a 40% win rate and a 1:3 Risk-Reward Ratio.
- A 50% win-rate example over 200 trades.
- Simulated drawdown distributions for systems with positive average returns.

The important point is that positive expectancy does not prevent long losing streaks or substantial drawdowns.

The figures in the source illustrate possible outcomes under particular assumptions. They should not be interpreted as guarantees that a specific trader will experience the same distribution.

## 8.4 Why Individual Results Are Misleading

A trader may experience:

- Several losses before a winner.
- Several wins followed by a larger loss.
- A prolonged period of underperformance.
- A recovery after a substantial drawdown.

These outcomes do not automatically mean that the underlying strategy has changed.

The trader needs to compare them with the expected distribution established during testing.

## 8.5 Emotional Intervention Disrupts the Distribution

A backtest follows the predefined strategy rules.

A trader who starts changing those rules during live execution creates a different process.

For example:

1. The original system enters a valid trade.
2. The trader becomes uncomfortable during an adverse movement.
3. The position is closed early.
4. The market subsequently behaves as the original testing predicted.
5. The actual result differs from the expected system result.

This deviation changes the strategy's realised performance.

Repeated interventions can materially alter its expectancy, drawdown, and average return.

### STS Decision Rule

Never assess the strategy using historical statistics while deliberately executing a different set of rules.

Any change to the process creates a new implementation that requires separate evaluation.

---

# 9. The Secret to Sticking to Your Trading Strategy (Even When It Hurts)

STS treats confidence as something developed through evidence and actual execution experience.

## 9.1 Data Over Discipline

The **Data Over Discipline** framework argues that many traders attribute their uncertainty to weak self-control when they have not established what their strategies should realistically produce.

A trader should be able to answer:

1. What would the system have returned over an appropriate historical period?
2. What losing sequences occurred?
3. What was the maximum peak-to-trough drawdown?
4. How did performance vary by setup?
5. What was the average result per trade?
6. What costs were included?
7. Would the same rules have remained profitable after realistic execution expenses?

If these questions cannot be answered, the trader is operating with an incomplete understanding of their strategy.

## 9.2 Maximum Peak-to-Trough Drawdown

**Maximum Peak-to-Trough Drawdown** measures the largest decline from an equity high to a subsequent equity low during the observed period.

STS considers this particularly important for psychological preparation.

A trader who has already observed a substantial drawdown in testing may find a similar live experience easier to interpret.

Without that information, the same outcome can create uncertainty and encourage unnecessary intervention.

### Drawdown Preparation Checklist

- [ ] Record the maximum historical drawdown.
- [ ] Record how long the drawdown lasted.
- [ ] Identify the number of consecutive losses.
- [ ] Assess the monetary consequences.
- [ ] Examine the subsequent recovery.
- [ ] Determine whether the drawdown is compatible with the intended risk.
- [ ] Establish predefined conditions for reviewing strategy performance.

The purpose is to understand the possible financial path before exposure to it becomes real.

## 9.3 The Role of First-Party Data

STS emphasises collecting and analysing the trader's own strategy results.

This helps connect the expected performance distribution with the trader's actual experiences.

Useful information includes:

- Win rate.
- Average winning trade.
- Average losing trade.
- Expectancy.
- RRR.
- Average monthly return in R.
- Maximum peak-to-trough drawdown.
- Performance by entry setup.
- Long-side performance.
- Short-side performance.
- Trading costs.
- Recovery periods.
- Distribution of losing sequences.

The trader should maintain these records using an organised spreadsheet or suitable research platform.

## 9.4 Convert Testing Into a Trading Reference

STS recommends documenting the complete strategy and its statistical characteristics.

A useful reference document should contain:

1. Entry conditions.
2. Exit conditions.
3. Position-sizing rules.
4. Permitted trading hours.
5. Setup examples.
6. Historical performance.
7. Expected drawdowns.
8. Losing-streak information.
9. Cost assumptions.
10. Conditions requiring a review.

This provides a reference point during backtesting, forward testing, and live execution.

## 9.5 Capitalisation Problems

STS distinguishes psychological uncertainty from inadequate financial capacity.

Some traders may understand their system but be unable to tolerate the potential loss of their deposited capital.

The source discusses retail proprietary trading firms as a possible alternative for traders who already have a validated strategy but lack sufficient independent capital.

Such arrangements still require separate examination of costs, contractual terms, drawdown rules, and operational risks.

---

# 10. Emotional Intervention and Strategy Integrity

## 10.1 The Spiral of Flawed Reasoning

STS describes a pattern in which one emotional intervention creates subsequent problems.

A typical progression is:

1. A trader experiences an uncomfortable situation.
2. Emotional reasoning produces an unplanned action.
3. The action changes the original strategy outcome.
4. The trader receives new feedback from the altered result.
5. The deviation appears justified or requires further explanation.
6. Similar interventions become more likely.
7. The live performance diverges from the tested strategy.

This is the **Spiral of Flawed Reasoning**.

## 10.2 Examples of Emotional Intervention

STS identifies several examples:

- Closing positions before their planned exits.
- Moving limit orders because price feels uncomfortable.
- Ignoring valid entries after recent losses.
- Increasing or decreasing risk without predefined conditions.
- Changing targets during active trades.
- Avoiding trades because of an untested market narrative.

These actions introduce unmeasured variables into the strategy.

## 10.3 Execution Discipline Protocol

Before allowing an entry:

- [ ] Confirm that the setup meets the original criteria.
- [ ] Confirm that the trading session is valid.
- [ ] Check that the order method is correct.
- [ ] Verify the planned entry and exit levels.
- [ ] Confirm position size.
- [ ] Check that risk limits have not been breached.

Once the position is active:

- [ ] Follow the predefined management rules.
- [ ] Do not move orders for emotional reassurance.
- [ ] Do not override exits based on recent outcomes.
- [ ] Avoid inventing explanations for ordinary price fluctuations.
- [ ] Record genuine execution errors for later review.

## 10.4 Fear of Intervention

STS explains that a properly tested strategy can create a different response to fear.

The trader learns that unplanned changes may reduce the value of the original process.

With more experience and repeated confirmation of the strategy's statistical behaviour, the trader may develop greater reluctance to interfere with valid executions.

This does not require eliminating emotions.

It requires separating emotional experiences from actions that affect the trading system.

---

# 11. The Trick Question of Consistency

## 11.1 Why Monthly Consistency Can Become a Psychological Trap

STS challenges the expectation that a profitable trader should generate stable returns every month.

Markets change, edges decay, and trading outcomes remain variable.

An expectation of continuous positive monthly performance can create unnecessary anxiety during periods of ordinary underperformance.

## 11.2 Process Consistency Versus Return Consistency

STS distinguishes between two different ideas.

**Return Consistency** refers to the desire for a predictable financial outcome over short periods.

**Process Consistency** concerns following the strategy's tested rules and managing exposure appropriately.

The Society prioritises consistent application of the edge rather than demanding identical monthly returns.

## 11.3 Probability-Driven Consistency

STS contrasts comfort-driven retail expectations with probability-driven institutional thinking.

The source argues that a serious trading operation should concentrate on:

- Repeated execution of the edge.
- Appropriate exposure management.
- Long-term profitability.
- Controlled drawdowns.
- The ability to scale and adapt.
- Avoiding financial ruin.

## 11.4 Uneven Returns

A profitable strategy may experience several positive months followed by a losing month or a period of drawdown.

The average return across a larger sample is more informative than an isolated monthly figure.

### Practical Rules

1. Do not set daily profitability as a requirement.
2. Avoid treating every losing month as a system failure.
3. Compare realised results with the tested distribution.
4. Protect capital through predefined exposure limits.
5. Withdraw accumulated profits according to the capital plan.
6. Evaluate performance over a suitable period.

---

# 12. Priority Re-arrangement

STS's **Priority Re-arrangement** framework addresses the relationship between trading ambitions, personal responsibilities, and psychological stability.

## 12.1 Protect Other Areas of Life

The Society recommends avoiding unnecessary sacrifice of education, employment, and career development while trading remains unestablished.

The uncertainty of trading returns can create additional pressure when a trader has already made substantial personal sacrifices.

Short-term losses may then feel more threatening because they appear to endanger several areas of life simultaneously.

### Decision Rules

- Maintain important academic or professional commitments.
- Avoid depending on short-term trading profits for essential expenses.
- Do not abandon established responsibilities because of online success stories.
- Build the trading operation within realistic personal constraints.
- Reassess major life decisions using a sustained and documented track record.

## 12.2 Reduce Social Media Performance Pressure

STS warns against relying on online lifestyle presentations or unsupported trading claims.

Many public trading discussions do not provide sufficient evidence to assess the underlying performance.

The trader should avoid allowing these presentations to create unrealistic expectations.

**Practical rule:** Judge trading development through verified evidence and personal operating results rather than social media comparisons.

---

# 13. Biologically Attack Poor Psychology

STS's **Biologically Attack Poor Psychology** section discusses physical habits that may influence stress, attention, and emotional stability.

The Society particularly highlights sleep, caffeine, diet, and physical activity.

## 13.1 Manage Caffeine Intake

STS recommends avoiding excessive caffeine, particularly later in the day.

Its reasoning is that high intake can disrupt sleep and aggravate anxiety.

Suggested practices include:

- Avoiding caffeine after midday.
- Reducing excessive daily consumption.
- Gradually reducing intake where dependence has developed.
- Monitoring whether caffeine affects sleep quality or trading anxiety.

The material references a meta-analysis on caffeine intake and anxiety, highlighting the association between higher doses and increased anxiety risk.

## 13.2 Prioritise Sleep

Poor sleep may make emotional regulation and concentration more difficult.

STS encourages traders to establish healthier sleep routines and avoid habits that repeatedly interfere with recovery.

## 13.3 Improve Food Habits Where Practical

The source recommends reducing reliance on highly processed convenience foods and preparing meals where possible.

It acknowledges that financial and practical circumstances can limit food choices.

The emphasis is on making realistic improvements rather than treating perfect nutrition as a trading requirement.

## 13.4 Reduce Anxiety-Amplifying Substances

STS discusses alcohol and caffeine as substances that can contribute to anxiety or disturb sleep, particularly when consumption is excessive.

The trader should observe how these affect their baseline condition and make sensible adjustments.

## 13.5 Exercise Regularly

The Society recommends regular physical activity as a way to manage stress and improve general wellbeing.

### Personal Wellbeing Checklist

- [ ] Maintain a consistent sleep routine.
- [ ] Monitor caffeine intake.
- [ ] Avoid excessive consumption of alcohol.
- [ ] Maintain practical eating habits.
- [ ] Exercise regularly.
- [ ] Observe whether physical habits affect anxiety and concentration.
- [ ] Adjust the trading schedule when physical or mental fatigue becomes significant.

---

# 14. Discretionary Trading & Its Psychology

STS makes an important distinction:

**Discretion itself is not the enemy. Intuition is.**

The Society's founders describe their own approach as systematic, but the framework allows certain discretionary elements where they are supported by logic, objectively defined, and consistently applied.

## 14.1 Acceptable Discretionary Elements

### Example 1: News Avoidance

A day trader may decide to exclude low-timeframe setups during scheduled news releases.

The reason is to reduce exposure to unusually high slippage and unstable execution conditions.

For this discretion to be acceptable under the STS framework:

1. Identify the relevant news category.
2. Define the avoidance period.
3. Apply the exclusion consistently.
4. Incorporate it into historical testing.
5. Evaluate the effect on expectancy and trading costs.

An example would be automatically excluding trades during a predefined window surrounding a major economic release.

### Example 2: Consistent Economic or Financial Filters

A swing trader may use a defined economic or financial report as an additional strategy condition.

STS discusses examples involving interest-rate changes and **COT Reports (Financials)**.

For instance, a trader may increase long exposure when the specified positioning data satisfies predefined conditions.

The rule must be applied consistently and tested before live execution.

The trader may use the information to adjust risk rather than automatically eliminating all opposing trades.

## 14.2 Unacceptable Intuitive Discretion

STS identifies several forms of untested intervention.

### Example 1: The Price Moved Too Quickly

A trader decides to skip a valid entry because the recent price movement appears unusually fast.

This decision may be influenced by:

- Recency Bias.
- Ad Hoc Reasoning.
- Hindsight Bias.
- Confirmation Bias.

The trader has introduced an additional filter without establishing whether it improves the system.

### Example 2: One-Off Economic Event Changes

A trader decides to ignore all long setups following an unexpected economic announcement because the market is expected to weaken.

If this change has not been incorporated into the strategy's testing, the trader has introduced a new subjective rule.

It may cause valid opportunities to be missed.

Even when the decision produces a favourable outcome, that result does not establish that the modification was justified.

## 14.3 The Statistical Cost of Intuition

STS argues that subjective decisions reduce the consistency of the strategy's execution.

When a trader changes which setups are taken or how they are managed, the realised sample no longer represents the original system.

Over time:

1. Rules become inconsistently applied.
2. Similar setups produce different execution decisions.
3. Results become increasingly difficult to interpret.
4. The statistical quality of the strategy deteriorates.
5. Transaction costs continue accumulating.
6. The apparent advantage may disappear.

STS describes this as a progressive reduction in the quality of the strategy's signal.

## 14.4 The Accessible Monte Carlo Exercise

STS provides a proposed simulation for illustrating the effects of decision noise.

### Simulation Structure

1. Construct a breakeven strategy with a 1:2 RRR.
2. Simulate 100,000 independent runs.
3. Use 200 trades for each run.
4. Record the resulting equity distributions.
5. Calculate percentile outcomes.
6. Display the 75th-percentile equity path.
7. Introduce 10% decision noise by randomly omitting 10% of the trades.
8. Compare the resulting distributions.

The purpose is to demonstrate how unplanned changes in trade participation can alter outcomes.

Because the baseline system is breakeven, random omissions can change realised results in either direction.

For a genuine profitable edge, omissions can remove profitable opportunities and reduce the original advantage.

The simulation illustrates the effect of random execution changes. It should not be interpreted as a measured prediction of every trader's psychological behaviour.

## 14.5 Intuition Versus the Underlying Strategy

STS argues that the value of a profitable strategy comes primarily from its underlying mechanism and execution rules.

An occasional intuitive decision may help or harm a particular trade.

However, its long-term contribution is uncertain unless it can be defined and tested.

The source uses an example involving a 1:2 RRR strategy to illustrate how a substantial improvement in win rate would be required for intuitive decisions to rival the contribution of a genuinely profitable systematic process.

It also warns that intuitive interventions can reduce average RRR by changing the way winners and losers are managed.

### Replacement Framework

Convert discretion into explicit rules.

If a trader believes a particular condition improves performance:

1. Describe the condition.
2. Define how it can be observed.
3. Establish the action required.
4. Test the rule.
5. Apply it consistently.
6. Compare its performance with the original strategy.

This preserves useful flexibility while reducing unmeasured subjectivity.

## 14.6 The Five Rules for Disciplined Discretion

STS provides five practical principles.

**1. Define Every Discretionary Rule**

Every permitted exception must be written down in measurable terms.

**2. Backtest or Forward Test**

Each exception must have a valid explanation, such as an identifiable execution or liquidity risk, or supporting historical evidence.

**3. Apply Consistency**

The same conditions should produce the same response.

**4. Separate Emotion from Adaptation**

Changes prompted by genuine market developments should be distinguished from changes prompted by discomfort.

Document and test any modification.

**5. Stay Aware of Biases**

Monitor Recency Bias, Confirmation Bias, and the Illusion of Control.

Record situations in which these influences may be affecting decisions.

---

# 15. The Hidden Edge in Trading Is Removing Decisions

STS identifies reducing real-time decision-making as one of the main psychological benefits of mechanical strategy design.

## 15.1 Predefine the Entire Trade

Before a setup becomes executable, the trader should have already determined:

- Entry criteria.
- Entry price.
- Order type.
- Stop-loss placement.
- Target placement.
- Position size.
- Trade-management rules.
- Cancellation conditions.

The goal is to avoid constructing the trade while simultaneously managing its emotional consequences.

## 15.2 Mechanical Decision Framework

A complete strategy should operate through explicit conditions.

For every important decision, define:

- IF the condition is satisfied, take the specified action.
- ELSE IF another valid condition occurs, follow its defined alternative.
- ELSE do nothing or maintain the existing position according to the rules.

The process should not depend on how the trader feels about the current price movement.

## 15.3 Reduce Decision Fatigue

A strategy becomes easier to execute when the trader knows exactly what qualifies as a valid opportunity.

The trader should not need to repeatedly reconsider the same questions during every session.

A predefined system can reduce:

- Repetitive judgement.
- Emotional hesitation.
- Unnecessary monitoring.
- Last-minute rule changes.
- Decision fatigue.

## 15.4 Design Around Alerts and Defined Sessions

STS advocates creating trading processes that allow the trader to monitor only relevant opportunities.

Alerts and predetermined execution conditions can reduce unnecessary screen time.

The intended operating model is to organise daily life around the strategy's requirements rather than allowing the strategy to consume every available hour.

## 15.5 Automation Nuances

Automation requires substantially more precise rules than informal manual execution.

A strategy that appears mechanical may still contain undefined decisions that only become obvious when someone attempts to translate it into code.

Before automation:

1. Identify every subjective component.
2. Convert each component into an objective condition or remove it.
3. Define all entry and exit sequences.
4. Specify order-management behaviour.
5. Establish error-handling rules.
6. Verify the intended execution process.

Automation should implement a valid strategy rather than be used as a substitute for discovering one.

---

# 16. Why STS Prefers Manual Backtesting

STS explains its preference for manual backtesting through several practical and statistical considerations.

## 16.1 Learning Through Direct Observation

Manual testing allows the trader to become familiar with the strategy's behaviour.

This can improve live execution by helping the trader understand:

- How valid setups develop.
- Which conditions invalidate entries.
- How different market conditions affect the system.
- Where historical data may contain ambiguities.
- Which details need clearer rules.

## 16.2 Quality Before Quantity

STS rejects indiscriminate testing of large numbers of loosely defined strategies.

Testing thousands of variations may produce some attractive results purely because of selection effects.

The more alternatives tested, the greater the chance of identifying a historically successful outlier that does not represent a persistent market advantage.

The preferred process is to construct a smaller number of well-reasoned hypotheses and test them carefully.

## 16.3 Manual Testing Reveals Nuance

Direct involvement in backtesting helps the trader recognise weaknesses that may be overlooked by an automated process.

It also creates opportunities to develop new hypotheses through a better understanding of market behaviour.

## 16.4 Automation Still Requires Verification

Automated backtesting can contain:

- Incorrect data.
- Coding mistakes.
- Inaccurate execution assumptions.
- Look-ahead errors.
- Incorrect treatment of orders.
- Misleading result aggregation.

The final outcome must still be checked.

## 16.5 When Automation Is Appropriate

STS does not prohibit automation.

Its position is that automation should follow the development of a coherent trading hypothesis and precise strategy rules.

A trader may choose to automate testing or execution where the process benefits from it and the necessary technical skills are available.

### STS Testing Principle

A small collection of logically developed and robust strategies is preferable to a large collection of historically attractive configurations selected through extensive parameter searching.

---

# 17. The Secret to Sticking to Your Trading Strategy: Practical Data Protocol

STS recommends turning the strategy's historical evidence into an accessible operating reference.

## Step 1: Establish the Historical Sample

Select the appropriate historical period and collect enough trades to evaluate the intended setup.

Avoid treating a small sample as sufficient proof.

## Step 2: Record Every Trade

Record:

- Entry.
- Exit.
- Stop.
- Target.
- Position size.
- Result in R.
- Instrument.
- Setup type.
- Trading session.
- Relevant costs.

## Step 3: Calculate the Statistical Characteristics

Calculate:

- Win rate.
- Average win.
- Average loss.
- Expectancy.
- Average R per trade.
- Maximum drawdown.
- Maximum losing streak.
- Recovery duration.
- Long and short performance.
- Average monthly result.

## Step 4: Create Visual Documentation

STS recommends using written documentation and screenshots to explain the actual strategy.

The document should contain enough detail for the trader to understand the intended setup and execution requirements without relying on memory.

## Step 5: Compare Live Results With the Tested Distribution

After deployment, evaluate whether the actual performance remains within the range expected from historical testing.

Do not assume that every short-term difference represents a structural change.

## Step 6: Identify Genuine Problems

Where performance deteriorates, investigate:

- Incorrect execution.
- Incorrect cost assumptions.
- Data errors.
- Changes in liquidity conditions.
- Market-regime changes.
- Edge Decay.
- Inadequate original testing.

Only introduce modifications when there is a defensible reason.

---

# 18. What Is Back Testing Burnout?

STS uses **Back Testing Burnout** to describe the psychological fatigue and avoidance that can develop when traders repeatedly confront unfavourable or inconclusive testing results.

The Society relates this to disillusionment with an idea in which the trader has already invested substantial emotional effort.

## 18.1 Trader Disillusionment

A strategy can appear attractive in the trader's imagination but perform poorly when tested.

This creates an uncomfortable conflict.

The trader may feel that the time spent developing the system has been wasted.

Possible responses include:

- Losing motivation.
- Delaying further tests.
- Accepting insufficient sample sizes.
- Declaring a strategy ready too early.
- Avoiding additional research.
- Moving directly to live trading without adequate validation.

STS identifies these behaviours as serious threats to strategy development.

## 18.2 The STS Experience

The Society reports that approximately eight out of ten systems it examines are not suitable for operation.

This is an account of its own testing experience, not a universal industry statistic.

The example demonstrates why a trader must be prepared for many hypotheses to fail before finding a suitable system.

## 18.3 Psychological Barriers

STS highlights that the difficult part of backtesting can be the possibility of an unfavourable conclusion.

The trader may recognise that the existing sample is incomplete or that the results are weak.

Avoiding the next testing session can temporarily reduce that discomfort.

However, it also prevents the trader from establishing whether the strategy is viable.

## 18.4 Back Testing Burnout: Practical Response

1. Recognise when fatigue follows an unfavourable result.
2. Separate disappointment from the actual testing process.
3. Assess whether the sample is sufficient.
4. Avoid accepting an incomplete test to obtain emotional relief.
5. Continue with manageable testing sessions.
6. Record what the failed hypothesis has taught you.
7. Use the experience to improve the next strategy design.
8. Take appropriate breaks without abandoning the validation process.

## 18.5 The Value of Rejecting Weak Strategies

A failed strategy test can prevent future financial losses.

Time spent discovering that an idea is unsuitable may therefore be valuable.

STS encourages traders to judge research by the quality of the information it produces rather than by whether every hypothesis becomes profitable.

---

# 19. Learning from Trading Communities and Social Environments

STS treats a trader's surrounding environment as an influence on reasoning, discipline, and behaviour.

## 19.1 Choosing the Right Circle

Trading groups can provide useful discussion, but they can also reinforce unsupported ideas.

STS warns that repeated exposure to low-quality reasoning may gradually influence how traders evaluate information.

This influence can occur without directly copying another person's trades.

Examples include absorbing:

- Poor risk assumptions.
- Unsupported market narratives.
- Unverified trading concepts.
- Weak testing standards.
- Inconsistent execution practices.
- Emotional reactions to ordinary market outcomes.

## 19.2 Environmental Influence

STS compares exposure to poor trading reasoning with repeated exposure to undesirable habits in other areas of life.

The point is that repeated exposure can make a behaviour or belief feel increasingly normal.

A trader may believe they are unaffected while gradually adopting the same standards as the surrounding group.

## 19.3 Trading Group Selection Checklist

Before investing substantial time in a trading community, assess:

- [ ] Are members interested in measurable strategy development?
- [ ] Are claims supported by evidence?
- [ ] Is critical thinking encouraged?
- [ ] Are logical errors challenged?
- [ ] Are members encouraged to build independent systems?
- [ ] Is discipline valued?
- [ ] Are conversations constructive?
- [ ] Is the community primarily educational or entertainment-driven?

STS recommends prioritising environments where research, structured thinking, and accountability are normal.

## 19.4 Low-Signal Stimuli Is Optional

STS's **Cognitive Conquest** framework includes the principle:

**Crusade 1: Low-signal stimuli is optional, make the correct decision.**

The trader should recognise that not every online discussion, trading argument, or social media post deserves attention.

Exposure to unnecessary noise can consume time and weaken focus.

The practical response is selective engagement.

## 19.5 Engage With People Who Add Value

STS does not require abandoning every existing relationship or discussion group.

It recommends identifying individuals who demonstrate genuine thoughtfulness and retaining worthwhile connections.

The emphasis is on reducing exposure to poor reasoning while maintaining constructive communication.

---

# 20. Social Mistakes Every Trader Should Avoid

The STS material **Read This Before You Tell Anyone You Are a Trader** examines the pressure created by discussing trading ambitions and performance with other people.

## 20.1 Prematurely Announcing Trading Success

Trading performance is based on distributions across many trades.

Discussing ambitious financial expectations after only a small sample can create unnecessary social pressure.

Friends and family may begin expecting regular updates or results.

This can make ordinary losses and drawdowns feel like public failures.

## 20.2 Performance Anxiety

Repeated questions about profitability can create additional pressure.

For example:

1. A trader discusses a recent profitable period.
2. Other people begin monitoring their progress.
3. A drawdown occurs.
4. The trader becomes concerned about how others will interpret it.
5. Trading decisions become connected to reputation and expectations.

The trader now has an additional psychological burden that does not contribute to the underlying strategy.

## 20.3 Set Social Boundaries

STS encourages traders to maintain appropriate privacy around financial activity.

Practical measures include:

- Avoiding premature financial promises.
- Not publishing every trading result.
- Keeping account information private.
- Avoiding unnecessary explanations of drawdowns.
- Declining conversations that create unhelpful pressure.
- Separating personal relationships from trading performance.

The objective is to protect a calm environment in which trading decisions can remain evidence-based.

## 20.4 Telling Others to Start Trading

STS cautions against encouraging friends or family to trade based solely on personal profitable experiences.

Doing so can create unrealistic expectations and unwanted responsibility.

A person who begins trading after hearing about someone else's profits may expect similar results without understanding the work and risks involved.

## 20.5 Choose Trading Partners Carefully

If working with another trader, STS recommends selecting someone who demonstrates:

- Genuine trading knowledge.
- Efficient working habits.
- Independent thinking.
- Respect for evidence.
- Consistent discipline.

A relationship based primarily on entertainment or shared excitement may offer little value to strategy development.

---

# 21. Ego and Anonymity

## 21.1 The Role of Ego

STS identifies ego as a source of both personal and social trading problems.

Traders may become attached to:

- Their existing strategy.
- Their preferred methodology.
- Their reputation.
- Their public predictions.
- Their perceived trading expertise.

This attachment can make it difficult to accept contradictory evidence.

## 21.2 Strategy Attachment

The longer someone has used a particular trading style, the more difficult it may become to question its validity.

An attachment to the original method can create resistance to new information.

STS recommends maintaining intellectual flexibility and avoiding emotional identification with a strategy.

## 21.3 Do Not Defend an Unsupported Position

A trader should not continue arguing simply to protect their reputation.

The correct response to contradictory evidence is to investigate it.

Where an argument becomes unproductive, disengagement is preferable to defending a position without sufficient support.

## 21.4 Reduce Ego Exposure

STS recommends limiting public predictions, public P&L displays, and unnecessary trading debates.

The reasoning is that public exposure can create an incentive to defend earlier claims or maintain an image of competence.

During a losing sequence, the trader may become more concerned about how others perceive them than about following their tested system.

## 21.5 Anonymity Protects Discipline

STS's **Cognitive Conquest** framework describes anonymity as a way of reducing the social pressures associated with trading.

Keeping performance private can help prevent:

- Reputation-driven decisions.
- Fear of public embarrassment.
- Pressure to explain ordinary drawdowns.
- Competitive overconfidence.
- Publicly defending unsuccessful predictions.

The trader should allow their operating process to be evaluated through its evidence rather than through a public persona.

---

# 22. Cognitive Conquest: The Five Crusades

STS's **Cognitive Conquest** document organises its behavioural recommendations into five named principles.

## Crusade 1: Low-signal stimuli is optional, make the correct decision

### Objective

Reduce exposure to unnecessary social and psychological noise while improving self-awareness.

### Action Checklist

1. When you make an error, acknowledge it directly.
2. Identify the precise rule or assumption that failed.
3. Establish what triggered the behaviour.
4. Determine why the mistake occurred.
5. Design a preventive action.
6. Apply that action consistently.
7. Revisit the Logical Fallacy Handbook when necessary.

STS distinguishes self-analysis from self-criticism.

Self-criticism can develop into shame, making people reluctant to acknowledge or investigate mistakes.

Self-analysis should instead be used to identify weaknesses and redesign the process.

The principle is to replace excuses with corrective action.

## Crusade 2: Be responsible, attentive, and selfish with engagement

### Objective

Protect personal resources, attention, and decision-making quality.

### Action Checklist

- Avoid taking financial risks that cannot be tolerated.
- Plan trading activity before entering the market.
- Do not use social media to substitute for actual improvement.
- Avoid repeatedly participating in unproductive discussions.
- Protect time for research, testing, and reflection.
- Engage selectively with people and information.

The trader should be selective about where attention is allocated.

## Crusade 3: Maintain clean edges by not mixing systems

### Objective

Preserve the clarity of individual strategy results.

### Action Checklist

1. Give each strategy its own identifiable rule set.
2. Keep different setups separate during testing.
3. Isolate independently operating strategies.
4. Avoid combining instruments without understanding their interactions.
5. Keep individual performance records.
6. Introduce additional systems only when justified.
7. Evaluate any new combination independently.

STS expresses this principle through:

**One strategy, one logic, one set of rules per account.**

This is intended to improve clarity, statistical interpretation, and risk management.

## Crusade 4: Do not worship the outcome and judge only the process

### Objective

Make correct execution the primary behavioural standard.

A trade's financial outcome does not independently establish whether the decision was appropriate.

### Action Checklist

- Follow the original entry conditions.
- Apply the planned stop and target.
- Avoid untested modifications.
- Record rule violations.
- Review mistakes objectively.
- Recognise correctly executed losing trades as acceptable outcomes.
- Do not reward profitable rule violations.

STS encourages traders to develop pride in following their system.

It also discusses experiencing the benefits of realised profits through planned withdrawals and modest personal rewards.

The intention is to create a positive connection between discipline and the tangible benefits generated by systematic execution.

A gain obtained through an unplanned deviation should not be treated as evidence that the deviation should be repeated.

## Crusade 5: Reduce ego exposure, anonymity protects discipline

### Objective

Protect the trading process from unnecessary social pressure.

### Action Checklist

- Avoid unnecessary public forecasts.
- Keep P&L private.
- Avoid arguments designed to defend trading reputation.
- Do not build identity around a single strategy.
- Allow the evidence to determine whether a system remains effective.
- Maintain boundaries around financial information.
- Review decisions privately and objectively.

The trader should avoid allowing an audience to influence how the market is approached.

---

# 23. Dangerous Retail Trading Tropes

STS identifies several recurring messages that can distort traders' expectations.

## 23.1 Psychology Fixes Bad Strategy

**Retail trope:** Improving discipline is enough to make an ineffective trading strategy profitable.

**STS position:** Discipline cannot convert negative expectancy into positive expectancy.

A strategy must first demonstrate a genuine advantage after realistic costs.

Psychology and discipline then help the trader execute that advantage correctly.

## 23.2 It Takes Years to Find Your First Trading Edge

STS challenges the suggestion that lengthy periods of unsuccessful experimentation are an unavoidable requirement.

The Society argues that aimless experimentation and poor learning resources can prolong development unnecessarily.

A structured methodology can reduce wasted effort.

This does not establish a guaranteed timeframe for becoming profitable. It means the trader should measure progress through the quality of their reasoning, testing, and strategy development.

## 23.3 The Three Trojan Horse Statements

STS identifies three types of statements that can reinforce unproductive behaviour:

1. A particular trading path must be extremely long.
2. A trader simply needs to continue using a particular methodology for sufficient time.
3. A method is worthwhile because someone has reportedly made a large amount of money using it.

These arguments may rely on persistence, anecdotal success, or emotional investment rather than evidence.

### Corrective Approach

- Ask what measurable progress is being made.
- Identify the actual mechanism supporting the method.
- Examine the quality of available evidence.
- Avoid treating previous effort as a reason to continue.
- Establish objective conditions for retaining or abandoning the strategy.

---

# 24. The STS Psychology Maintenance Framework

STS recommends revisiting psychological material rather than treating it as a one-time educational exercise.

## 24.1 First Exposure

Read the sections most relevant to current difficulties.

Identify concepts that correspond to recurring behavioural problems.

## 24.2 Second Exposure

Revisit the material after approximately one week.

Focus on the areas that were difficult to understand or apply.

## 24.3 Ongoing Reinforcement

During backtesting, forward testing, and live trading:

1. Revisit the relevant sections every other week.
2. Record recurring psychological triggers.
3. Review any deviations from the strategy.
4. Identify the cognitive bias involved.
5. Establish a corrective rule.
6. Monitor whether the corrective action improves execution.

## 24.4 Real-Time Cognitive Review

When psychological issues appear during active trading, return to the **Logical Fallacy Handbook**.

Identify the reasoning error before making further decisions.

The objective is to create enough awareness to prevent an emotional reaction from becoming a trading action.

## 24.5 Build Confidence Through Experience

STS treats successful recovery from drawdowns as an important learning experience.

When traders encounter an adverse sequence that they have already studied in their historical data, they gain experience of following the system during difficult conditions.

Confidence should therefore develop through:

- Historical evidence.
- Correct execution.
- Realistic expectations.
- Statistical preparation.
- Experience of different market conditions.

---

# 25. Practical STS Behavioural Decision Checklist

The following checklist consolidates the Society's psychological recommendations into one operating procedure.

## Before Trading

### Strategy Knowledge

- [ ] I understand the mechanism supporting the strategy.
- [ ] I know the strategy's expectancy.
- [ ] I understand the win-rate distribution.
- [ ] I know the average winning and losing outcomes.
- [ ] I have reviewed maximum peak-to-trough drawdown.
- [ ] I understand the possibility of consecutive losses.
- [ ] I have accounted for trading costs.
- [ ] I know the conditions under which the strategy may stop working.

### Execution Preparation

- [ ] Entry conditions are fully defined.
- [ ] Stop placement is predetermined.
- [ ] Targets are established.
- [ ] Position sizing is calculated.
- [ ] Permitted trading sessions are known.
- [ ] All discretionary conditions have been documented.
- [ ] Maximum exposure is defined.
- [ ] Order-management rules are ready.

### Psychological Preparation

- [ ] I understand my common emotional triggers.
- [ ] I know how panic affects my behaviour.
- [ ] I am not using recent results to alter today's decisions.
- [ ] I am not trying to recover previous losses.
- [ ] My current physical condition is suitable for trading.
- [ ] I am not carrying unnecessary social or performance pressure into the session.

## During Trading

### Execution

- [ ] Take only valid setups.
- [ ] Follow the original position-sizing rules.
- [ ] Do not improvise new entry conditions.
- [ ] Do not modify orders for emotional reassurance.
- [ ] Do not omit trades because of recent losses.
- [ ] Apply predefined discretionary filters consistently.
- [ ] Respect exposure and holding limits.

### Emotional Awareness

- [ ] Recognise panic early.
- [ ] Monitor physical stress responses.
- [ ] Pause when emotional reactions threaten execution.
- [ ] Avoid creating narratives around unexplained price movement.
- [ ] Compare live conditions with the tested strategy.
- [ ] Do not confuse discomfort with evidence of system failure.

## After Trading

### Performance Review

- [ ] Record every trade.
- [ ] Record any execution deviations.
- [ ] Separate rule-following losses from execution mistakes.
- [ ] Identify the cause of emotional interventions.
- [ ] Compare performance with historical expectations.
- [ ] Check whether market conditions remain suitable.

### Psychological Review

- [ ] Identify the strongest emotional response.
- [ ] Record what triggered it.
- [ ] Identify any cognitive bias.
- [ ] Decide whether the strategy's design needs improvement.
- [ ] Establish a preventive response.
- [ ] Avoid judging the session solely by P&L.

---

# 26. Master Glossary of STS Psychology Concepts

| Concept | STS framework definition |
|---|---|
| **Sentient Trading Society (STS)** | An independent trading research and education community focused on systematic reasoning, strategy development, and disciplined execution. |
| **The Logical Fallacy Handbook** | STS educational material covering logical errors and cognitive biases relevant to trading and decision-making. |
| **Cognitive Blindspots** | An alternative name for the Logical Fallacy Handbook in the public materials. |
| **Why Before What** | The requirement to establish the underlying reason for market behaviour before developing a trading method around it. |
| **Correlation** | An observed relationship between variables that move together. |
| **Causation** | A relationship in which one factor contributes to producing an observed outcome. |
| **Inductive Reasoning** | Forming broader conclusions from individual observations or examples. |
| **Statistical Laziness** | Accepting inadequate evidence or small samples where rigorous testing is necessary. |
| **Emotional Validation** | Seeking evidence that supports an existing belief because accepting it provides psychological reassurance. |
| **Imbalanced Execution Priority** | Execution noise produced when overlapping strategies compete for limited simultaneous positions and the order of earlier trades determines which later trades can be taken. |
| **STS style risk isolation** | Separating strategy execution and results through individual accounts or clearly defined risk compartments. |
| **Edge Decay** | The gradual deterioration of a strategy's advantage as market structure, competition, liquidity provision, or other supporting conditions change. |
| **Posturing, False Assertions and Appeal to Authority** | Using confidence, reputation, or unsupported claims to create an impression of expertise. |
| **Psychological Posturing** | Presenting an exaggerated image of competence or certainty without corresponding evidence. |
| **Sunk Cost Fallacy** | Continuing an ineffective strategy because of resources already invested in it. |
| **Straw Man Fallacy** | Misrepresenting another person's argument before responding to it. |
| **Appeal to Tradition** | Assuming that a method remains valid because it has worked previously. |
| **Loaded Question** | A question that contains an unverified assumption and pressures the respondent to accept its framing. |
| **Begging the Question** | Assuming the truth of the proposition that needs to be demonstrated. |
| **Circular Reasoning** | Using a conclusion as its own supporting explanation. |
| **Techno-solutionism** | Believing that technology alone can solve trading problems without the necessary market understanding and analytical skills. |
| **False Equivalence** | Treating two different activities as equivalent despite important differences in their mechanics. |
| **Real Market Psychology** | STS material examining the relationship between verified trading edges, statistical expectations, emotional responses, and execution. |
| **An Averaging Machine** | STS's description of how a strategy's outcome distribution becomes more apparent across a sufficiently broad sequence of trades. |
| **Maximum Peak-to-Trough Drawdown** | The largest observed decline from an equity peak to a subsequent low. |
| **Data Over Discipline** | STS's principle that reliable strategy data and realistic expectations provide the foundation for disciplined execution. |
| **Loss Aversion** | The tendency to respond more strongly to financial losses than equivalent gains. |
| **Survivorship Bias** | Drawing conclusions from visible successful examples while overlooking unsuccessful participants or methods. |
| **Anecdotal Evidence** | Individual experiences that do not independently establish general strategy effectiveness. |
| **Appeal to Ignorance** | Treating the absence of disproof as evidence that a claim is true. |
| **Confirmation Bias** | Giving preference to information that supports existing beliefs while disregarding contradictory evidence. |
| **Ad Hoc Reasoning** | Inventing an explanation after an event to protect an earlier belief. |
| **False Cause** | Treating an observed association as proof of a causal relationship. |
| **Recency Bias** | Giving excessive importance to recent observations or trading outcomes. |
| **Hindsight Bias** | Treating an outcome as more predictable after it has occurred. |
| **Back Testing Burnout** | Psychological fatigue and avoidance associated with the emotional difficulty of evaluating strategy ideas honestly. |
| **Trader Disillusionment** | Disappointment caused when testing produces results that conflict with the trader's expectations. |
| **Spiral of Flawed Reasoning** | A sequence in which emotional interventions generate further deviations and progressively damage strategy execution. |
| **Discretionary trading & Its Psychology** | STS material explaining the distinction between controlled, predefined discretion and unsupported intuition. |
| **The Hidden Edge in Trading Is Removing Decisions** | The principle of completing trading decisions during strategy design to reduce real-time cognitive demands. |
| **Micro-Coping Mechanisms** | Small psychological behaviours used to relieve discomfort without resolving the underlying source of uncertainty. |
| **Narrative Building** | Constructing explanations around market outcomes to create a feeling of certainty or control. |
| **Dunning-Kruger Effect** | The tendency for people with limited knowledge to overestimate their competence. |
| **Priority Re-arrangement** | The principle of protecting education, career, and personal stability while developing a trading operation. |
| **Biologically Attack Poor Psychology** | STS guidance on improving physical habits that may contribute to anxiety, fatigue, and stress. |
| **Cognitive Conquest** | STS's behavioural framework for strengthening reasoning, accountability, execution discipline, and social awareness. |
| **Low-signal stimuli is optional** | The principle of selectively avoiding unproductive information and social engagement. |
| **The Five Crusades** | The five behavioural principles within Cognitive Conquest, covering low-signal stimuli, responsible engagement, system separation, process-based evaluation, and reduced ego exposure. |
| **Anonymity protects discipline** | The principle that limiting public exposure of trading activity can reduce reputation-driven psychological pressure. |
| **The Three Trojan Horse Statements** | Three types of statements that encourage prolonged commitment to unverified trading methods through appeals to time, persistence, and anecdotal success. |
| **The Illusion of Control** | The perception that making additional decisions necessarily creates greater control over uncertain outcomes. |

---

# 27. Final STS Psychology Principles

The Sentient Trading Society psychology framework can be condensed into the following operating principles:

1. **Understand your cognitive biases.** Recognise how the need for control, emotional validation, and flawed reasoning influence trading decisions.

2. **Demand causation, not just correlation.** Develop an explanation for the behaviour being exploited rather than accepting an attractive pattern.

3. **Use adequate statistical evidence.** Establish the strategy's performance distribution before expecting reliable confidence.

4. **Eliminate Imbalanced Execution Priority.** Design the operating process so that position limits and starting conditions do not introduce unnecessary execution randomness.

5. **Know your numbers.** Understand expectancy, drawdown, losing streaks, and the range of potential outcomes.

6. **Recognise emotional triggers.** Identify panic, narrative building, and other reactions before they alter execution.

7. **Separate emotion from adaptation.** Change trading rules only when a reason can be established and tested.

8. **Maintain disciplined discretion.** Every permitted exception must be objectively defined, documented, and consistently applied.

9. **Remove unnecessary decisions.** Complete the important reasoning during strategy design rather than improvising during live execution.

10. **Treat Back Testing Burnout as a warning.** Do not abandon rigorous testing simply because the evidence is uncomfortable.

11. **Avoid outcome worship.** Judge execution through adherence to the process rather than isolated gains or losses.

12. **Protect the operating environment.** Reduce exposure to social pressure, poor reasoning, and unproductive trading communities.

13. **Reduce ego exposure.** Keep trading performance private where appropriate and avoid defending an identity built around market predictions.

14. **Maintain personal stability.** Protect education, employment, sleep, physical wellbeing, and other important responsibilities.

15. **Adapt when evidence requires it.** Markets evolve, Edge Decay occurs, and strategy development must continue beyond the life of any individual system.

The central STS proposition is that confidence develops through understanding, evidence, and repeated correct execution. Psychological resilience becomes easier to establish when the trader knows what the system can produce, understands its weaknesses, and has already decided how to respond to its expected difficulties.

The objective is to develop a process that remains clear during profitable periods, losing sequences, and changing market conditions.

---

# References

## Canonical Sentient Trading Society Source

Sentient Trading Society (STS), *Psychology Frameworks: Public Materials Archive*.

https://raw.githubusercontent.com/Sentienttradingsociety/STS-Public-Materials/refs/heads/main/misc/Psychology-Frameworks.md

All framework names, psychological concepts, behavioural recommendations, examples, and interpretations in this document are attributed to Sentient Trading Society.

## Academic and Research References Identified by STS

1. Lauren A. Leotti, Sheena S. Iyengar, and Kevin N. Ochsner, *Born to Choose: The Origins and Value of the Need for Control*.

2. Odean, T. (1999), *Do Investors Trade Too Much?*

3. *Quantifying the Cost of Decision Fatigue* (2021).

4. *Caffeine Intake and Anxiety: A Meta-Analysis*.

5. Research published in *Trends in Cognitive Sciences*, covering behavioural decision-making.

6. FCA Discussion Paper DP25/3, *Expanding Consumer Access to Investments*.

7. Research discussing cognitive and behavioural responses to decision-making under uncertainty, including the following publication:

   https://pubmed.ncbi.nlm.nih.gov/20817592/

The references above identify research and supporting material named in the STS archive. Readers should consult the original publications for their full methodologies, findings, and limitations.

## Attribution

This document is a paraphrased educational summary of the public psychology materials of the **Sentient Trading Society (STS)**.

The original STS source remains the authoritative reference for its complete frameworks, explanations, and supporting material.
