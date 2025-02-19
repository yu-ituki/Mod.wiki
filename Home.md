# 自分用メモ

## ◯gitサブモジュール作成
git submodule add https://github.com/yu-ituki/***.git ***  
  
## ◯Vortexゲーム新規追加
Vortexの拡張機能作成、という形で実装する模様。  
作成方法は下記。  
https://github.com/Nexus-Mods/Vortex/wiki/MODDINGWIKI-Developers-General-Creating-a-game-extension

NexusModにアップロードしたい場合は  
https://github.com/Nexus-Mods/Vortex/wiki/LEGACY-General-Packaging-extensions  
https://github.com/Nexus-Mods/Vortex/wiki/How-to-upload-an-extension-to-nexus  

だいぶ長いので割愛。  
ゲームによってModの導入方法が大きく異なるため、javascriptで割とガリガリ書く感じになる。  
簡単にいえばModごとに「どういった種類のModか」を判別して、それと対になるインストール関数を用意し、  
function main() の context.registerInstaller() で登録する感じ。  
雛形となるindex.jsをコピペして定数を書き換えれば多少は楽だが、ゲームごとにケースバイケースなので  
素直に頑張って書いたほうが総合的に楽な気がする。  
  
なお動作テストの方法は  
1. index.js書き換え  
2. Vortex起動
3. Gamesから作成したゲームの拡張機能をManage
4. 適当なModのzipを放り込む
5. ちゃんと動いてたらOK
6. ちゃんと動いてなかったら3でManageした拡張機能をUnmanage
7. Vortexを落とす
8. 1に戻る  
  
と大変めんどくさい。  
どうも各々の拡張機能のindex.jsはVortex起動時に全読込みされる作りのようで、  
書き換えたら一度Vortexを落とす必要があるらしい。  
その場でリロードさせろ。  
  
ちなみにシンボリックリンクを張って開発しようとしたのだが、拡張機能はシンボリックリンクを認識しないようだ。  
仕方ないのでコピーで凌いでいる。  
舐めんな。  

あとcontext.registerGame()のsetupとqueryModPathの順序がめちゃくちゃで、  
queryModPath -> setup が走るらしい。  
setupでパスを用意しようとするとqueryModPathのフォルダが無いと言われる。  
これを解決するにはqueryPathでqueryModPathのフォルダを用意するしかない。  
一応 queryPath -> queryModPath の順序は保証されているらしい。  
ただqueryModPathはasyncには出来ないため、中であれこれするのはあまり考えないほうが良い。  
流石にこれは馬鹿じゃねえのって思うわ、じゃあsetupってなんだよ。  