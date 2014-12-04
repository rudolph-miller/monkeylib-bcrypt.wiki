## Using in MacOS

- Setting libbcrypt
  - `wget http://www.openwall.com/crypt/crypt_blowfish-1.3.tar.gz`
  - `tar zxvf crypt_blowfish-1.3.tar.gz`
  - `cd crypt_blowfish-1.3`
  - `make`
  - `gcc -shared -W1,-soname,libbcrypt.dylib -o libbcrypt.dylib crypt_blowfish.o`
  - `sudo mv libbcrypt.dylib /usr/lib/`
- Install with Homebrew
  - `brew install https://gist.githubusercontent.com/fukamachi/0a720525eda20a6ba53a/raw/ea0c3e6a2b2a7f4ba43acd7981faae41e3b67022/libbcrypt.rb`

- Using with quicklisp
  - `(ql:quickload :monkeylib-bcrypt)`