## Using in MacOS

- Setting libbcrypt
  - `wget http://www.openwall.com/crypt/crypt_blowfish-1.3.tar.gz`
  - `tar zxvf crypt_blowfish-1.3.tar.gz`
  - `cd crypt_blowfish-1.3`
  - `make`
  - `gcc -shared -W1,-soname,libbcrypt.dylib -o libbcrypt.dylib crypt_blowfish.o`
  - `sudo mv libbcrypt.dylib /usr/lib/`

- Using with quicklisp
  - `(ql:quickload :monkeylib-bcrypt)`