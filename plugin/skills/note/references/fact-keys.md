# Fact keys

Generated from `capture_vocabulary()`; regenerate from server/ with `uv run python -m brain_tests.fact_keys --write`.

All built-in packs, grouped by pack and entity type, with synonyms in brackets. Each pack includes any kernel keys. The tool listing shows only the default packs. The firm's custom fields are also accepted.

## Venture capital (`vc`; default)

- organization: arr, mrr, revenue (sales), gross_margin (GM), paying_customers (customers), design_partners, monthly_active_users (monthly users), net_revenue_retention (NDR), logo_churn (customer churn), headcount (employees), monthly_net_burn (net burn), runway_months (runway), cash, last_round (last raise), total_raised (total funding), valuation, round_target (round size), pre_money_valuation (pre-money), post_money_valuation (post-money), exit_value (sale price), commitment (committed amount), ebitda, profit_after_tax (net profit), net_assets (shareholder funds)

- person: title, phone (mobile)

- fund: size (final close), target_size (fund target), committed_capital (commitments), called_capital (paid-in capital), nav, tvpi, dpi, irr, management_fee (mgmt fee), carried_interest (carry), hurdle_rate (hurdle), gp_commitment (gp commit), vintage, distributions (distributed), invested_capital (total invested), forecast_drawdown (next drawdown), other_net_assets

- deal: round_size (round amount), pre_money_valuation (pre-money), post_money_valuation (post-money), check_size (ticket), ownership (stake)

- holding: cost (invested), fair_value (carrying value), ownership (stake), moic (multiple), valuation_basis (valuation method)

## Sales (`sales`)

- organization: contract_arr (contract value), seats (licences), renewal_date (renewal), contract_start (start date), aum, headcount (employees)

- deal: amount (deal value), seats (licences), close_date (expected close), term_months (term), discount (price reduction)
