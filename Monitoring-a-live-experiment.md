There are a number of ways that you can monitor a live experiment:

## Command line tools
`wallace summary --app #id`, where `#id` is the id (`w...`) of the application.

This will print a summary showing the number of participants with each status code, as well as the overall yield:

```
status 	| count
----------------
1	| 26
101	| 80
103	| 43
104	| 2

Yield: 64.00%
```