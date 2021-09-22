Setting AutoReply :

- status  : Aktif

- reply for WA : Disesuaikan dengan WA yang diinstall

- received Message Pattern : *  atau klik ALL  (tanda bintang, artinya semua Pesan masuk)

- Message Reply with own Server : aktif

- URL server : http://xxx.xxx.xxx.xxx/wa_bot/wa-pool.php (disesuaikan dengan lokasi server API / SLIMS)

- API Custom Header :

  key : APIKEY

  value : xxxxxxxxxx disesuaikan sendiri dengan  APIKEY yang ada di config.php

- Multiple Replies : All

- Lalu save



Setting WA-BOT Server / SLIMS Server

- download Wa-BOT4SLIM.zip

- extrak ke webserver WA-BOT atau Server SLIMS

- buka config.php

- set $APIKEY = "" (disesuaikan dengan Langkah Sebelumnya)

- dbjoin = no (jika webserver WABOT jadi 1 dengan SLIMS, isi "yes")

- set nomor WA admin = 

- web = set url SLIMS

- set variable database, url server, username, dan password server WA-BOT

- set variable database, url server, username, dan password server SLIMS

- lalu save



Setting Database

- buka File bot_slims.sql 

- Import ke Sever database WA-BOT atau SLIMS



setting akses member :

masukan nomor WA pemustaka di table member dan field member_phone



Setting Akses admin :

masukan nomor Nama, Email dan Nomor WA admin di table wa_admin dan field phone_number