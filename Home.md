# yocto の poky を clone した場合の比較

## github のミラーの場合

```
$ rm -rf poky; time git clone https://github.com/yoctoproject/poky.git
Cloning into 'poky'...
remote: Enumerating objects: 638394, done.
remote: Counting objects: 100% (32564/32564), done.
remote: Compressing objects: 100% (3524/3524), done.
remote: Total 638394 (delta 29361), reused 31598 (delta 28953), pack-reused 605830
Receiving objects: 100% (638394/638394), 212.16 MiB | 22.97 MiB/s, done.
Resolving deltas: 100% (476597/476597), done.

real    0m13.433s
user    0m16.843s
sys     0m2.451s
```


## yoctoproject 本体の場合

```
$ rm -rf poky; time git clone https://git.yoctoproject.org/poky
Cloning into 'poky'...
remote: Enumerating objects: 638394, done.
remote: Counting objects: 100% (1300/1300), done.
remote: Compressing objects: 100% (649/649), done.
remote: Total 638394 (delta 874), reused 861 (delta 640), pack-reused 637094
Receiving objects: 100% (638394/638394), 202.83 MiB | 289.00 KiB/s, done.
Resolving deltas: 100% (464590/464590), done.

real    12m3.206s
user    0m26.106s
sys     0m7.517s
```