# Compound Interest Calculator

An AI-agent skill that projects compound growth from a starting amount,
regular contributions, an assumed annual rate, compounding frequency, and a
time horizon, or solves for the contribution needed to reach a savings
target.

## What it does

- Projects the ending balance split into total paid in and growth portion
- Target mode: the monthly contribution needed to reach a goal amount
- Year-by-year table of paid-in versus balance
- Compounding and contribution frequencies from yearly to daily
- Accepts a negative rate, so a down period can be modelled honestly
- Rule of 72 doubling estimate with every projection

## Example

Starting with 1,000, adding 200 monthly at an assumed 7% for 20 years:
49,000 paid in, 59,224.07 growth, ending balance 108,224.07. Every number
is calculated by an included standard-library Python script and checked
against hand calculations.

The rate is always an assumption the user supplies. Real returns vary and
can be negative, and inflation, fees, and tax are not included. This is a
calculator for planning, not investment advice.

## Get the skill

Available on Agensi: https://agensi.io/skills/compound-interest-calculator
