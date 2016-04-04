Welcome to the octarisk wiki!
This site will be extended in the future.
## Roadmap
At the current status, the following issues are open with decreasing importance:
- code review and bugfixing
- improving usability (e.g. improve and extend API)
- introduce more features (instruments, reports etc.)

## Developer guideline: 
For me the following coding aspects are important
- vectorized code
- lightweight implementation
- easy to read and maintain
This means:
- do not reinvent basic functionality: if there already exists packages and core functions, use it
- naming: for variables used in sub-procedures, start with "tmp_". For global variables, use "_struct" or "_object" to specify variable type. Use literal variable names
- indentation: use multiples of two spaces or use tabs for all indentations
- fully vectorized code is a must: a for loop over all Monte-Carlo scenarios must be strictly avoided. If an instrument requires for loops for valuation (e.g. Monte-Carlo method for pricing Asian equity options), it will be dropped. "For" loops via the dimension which is orders of magnitude smaller makes of course sense.
- if changed code is faster than before, it will be used
- if code is easier to read and maintain while being as fast as before, it will be used
- comments and additions to that guideline are welcome :)


