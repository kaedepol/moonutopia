2019年くらいにFreeNASを入れて自作したNASがあり、CPUが古くHDDが多いせいか起動に2～3分くらいかかる。
TrueNASに入れ替えても全く改善しないどころか5分くらいに悪化。

NASは24時間稼働が当然という前提で語られることが多いけれでも、個人用途では毎日使うとは限らない。

必要な時だけ起動するのであれば、起動速度は重要な要素。

どうせWEBUIなんかいらないし、NASなんか必要な時に都度起動すればいいものなので起動時間は短くしたい。

せっかくなのでハードの一新と合わせてまるごと作り直すことにした。

## OSの選定について

タイトルはさておき、たいていの場合NASを作るのならTrueNASやOpenMediaVaultで良いと思う。
たとえコマンドラインになれていてもWebUIが管理しやすく楽なのは事実。

HDDがZFSでRAIDを組んでいて移植が困難気味だったものの、いつの間にかFreeNAS後継のTrueNASはBSDではなくてLinuxになっており、なら最小構成Linuxでできるよね、っていう経緯。

普段はサーバー用途ならubuntuを選ぶものの、今回は完全にNAS以外の用途がないので、不要なデーモンが一切常駐しないこと、ZFSに対応していること、Sambaに対応すること、軽量で起動が高速なこと、それらを満たせればよい。Alpineに決定。

ちなみにSSDはMLCの32GBで、ほぼUSBメモリ感覚で使用中。ゼイタク！

## Alpineのインストール

BIOS設定からSecurebootを無効化、Weke on lanを許可。

USB から Alpine を起動し、root でログイン。パスワードはない。

```sh
setup-alpine
```

キーボード配列、タイムゾーン、パスワードなどなど設定。
SSDにインストール完了したらrebootで再起動しUSBを抜く。

個人的にこの手のライブUSBで起動し、インストールスクリプトを使用するタイプのインストーラーは好感が持てる。
設定ミスで起動しなくなったときの修復も行いやすいし、操作が最後まで一貫していてよい感じ。

## ZFS + Sambaのインストール

再起動したら、設定したパスワードでログイン。

このタイミングでSSHの設定をして一時的にパスワードログイン→鍵交換でヘッドレス運用に切り替え。
※setup-alpineで事前に鍵設定してSSHを使えるようにする方法もありそう

rootユーザーのまま作業するのはいかがなものか、という意見もありそうだけど、素のAlpineでは小規模・組み込み用途を強く意識していてsudoすら初期では導入されていない。単なるNASだと作業の大半が管理作業なのでroot運用でも実害が少ないのであまり問題はないと思う。

ZFS拡張を導入しまして

```sh
apk add zfs

rc-update add zfs-import boot
rc-update add zfs-mount boot
rc-update add zfs-share default

apk add samba
rc-update add samba default
adduser <user>
smbpasswd -a <user>

zfs create tank/share
chown -R <user>:<user> /tank/share
```

```vi
[global]
   workgroup = WORKGROUP
   server string = Alpine ZFS Server
   security = user
   map to guest = Bad User

[share]
   path = /tank/share
   browseable = yes
   writable = yes
   valid users = <user>
```

```sh
rc-service samba restart
```

# ファイアウォールの設定

イマドキLAN内なら全開放でも大丈夫とはならないので、ファイアウォールは設定する。
もし閉じた環境で運用するなら、なくてもいい「余計な機能」候補ではあるけど少なくとも家庭内LANはそうではない。

```sh
apk add nftables
rc-update add nftables default

vi /etc/nftables.conf
```

```vi
table inet filter {
    chain input {
        type filter hook input priority 0;

        ct state established,related accept
        iif lo accept

        tcp dport {22, 445} accept
        drop
    }
}
```

```sh
nft -f /etc/nftables.conf
```

今回の運用ではどうせIP直打ちなので、あえて見つけさせる必要もなく、137/udp、138/udp、139/tcpのNetBIOS 関連ポートは開放していない。

SSH用の22/tcpとSamba用の445/tcpが生きていればよい。

SSH用の22を忘れるとロックアウトされるので、そこは注意がいる。UFWでもiptablesでも一緒だけど。

# カーネル・initramfs の最小化

initramfsから余計な機能をカット。

```sh
vi /etc/mkinitfs/mkinitfs.conf
```

`features="base ata scsi ext4 usb"`

今回はNASでGPUやサウンドは不要。起動速度重視でカーネルモジュールも減らす。
余計なものをそぎ落とすことでセキュリティも強化できる……かも。

```sh
vi /etc/modprobe.d/blacklist.con
```

```vi
# GPU
blacklist amdgpu
blacklist radeon
blacklist drm
blacklist drm_kms_helper
blacklist ttm

# Sound
blacklist snd_hda_intel
blacklist snd_hda_codec
blacklist snd_hda_core
blacklist snd_pcm
blacklist snd_timer
blacklist snd
blacklist soundcore

# Old devices
blacklist parport
blacklist parport_pc
blacklist joydev
blacklist mousedev
```

## 完成

体感ではTrueNASだと5分以上かかっていた起動時間が、コールドスタートでも長くて30秒！

まだ削減できそうな範囲はあるものの、既にメインマシンのWindowsより早く、
これなら必要な時に起動、不要になったらシャットダウン利用が現実的な範囲。

Alpineはサーバー用途だとmuslやOpenRCが動作に影響しやすいらしいけど、NASなら使っている機能に大きく問題なし。
