## Using in MacOS

- Setting libbcrypt
  - `git clone https://github.com/gigamonkey/openwall-bcrypt`
  - `cd openwall-bcrypt`
  - `make library`
  - `cp libbcrypt.so.1.1 /usr/local/lib/`

- Install with Homebrew
  - `brew install https://gist.githubusercontent.com/fukamachi/0a720525eda20a6ba53a/raw/2d9ad235262bd38fdc963bb975edb1c9bb8075d3/libbcrypt.rb`

- Using with quicklisp
  - `(ql:quickload :monkeylib-bcrypt)`