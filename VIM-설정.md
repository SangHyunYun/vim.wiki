### source-insight-vim.git Clone 및 설치
    $ git clone https://github.com/geekan/source-insight-vim.git
    $ sudo chmod -R a+x source-insight-vim/
    $ ./source-insight-vim/install.sh
설치하고나면, home 디렉토리에 .vimrc, .a.vimrc 등 vim 설정 파일들이 생긴다

###  VIM파일 가져오기
    $ git clone https://github.com/Lee-dong-ho/vim.git
    $ cd vim
    $ sudo mv .a.vimrc .vimrc .vundle.vimrc ~/.
home 디렉토리에 vim파일들을 덮어쓰기

### fzf 플러그인
    $ git clone https://github.com/junegunn/fzf.vim.git
    $ sudo apt-get install fzf
    $ git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
    $ ~/.fzf/install
vim에서 사용하는 fzf와 bash에서 사용하는 fzf를 모두 git에서 설치한다

### Ag 명령어
    $ sudo apt-get install silversearcher-ag
    $ git clone https://github.com/ggreer/the_silver_searcher.git
    $ apt-get install -y automake pkg-config libpcre3-dev zlib1g-dev liblzma-dev
    $ ./build.sh
    $ sudo make install
automake를 사용하여 git에서 Ag 명령어를 위한 패키지 설치

### Rg 명령어
    $ sudo apt-get install ripgrep
    $ git clone https://github.com/BurntSushi/ripgrep.git
    $ cd ripgrep
    $ cargo build --release
    $ ./target/release/rg --version
git에서 Rg 명령어를 위한 패키지 설치

### cscope 명령어
    $ apt-get install cscope -y
    $ chmod 755 mkcscope.sh
    $ mv mkcscope.sh /usr/local/bin
cscope 패키지를 설치하고, 간편한 사용을 위해 mkcscope.sh파일을 활용