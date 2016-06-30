Welcome to the octarisk wiki!
This site will be extended in the future.
## Long term Roadmap
The following general issues are open:
- code review and bugfixing
- improving usability (e.g. improve and extend API)
- introduce more features (instruments, reports etc.) to cover complete financial markets

## Roadmap for version v0.4.0
New instruments:
- introduce Asian and Barrier options (closed form solutions only)
- introduce constant maturity swaps (with convexity und timing adjustments)
- concepts for private investors instruments (e.g. human capital)

New features:
- introduce "position instruments" in order to reflect a portfolio hierarchy (fund of funds with target funds)

Code refactoring:
- rework aggregation: use (sub-)functions

## Developer guideline
For me the following coding aspects are important
- vectorized code
- lightweight implementation
- easy to read and maintain
- if improved code is faster than before, it will be used
- if code is easier to read and maintain while being as fast as before, it will be used



