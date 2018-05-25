grep
----
I built a project of grep so that I can use this as a line command.
It is `project/`
However, I didn't implement test codes.

There are some problems to test an inline function.

```
def parse_args(argv) do 
  parses = ......
  case parses do
  ...
  { opts, [pattern | files], _} ->
    fnregex = mk_regex(opts, pattern)
    outfmt = line_formatter(length(files) == 1, opts[:line_num] != nil)
    ...
  end
```
`fnregex' is a function of searching pattern in each line. It is used as
```
defp matching_lines(fnregex, file) do 
  File.stream!(file)
  |> Enum.map(fn l -> String.trim_trailing(l, "\n") end)
  ...
  |> Enum.filter(fn {_, _, l} -> fnregex.(l) end)
end
```
It is very complicated to call this function when I test the function. 
Calling this function is not enough to assure this function correct. 
I have to put the arguments into this function valuable `fnregex.(argv)`.
So it is impossible to test this function.

