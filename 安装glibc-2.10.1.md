# 安装glibc-2.10.1

## 下载
* wget [http://ftp.gnu.org/gnu/glibc/glibc-2.10.1.tar.bz2](http://ftp.gnu.org/gnu/glibc/glibc-2.10.1.tar.bz2)
* wget [http://ftp.gnu.org/gnu/glibc/glibc-linuxthreads-2.5.tar.bz2](http://ftp.gnu.org/gnu/glibc/glibc-linuxthreads-2.5.tar.bz2)

## 解压
```
tar -jxvf glibc-2.10.1.tar.bz2
cd glibc-2.10.1
tar -jxvf ../glibc-linuxthreads-2.5.tar.bz2
mv linuxthreads_db/ linuxthreads
```

## 编译
```
cd ..
./glibc-2.10.1/configure --prefix=/usr --disable-profile --enable-add-ons --with-headers=/usr/include --with-binutils=/usr/bin --disable-sanity-checks
make -j4
make install
```

## 检查
```
ll /lib64/libc.so.6 
lrwxrwxrwx 1 root root 14 Jul 21 15:16 /lib64/libc.so.6 -> libc-2.10.1.so
```

## [异常](http://www.codeweblog.com/glibc%E7%9A%84%E5%AE%89%E8%A3%85%E7%BC%96%E8%AF%91-%E5%AE%8C%E6%95%B4%E5%A4%84%E7%90%86%E9%97%AE%E9%A2%98%E7%89%88/)
```
echo $LD_LIBRARY_PATH
export LD_LIBRARY_PATH=/usr/lib/qt44/lib
```