# Group Order Split

## About

Group Order Split helps people ordering together check the order limits, split delivery equally, and see whether an order can still go ahead after someone leaves.

## How to use it

1. In Python, import `can_create`, `person_share`, and `order_status` from `rules`.
2. Call `can_create(4, 140)` to check whether four people can place a 140 SAR order; call `person_share(30, 20, 4)` to see that someone with 30 SAR of items pays 35 SAR when delivery is 20 SAR.
3. If someone leaves, recalculate the items total and call `order_status` with that amount. After the minimum-total fix is merged, `order_status(99)` returns `on_hold`, while `order_status(100)` returns `ready`.

To run the workbook tests, install pytest with `python -m pip install pytest`, then run `python -m pytest -q` from the repository folder.

## How to add a change

1. Create a branch from the relevant issue and make your change there, not on `main`.
2. Run the tests, commit with a clear message, and open a pull request using the template.
3. Ask a teammate to review and approve it. Address their feedback and have a teammate merge it after approval.

## Team

The Product Owner is [name and GitHub username]. The Software Developer is [name and GitHub username]. The QA Tester is [name and GitHub username]. The QA Engineer is [name and GitHub username].
