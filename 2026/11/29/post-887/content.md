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

## スポンサードリンク

<style>
.amazon-container{display:block;max-width:760px;border:1px solid #f0a000;border-top:3px solid #f0a000;background:#fff;color:#222;border-radius:6px;overflow:hidden;font-family:system-ui,sans-serif}
.amazon-container a{display:block;color:#222;text-decoration:none}
.amazon-product{display:flex;align-items:flex-start;gap:18px;padding:16px}
.amazon-img{width:32%;max-width:210px;flex:0 0 32%;min-height:75px}
.amazon-img img{display:block;width:100%;height:auto;object-fit:contain}
.amazon-text{min-width:0;flex:1;overflow-wrap:anywhere}
.amazon-text.titl{font-weight:700;line-height:1.6}
.amazon-text.asin,.amazon-text.opri,.amazon-text.pric,.amazon-text.price-time,.amazon-text.price-note,.amazon-text.price-guide{font-size:.88rem;margin-top:7px;color:#50565a}
.amazon-footer{background:#f8e6b8;padding:8px 13px;text-align:right;font-size:.91rem}
@media(max-width:600px){.amazon-product{gap:10px;padding:12px}.amazon-img{width:38%;flex-basis:38%}}
</style>
<div class="amazon-container">
  <a href="https://www.amazon.co.jp/%E3%83%88%E3%83%A9%E3%83%B3%E3%82%BB%E3%83%B3%E3%83%89%E3%82%B8%E3%83%A3%E3%83%91%E3%83%B3-Transcend-%E5%86%85%E8%94%B52-5%E3%82%A4%E3%83%B3%E3%83%81-TS240GSSD220S-%E3%80%90Amazon-co-jp%E9%99%90%E5%AE%9A%E3%80%91/dp/B09963PX9J?__mk_ja_JP=%E3%82%AB%E3%82%BF%E3%82%AB%E3%83%8A&amp;crid=3O8FYC7SPQ69A&amp;dib=eyJ2IjoiMSJ9.ZpORq9WLL6UcArCsEC9OB8gqtDI7JF3rrFkeoRqRxnluRbqlKlH5U1nIgdqzQrKJLPFT-ABE06VzYUmVPR2AYj0mI6UWQgy-6sQi-TESyTGCAFxevXoDKlBRfvlPHgSEN1XO-keL9B07QgUuokTxYFh_XqQUJxfiW2qnsc1_QL86ixQn4MWnvecJgu1_Wjev39nqPr9evJ7wkkwBqRTAc5dEC4UByP7jrnzTVllwYbCvV20LEQUa4by6mq9zfkyvUp3kFVFqWvuI6c-aUaw-MoIfhHhJII08xnaJ6ISwVdw.KzkiVyVQvvBud1CMa1Ug8VJRBtt9KJfmW_PeEUrgejo&amp;dib_tag=se&amp;keywords=SSD%2BMLC&amp;qid=1795890770&amp;sprefix=ssd%2Bmlc%2Caps%2C211&amp;sr=8-10&amp;th=1&amp;linkCode=ll2&amp;tag=moonutopia-22&amp;linkId=82acaf6bc8ff2f7c8fcd8f2aa7ae1b2c&amp;ref_=as_li_ss_tl" target="_blank" rel="sponsored nofollow noopener noreferrer">
    <div class="amazon-product">
      <div class="amazon-img"><img src="https://m.media-amazon.com/images/I/81bBr5nuPxL._AC_SL1500_.jpg" alt="トランセンドジャパン Transcend SSD 120GB 内蔵2.5インチ SATA3 7mm 国内正規品 3年保証 TS120GSSD220S-E 【Amazon.co.jp限定】" loading="lazy" referrerpolicy="no-referrer"></div>
      <div class="amazon-text">
        <div class="amazon-text titl">トランセンドジャパン Transcend SSD 120GB 内蔵2.5インチ SATA3 7mm 国内正規品 3年保証 TS120GSSD220S-E 【Amazon.co.jp限定】</div>
        <div class="amazon-text asin">ASIN: B09963PX9J</div>
        <div class="amazon-text price-guide">価格や在庫状況はリンク先のAmazon.co.jpでご確認ください。</div>
      </div>
    </div>
    <div class="amazon-footer">Amazonの商品ページを見る</div>
  </a>
</div>

<div class="amazon-container">
  <a href="https://www.amazon.co.jp/%E3%80%90Amazon-co-jp%E9%99%90%E5%AE%9A%E3%80%91Western-Digital-%E3%82%A6%E3%82%A8%E3%82%B9%E3%82%BF%E3%83%B3%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB-%E3%82%AD%E3%83%A3%E3%83%83%E3%82%B7%E3%83%A5128MB-WD40EZZX-AJP/dp/B0FY2MVB6D?__mk_ja_JP=%E3%82%AB%E3%82%BF%E3%82%AB%E3%83%8A&amp;crid=21CHYQPZNV95W&amp;dib=eyJ2IjoiMSJ9.qwEVG5bntLTZznfS2QiDq8Bw1nioRY0XG_NwPPrHgEoq44fP3UELSH2XkdeiINOOxFZm5KS3eEq2gicri0Rm-60eEdwPHmLTNUWkDqY993WWz7I2DPDClRixAlMAGh2s6J4M74aiTksWnwagK6_wBDuXoze5Cz1EDSl0aJLjzkj4Jo6ZGyoxqO0pgtp7BSg1KQ7taAkBj0yLSsz76bJ4UKBolKoBbhQZRCTqWuIaZLeluf0qYpblbgLKEVR0VRsiWrOwYgZdgNCkKk5mh3aC3z-3iqx7kWZa-LI3MFzEeCc.ThzOe1cBlfexd8XP5g6c9a12bArU6sEptCb9CY8368w&amp;dib_tag=se&amp;keywords=WD%2BHDD%2B4TB&amp;qid=1795891025&amp;sprefix=wd%2Bhdd%2B4tb%2Caps%2C214&amp;sr=8-5&amp;th=1&amp;linkCode=ll2&amp;tag=moonutopia-22&amp;linkId=4aba8adc8d798d8a8c1c10b6682405e6&amp;ref_=as_li_ss_tl" target="_blank" rel="sponsored nofollow noopener noreferrer">
    <div class="amazon-product">
      <div class="amazon-img"><img src="https://m.media-amazon.com/images/I/71V87AgKx4L._AC_SL1500_.jpg" alt="【Amazon.co.jp限定】Western Digital ウエスタンデジタル WD Blue 内蔵HDD ハードディスク 4TB CMR 3.5inch SATA キャッシュ128MB 5400rpm WD40EZZX-AJP エコパッケージ 【国内正規代理店品】" loading="lazy" referrerpolicy="no-referrer"></div>
      <div class="amazon-text">
        <div class="amazon-text titl">【Amazon.co.jp限定】Western Digital ウエスタンデジタル WD Blue 内蔵HDD ハードディスク 4TB CMR 3.5inch SATA キャッシュ128MB 5400rpm WD40EZZX-AJP エコパッケージ 【国内正規代理店品】</div>
        <div class="amazon-text asin">ASIN: B0FY2MVB6D</div>
        <div class="amazon-text price-guide">価格や在庫状況はリンク先のAmazon.co.jpでご確認ください。</div>
      </div>
    </div>
    <div class="amazon-footer">Amazonの商品ページを見る</div>
  </a>
</div>

<div class="amazon-container">
  <a href="https://www.amazon.co.jp/dp/B0BNP4LJYZ?&amp;linkCode=ll2&amp;tag=moonutopia-22&amp;linkId=bbe791d04a52a0b01d9e3763ef370bca&amp;ref_=as_li_ss_tl" target="_blank" rel="sponsored nofollow noopener noreferrer">
    <div class="amazon-product">
      <div class="amazon-img"><img src="https://m.media-amazon.com/images/I/61tgT04BfeL._AC_SL1500_.jpg" alt="SATA 増設 M.2から 6ポート SATA3.0 ASM1166 拡張カード Mキー PCIe M.2対応 Windows 10/11 Windows Server 2016/2019/2022 Linux FreeBSD 対応" loading="lazy" referrerpolicy="no-referrer"></div>
      <div class="amazon-text">
        <div class="amazon-text titl">SATA 増設 M.2から 6ポート SATA3.0 ASM1166 拡張カード Mキー PCIe M.2対応 Windows 10/11 Windows Server 2016/2019/2022 Linux FreeBSD 対応</div>
        <div class="amazon-text asin">ASIN: B0BNP4LJYZ</div>
        <div class="amazon-text price-guide">価格や在庫状況はリンク先のAmazon.co.jpでご確認ください。</div>
      </div>
    </div>
    <div class="amazon-footer">Amazonの商品ページを見る</div>
  </a>
</div>