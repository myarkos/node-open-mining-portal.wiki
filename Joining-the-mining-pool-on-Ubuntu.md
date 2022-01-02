# install dependencies

sudo apt-get install libcurl4-openssl-dev libncurses5-dev pkg-config automake yasm

# clone cpuminer

git clone https://github.com/pooler/cpuminer.git

# compile

cd cpuminer

./autogen.sh

./configure CFLAGS="-O3"

make

# choose a miner pool and register there

# start the miner

#screen

./minerd -a scrypt -o stratum+tcp://159.223.158.231:3008  -u username -p password

