## Using in MacOS

- Setting libbcrypt
  - `wget http://bcrypt.sourceforge.net/bcrypt-1.1.tar.gz`
  - `tar zxvf bcrypt-1.1.tar.gz`
  - `cd bcrypt-1.1`
  - `make`
  - `gcc -shared -W1,-soname,libbcrypt.dylib -o libbcrypt.dylib blowfish.o`
  - `sudo mv libbcrypt.dylib /usr/lib/`

- Using with quicklisp
  - `(ql:quickload :monkeylib-bcrypt)`