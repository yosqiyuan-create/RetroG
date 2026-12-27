レトロG v1.0.8  by Urushihara
==============================

■ 入れ方
1. RetroG-v1.0.8.apk をタブレットに入れて開きます。
2. 「提供元不明のアプリ」の許可を聞かれたら、許可します。
3. レトロGを開き、「ゲームのフォルダを選ぶ」を押して、ゲームが入っているフォルダを選びます。
   タブレット本体とmicroSDカードの両方を使う時は、「フォルダ」ボタンから、もう1つ追加します。
   ※ Androidの決まりで、microSDカードの一番上と「Download」フォルダそのものは選べません。
     「Games」などのフォルダを1つ作り、その中にゲームを入れて選んでください。

前の版から上げる時は、アンインストールせずに、そのまま上から入れてください。
途中保存、セーブデータ、選んだフォルダは残ります。

■ 対応しているゲームのファイル
ファミコン                nes unf unif fds
スーパーファミコン        sfc smc fig swc
ゲームボーイ              gb dmg
ゲームボーイカラー        gbc cgb
ゲームボーイアドバンス    gba agb
ニンテンドー64            n64 z64 v64
ニンテンドーDS            nds
メガドライブ              md gen smd bin
メガCD（セガCD）          iso cue+bin chd bin img
マスターシステム          sms
ゲームギア                gg
PCエンジン                pce
PCエンジンCD              iso cue+bin chd bin img
プレイステーション1       iso cue+bin chd pbp bin img
PSP                       iso cso chd pbp
アーケード                zip（FinalBurn Neo または MAME 2003-Plus 用）
ネオジオ                  zip

ディスクのゲームは、ファイルの中身を見て、どのゲーム機の物かをアプリが自動で見分けます。
見分ける目印が無いファイルは、「メガCD」「PCエンジンCD」「PS1」「PSP」のような名前のフォルダに入れてください。
cueとbinの組は、同じフォルダに置いてください。一覧には1本だけ出ます。
isoだけのPCエンジンCDとメガCDのゲームは、音楽が別のファイルになっているため、音楽が鳴らない事があります。
音楽まで入った cue+bin か chd をお勧めします。
セガサターン、ドリームキャスト、プレイステーション2、ネオジオCDには対応していません。

どのゲーム機も、zipや7zに入れたまま一覧に出て、そのまま遊べます。解凍は要りません。
PSPなどディスクのゲームのzipや7zは、始まるまで少し待ち、その間だけ空き容量を使います。
大きいディスクのゲームは、zipや7zから出して置くと、待たずに始まり、空き容量も使いません。
7zは、LZMA、LZMA2、PPMdの方式（7-Zipの普通の作り方）に対応しています。
rar、パスワード付きのzipと7z、分割した7z（.7z.001など）には対応していません。
1つのzipや7zに何本も入っている時は、1本ずつ一覧に出ます。
アーケードのzipや7zは、中身が合う方のエミュレータをアプリが自動で選びます。
アーケードのzipは、名前（例: mslug.zip）でゲームを見分けます。名前を変えた物も、中身から見分けます。
BIOSのzip（neogeo.zip など）と、元になるゲームのzipの名前は、変えないでください。

■ 持っているROM一覧
最初の画面の右下の「持っているROM一覧」を押すと、持っているゲームが、機種ごとに分かれて全部出ます。
機種ごとの本数と、全部の本数も出ます。zip、7z、iso、chdなどに入ったゲームも数えます。
・上に並んだ機種の名前を押すと、その機種の所へ飛びます。
・右上の「ゲーム名で探す」で、全部の機種から探せます。
・ゲームを押すと、そのゲームが始まります。
cueとbinの組は1本、1つのzipや7zに何本も入っている時は、中の本数で数えます。BIOSは数えません。

■ 日本語タイトル
一覧の名前は、ファイルの名前ではなく、日本で売られた時の日本語のタイトルで出ます。
海外版のファイルも、同じゲームの日本版のタイトルになります。
タイトルが分からない物は、ファイルの名前のまま出ます。
・自分で直す   ゲームを長押しして「タイトルを直す」（コントローラーでは、ゲームを選んでXかY）
・元に戻す     同じ所の「元に戻す」
直したタイトルは覚えます。ファイルの名前とセーブデータは変わりません。検索は、ファイルの名前でも出来ます。
DSとPSPは、ゲームの中に入っている日本語のタイトルを使います。
プレイステーション1で、アプリの中の表に無いゲームがある時は、初めの一度だけ、
公開されているタイトルの表（約5MB）をインターネットから受け取ります。

■ パッケージの絵
ゲーム名の横に、パッケージの絵が出ます。見えているゲームから順に、裏で自動で探します。
一度見つけた絵はタブレットの中に残るので、次からは通信しないですぐ出ます。
絵は、ゲームの名前と、ファイルの中の製品番号や中身の印から探します。日本語の名前のファイルでも、
中身から分かる物は絵が出ます。見つからないゲームは、名前だけが出ます。
・自分で絵を付ける     ゲームの右の「絵を付ける」を押して、タブレットの中の絵や写真を選ぶ
・絵を替える、外す     ゲームを長押しする（コントローラーでは、ゲームを選んでXかYを押す）
通信出来ない時は名前だけが出て、後でまた探します。
絵を探す時に、ゲームのファイルを外へ送る事はありません。見つけたい絵の名前だけを、絵の置き場に尋ねます。

■ BIOS
ゲームとBIOSは入っていません。ご自分で用意して、ゲームと同じフォルダに入れてください。
・ネオジオ                    neogeo.zip（必ず要ります）
・一部のアーケード            pgm.zip など（無い時は、画面に名前が出ます）
・ファミコン ディスクシステム disksys.rom（fdsのゲームに必ず要ります）
・メガCD                      bios_CD_J.bin（日本版のゲームに必ず要ります。
                              アメリカ版は bios_CD_U.bin、ヨーロッパ版は bios_CD_E.bin）
・PCエンジンCD                syscard3.pce（必ず要ります）
・プレイステーション1         scph5500.bin など（無くても動きますが、あると動くゲームが増えます）

■ コントローラー
ボタンは、実機と同じ「位置」で動きます。
Backbone Proの下のボタン（A）は、ファミコンやスーパーファミコンのBの位置、
右のボタン（B）は、Aの位置です。プレイステーション1とPSPでは、下が×、右が○です。
・メニュー           セレクトとスタートを同時に押す、または画面の「メニュー」
                       （コントローラーをつないでいる時は、画面に触れると3秒間「メニュー」が出ます。
                        ニンテンドーDSでは、いつも一番下に出ています）
・アーケード、ネオジオ セレクトでコイン、スタートで開始
・ニンテンドー64     ZLがZ、右スティックがCボタン
・PSP                十字キーと左スティックは、実機と同じく別々の操作です
・ゲーム一覧         LとRで1画面ずつ送る

■ 画面の向き
縦長のゲーム（ゲームボーイ、ゲームボーイカラー、ニンテンドーDS、縦画面のアーケード）は縦向き、
ほかのゲームは横向きに、自動で切り替わります。設定は要りません。

■ ニンテンドーDSの画面
上下2つの画面を、形を崩さずに一番大きく出します。画面のボタンは出ません。
残るのは、一番下の小さい「メニュー」だけです。
「メニュー」からは、途中保存、ゲーム一覧へ戻る、終了（レトロGを閉じる）などが選べます。
下の画面は、指やタッチペンでそのまま触れます。
十字キーやA、Bなどのボタンを使うゲームでは、コントローラーをつないでください。

■ 立体音響
AirPods、AirPods Maxなどのイヤホンやヘッドホンで聞くと、ゲームの音が立体になります。
音がその場で作り替えられ、左右の広がり、奥行き、後ろからの響きが付きます。初めはオンです。
・切り替え   ゲーム中の「メニュー」の「立体音響：オン」を押すと、オフになります。設定は次も残ります。
・タブレットのスピーカーで聞く時は、オンのままでも元の音で出ます。
・Bluetoothのスピーカーは、イヤホンと見分けられない物があります。その時はオフにしてください。
・ゲームの音は左右2つに混ざった後の音なので、敵の足音だけを後ろに置くような事は出来ません。
  後ろからは、部屋の響きと、左右で違う音が聞こえます。
・頭の向きに合わせて音が動く機能（ヘッドトラッキング）はありません。
・立体音響で増える音の遅れは、約0.001秒です。Bluetoothのイヤホンそのものの遅れは、オンでもオフでも同じだけあります。

■ セーブデータ
途中保存はゲームごとに1つです。ゲーム自体のセーブデータも自動で残ります。
セーブの名前はゲームのファイル名（zipや7zの時はその名前）で決まるので、ファイル名を変えると続きから遊べません。
PSPとプレイステーション1の「EBOOT.PBP」は、どれも同じ名前なので、入っているフォルダの名前で覚えます。
メガCDのゲーム自体のセーブは、途中保存をした時、ほかのアプリへ移った時、一覧へ戻った時に書き込みます。
複数枚組のゲームは「(Disc 1)」「(Disc 2)」のように名前を付けると、同じメモリーカードを使います。
ディスクを替える時は、ゲームの中でセーブして一覧へ戻り、次のディスクを開いてください。
アプリをアンインストールする時は、「アプリのデータを保持」を選ばないとセーブデータが消えます。

■ 更新
「更新」ボタンは、GitHubの yosqiyuan-create/RetroG の Releases を見に行きます。
新しい版を出す時は、Releasesに「v1.0.9」のようなタグを付けて、
APK、またはAPKを入れたZIPを添付してください。
必ず同じ署名キー（RetroG-key.zip）で作ってください。別のキーでは上書き出来ません。

レトロG本体が最新の時は、続けてエミュレータの部品の新しい版も確認します。
部品は、下に書いた配布元 LemuroidCores の正式版から受け取ります。
・部品を更新すると、今までの途中保存が読めなくなる事があります。ゲームの中のセーブは残ります。
・更新した部品で始まらない時は、自動で元の部品に戻ります。
・自分で戻す時は、「更新」を押して「元の部品に戻す」を選びます。

■ 使っている部品とライセンス
レトロGは、無料で公開されている次の部品を使っています。
立体音響の計算はレトロGの物で、音の測定値に下の SADIE を使っています。
変更した部品は、LibretroDroid と LZMA SDK（途中までの解凍を足した）です。
レトロGのソースコード（変更した LibretroDroid を含む）は RetroG-source.zip です。

LZMA SDK（7zを読む）   パブリックドメイン https://github.com/ip7z/7zip
LibretroDroid          GPL-3.0            https://github.com/Swordfish90/LibretroDroid
LemuroidCores（コアの配布元）               https://github.com/Swordfish90/LemuroidCores
libchdr                BSD-3-Clause       https://github.com/rtissera/libchdr
（中で使う LZMA SDK はパブリックドメイン、miniz は MIT、zstd は BSD-3-Clause、dr_flac は MIT-0）
SADIE HRTF database（耳に届く音の測定値、University of York）
                       Apache-2.0         https://github.com/resonance-audio/resonance-audio
Oboe                   Apache-2.0         https://github.com/google/oboe
libretro-common        MIT                https://github.com/libretro/libretro-common
AndroidX / Kotlin / kotlinx.coroutines
                       Apache-2.0         https://github.com/androidx/androidx
                                          https://github.com/JetBrains/kotlin
                                          https://github.com/Kotlin/kotlinx.coroutines

FCEUmm                 GPL-2.0            https://github.com/libretro/libretro-fceumm
Snes9x                 非商用ライセンス   https://github.com/snes9xgit/snes9x
Gambatte               GPL-2.0            https://github.com/libretro/gambatte-libretro
mGBA                   MPL-2.0            https://github.com/mgba-emu/mgba
Mupen64Plus-Next       GPL-2.0            https://github.com/libretro/mupen64plus-libretro-nx
melonDS DS             GPL-3.0            https://github.com/JesseTG/melonds-ds
Genesis Plus GX        非商用ライセンス   https://github.com/libretro/Genesis-Plus-GX
Beetle PCE Fast        GPL-2.0            https://github.com/libretro/beetle-pce-fast-libretro
PCSX ReARMed           GPL-2.0            https://github.com/libretro/pcsx_rearmed
PPSSPP                 GPL-2.0以降        https://github.com/hrydgard/ppsspp
FinalBurn Neo          非商用ライセンス   https://github.com/finalburnneo/FBNeo
MAME 2003-Plus         MAME（非商用）     https://github.com/libretro/mame2003-plus-libretro

アーケードのゲーム名とファイルの表は、FinalBurn Neo と MAME 2003-Plus が
公開しているDATファイルから作りました。

パッケージの絵は、libretro-thumbnails から必要な分だけを受け取ります。絵はアプリに入っていません。
                                          https://github.com/libretro-thumbnails
絵の名前の表は、libretro-thumbnails と libretro-database（No-Intro と Redump の表を含む）から作りました。
                                          https://github.com/libretro/libretro-database
libretro-database は CC BY-SA 4.0 です。名前、CRC、製品番号だけを抜き出して並べ直しました。
作った表（RetroG-source.zip の app/src/main/assets/art）も CC BY-SA 4.0 です。
日本語タイトルの表（app/src/main/assets/title）は、次の資料から作りました。形をそろえ、ゲームごとにまとめ直しています。
MAME software lists（CC0-1.0）        https://github.com/mamedev/mame
GameDataBase by PigSaint（CC BY 4.0）  https://github.com/PigSaint/GameDataBase
BridgeM1（MIT、Copyright (c) 2026 Fujix）https://github.com/Fujix1/BridgeM1
libretro-database（CC BY-SA 4.0）      https://github.com/libretro/libretro-database
この表も CC BY-SA 4.0 です。
プレイステーション1の足りない分は、DuckStation の表を端末で直接受け取って使います。アプリには入っていません。
                                          https://github.com/stenzek/duckstation

パッケージの絵の権利は、それぞれの会社にあります。

Snes9x、Genesis Plus GX、FinalBurn Neo、MAME 2003-Plus は、
商売に使う事を禁じています。レトロGを売ったり、広告を付けたりしないでください。

■ BridgeM1 のライセンス
MIT License

Copyright (c) 2026 Fujix

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
