 > About This Mac
Overview > SystemReport...
Hardware > USB > USB Device Tree > USB-Serial Controller
Product ID:0x2303
Vendor ID:0x067b(Prolific Technology, Inc.)
http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=229&pcid=41
Download File: PL2303_MacOSX_1.6.1_20160309.zip
PL2303_MacOSX_v1.6.1_20160304.pkg

cf: Uninstall
	1. Open Terminal program (located in /Applications/Utilities/)
	2. sudo rm -rf /Library/Extensions/ProlificUsbSerial.kext
	3. sudo rm -rf /var/db/receipts/*PL2303*.*
	4. sudo rm -rf /var/db/receipts/*ProlificUSbSerial*.*

1）binutilをコンパイルしたディレクトリに、"config.log" というファイルがあると思いますが、その最初10行目ぐらいの 

../binutils-2.23/configure --prefix=/usr/local/h8 --target=h8300-elf 

というようなconfigureを実行した時のログを確認、prefixは意図しているディレクトリを指しているか、targetはh8300-elfになっているか? 

2）(prefixが指しているディレクトリ)/bin にh8300-elf-asや、h8300-elf-nmなどがあるか？ 

3) 2)の確認ができたら、新規のシェルで "h8300-elf-as --version" 
の様にコマンド実行して、正しい結果が返ってくるか？ 返ってない場合は、(prefixが指しているディレクトリ)/bin で同じことをして 
正しい結果が返ってくるか？ 
（実行パスの確認と、コマンドの正しいインストールの確認、とそれらの問題の切り分け） 

4）gccをコンパイルしたディレクトリにも "config.log" ファイルがありますが、その中のconfigureを実行した時のログ 
../gcc-4.9.2/configure --prefix=/usr/local/h8 --target=h8300-elf 
--disable-nls --enable-languages=c --with-newlib（指定したオプションによって変わってきます） 

のprefixとtargetを確認して、意図した物になっているか？ 

5）gccのconfigureを実行すると、最後の方で(h8300-elf-)as,nm,ldなどのチェックをしているので、それが正しいものを見に行っているか？ 

Install
Self compiler install
AppStoreからXcodeをDownload&Install
Terminal.appを起動、version確認

Cross compiler install
```
binutils-2.1.9.1
gmp-4.3.2.tar.bz2
mpfr-2.4.2.tar.bz2
mpc-0.8.2.tar.gz
gcc-4.5.2.tar.bz2
curl -O http://www.ring.gr.jp/archives/GNU/binutils/binutils-2.21.tar.bz2
tar jxvf binutils/binutils-2.21.tar.bz2
mkdir binutils-build
cd binutils-build
../binutils-2.19.1/configure --prefix=/Users/shimizu/development/EmbeddedOS/tools --target=h8300-elf --disable-nls --disable-werror
make
make install
```
成功すると
```
curl -O http://www.ring.gr.jp/archives/GNU/gmp/gmp-4.3.2.tar.bz2
curl -O http://www.ring.gr.jp/archives/GNU/mpfr/mpfr-2.4.2.tar.bz2
curl -O http://www.multiprecision.org/mpc/download/mpc-0.8.2.tar.gz
curl -O http://www.ring.gr.jp/archives/GNU/gcc/gcc-4.5.2/gcc-4.5.2.tar.bz2
```
zipファイル内のBuild guideを読むと、“Put them in the directory prefix/target/bin”とのことなので、binutilsと同じTargetにインストールする必要がある。
パスが通ってないとだめ