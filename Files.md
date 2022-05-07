# Files

## Write
To write in a file, use `write "sometext" >> "path/to/file.ext"`.

To overwrite the content when you write, replace `>>` by `!>>`.

## Read
To read a file, use `read "path/to/file.ext"`. You can asssign this value to a variable by using `read "file" >> identifier` or `var identifier = read "file"`.
