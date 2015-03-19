Stefan Thomas, Evan Schwartz — info@codius.org
***

> 私達が紙の世界に生きていることを、現在の機関は当然だと思っている。私達は紙に書かれた契約、法律、形式と関係を持っている。
> スマートコントラクトは、理論や、第三者や、それらのツールによって、強いられているメンタルとコンピューターのトランザクションのコストを削減することが出来る。検索し、交渉し、コミットし、実行し、判決を行う契約の段階がスマートコントラクトの領域を構成する。

> \- Nick Szabo, [Formalizing and Securing Relationships on Public Networks (1997)]より(http://szabo.best.vwh.net/formalize.html)

***




# 概要
スマートオラクルはシンプルで柔軟な方法で、スマートコントラクトを実装する。スマートコントラクトはビジネスのロジック、法律、その他のルールをエンコードするものが。
スマートオラクルは、スマートコントラクトに対して外部の世界の情報を提供するオラクルのアイディアの上に出来たものだ。
そしてコードを実行するコントラクトとともに情報を集める。
そのようなシステムでは、いかなるプログラミング言語において書かれたルールであっても、
他のサービスが暗号的に署名したコマンドを受け付けるどのようなサービスあっても、
コントラクトはやり取りを行うことが出来る。
このことを含めて、しかし限ることなく、暗号貨幣のネットワークが含まれている。
我々はスマートオラクルの実装を紹介する、これを[コーディウス]と呼ぶ。(http://www.codius.org) (based on the Latin “ius” meaning “law”),そしてコーディウスでは、コードのサンドボックス化のために [Google’s Native Client](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/34913.pdf)を使用する。

この文書においては、スマートコントラクトの背景と定義から始まる。
ここにおいて、スマートオラクルに対しての提案を始め絵、いくつかの技術的な実装方法の詳細を延べ、そしてセキュリティ面での問題を述べる。
そして最後のセクションでは、いくつかの金融的、非金融的なアプリケーションを紹介し、全体としてのスマートコントラクトに、対する大きな可能性を紹介する。

# 定義
## スマートコントラクト
 [Cornell Legal Information Institute](http://www.law.cornell.edu/wex/contract)によるとコントラクト(契約)はこう定義される: 

> 法律によって強制可能な義務を作り出すことに対しての合意。
基本要素はお互いの合意と考慮と、そのそして全体的な損害、結果として引き起こる損害、依存する損害、そして特定の事項を含む
契約を破ったことに対する損害に対して、法律的に可能な償いの条件。
An agreement creating obligations enforceable by law.  The basic elements of a contract are mutual assent, consideration, capacity, and legality […] Possible remedies for breach of contract include general damages, consequential damages, reliance damages, and specific performance.
スマートコントラクトは形式的にはある種の条件とその結果をコーディングしたものだ。
コードは契約当事者によって事前に合意されたもので、利害関係の無い中立的な機関によって、誠実に執行されなければならない。

The three key steps in developing and utilizing a smart contract are:
スマートコントラクトを開発し、利用する中で3つの重要な段階は下記となる。
1. コントラクトの規約をコードに翻訳すること。
デジタルのシステムは決定論的であるため、契約不履行や、非決定論的な仲裁者に関する言及を含む、コントラクトの出力の全ての可能性
は明白に定義される。

2. 実行される、まさにそのコードに対して合意する必要がある。　実際には、当事者は広く使われていて、設定・編集可能なコントラクトの [モジュール](#モジュール)を使うこととなる.
一旦コントラクトが合意されれば、同じコードが最終的に実行されるかの保証が極めて重要となる。
こちらのセクションを見て欲しい[決定論的なコンパイル](#決定論的コンパイル)と、[ユニークな秘密鍵の組](#ユニークな秘密鍵の組み)

3. コードの実行は信頼出来る方法で行われる。コードは不可分な第三者もしくは、独立した共謀する可能性が極めて低い団体によって実行されなければならない。スマートコントラクトは、実際にコードが実行されることなしに、扱われることが出来る。[オフラインコントラクト](#オフラインコントラクト)一層の詳細は、このユースケースに付いて見て欲しい。


伝統的な契約に変わって、スマートコントラクトを使うことによる究極的なメリットは、スピードと効率化、
そしてコントラクトがまさに合意したとおりに実行されることに対する信用からもたらされる。


## オラクル
いくつかのスマートコントラクトのシステム、Bitcoin上に出来たものも含めて、強く決定論敵だ。
実世界とやり取りするためには、このようなシステムは「オラクル」と呼ばれる外部のシステムから渡される暗号による署名に依拠する。

オラクルは世界の状態に対しての主張に署名する信頼されたエンティティである。署名の確認を決定論的に行うことが出来、これによって、決定論的なスマートコントラクトは、決定論的でない外部の世界からの情報に対して、作用を返す事が出来る。


## スマートコントラクト、またはコントラクトホスト
このセクションでは下記の定義に従う、スマートコントラクトについて説明する、だがスマートコントラクトと、コントラクトホストを
互換性のある用語として使っていることに注意して欲しい。
この提案の中では、コントラクトのコードを実行するホストは、
外部世界に対しての情報とともに、
外部のシステムを稼働させるコントラクトを提供するために設置されただけかもしれない他のシステム内のオラクルと同様である。

## 契約当事者
契約当事者はスマートコントラクトを協定を実行するために使おうと合意した個人と法人である。
他の関係する、だがはっきりと異なるかもしれないエンティティは、コントラクトの執筆者と、所有者だ。
コントラクトの執筆者はコードを書いた人ではあるが、特定の協定に対しては全く関係することが無い。
例えば、執筆者はオープンソースのオークションのコントラクトを公開している個人又は団体の開発者であり、
コントラクトの所有者は、スマートオラクルによって執行される。hor could be a developer or group of developers that have published an open source auction contract. The contract owner is the entity that sets it up to be executed by the smart oracle(s).

コントラクトのホストはコントラクトの契約当事者や、利害関係のある人間であるべきでないことに注意して欲しい。

## 公開鍵／秘密鍵によるの暗号化
公開鍵/秘密鍵による暗号化は、メッセージが暗号化されるか、断続無く任意の文字列へと変換されることを可能にする。
メッセージが公開鍵に依って暗号化されたとき、対応する秘密鍵を持っている者によってのみ、そのメッセージを復号、解読することが出来る。

公開鍵/秘密鍵の暗号は秘密鍵の保持者が暗号学的にメッセージに'署名'することを可能とする。
秘密鍵の保持者によって作成された署名のみを誰もが正しいものだと認める事が出来る。

公開鍵/秘密鍵の暗号鍵はスマートオラクルに対してのいくつかの共通の使い方を示している、それゆえに非対称な暗号化と、暗号的な署名がどのようにして機能するかということに対しての基本的な理解に対して有用であるかもしれない。
更に背景を知るためには、Wikipediaの下記の文書を薦める。
 [public-key cryptography](http://en.wikipedia.org/wiki/Public-key_cryptography) and [digital signatures](http://en.wikipedia.org/wiki/Cryptographic_signature), and this [simplified explanation of public key cryptography](https://medium.com/@vrypan/explaining-public-key-cryptography-to-non-geeks-f0994b3c2d5).

## 分散形のネットワークと合意のデータベース
スマートオラクルが全ての既存の配布ネットワークと合意のデータベースと暗号通貨から独立していたとしても、ビットコインとリップルによって打ち立てられた概念によって強く影響を受けている。
ビットコインを紹介すると、P2Pのネットワークでのデジタル通貨だ。 [bitcoin.org](https://bitcoin.org/). 
あらゆる価値を送るための分散形のプロトコルであるリップルについての詳しい説明はこちらだ。[ripple.com](https://ripple.com/).


# オラクルからスマートオラクルへ
スマートコントラクトとオラクルについての概念は以前から存在していた。幾つかの早い段階での仕様は(（[Bitcoin](https://en.bitcoin.it/wiki/Contracts#Example_4:_Using_external_state)も含めて)コントラクトをコンセンサスのネットワークの中で実行し、決定論的なコントラクトの実行が行われるというものだった。
この文書では、コントラクトの実行がスマートオラクルによって行われることが、システムを大きく一般化し、簡単なものにすることを示す。

スマートコントラクトの概念は、[Nick Szabo](http://szabo.best.vwh.net/smart_contracts_idea.html) によって広くもたらされた。彼は、1990年後半にソフトウェアとハードウェア内で形式化し、エンコーディングした関係性をつくることが、
ビジネスの論理と機能を簡単で安全なものにすると議論した。
彼は負債や所有権のような契約的な文書を埋め込むことについても文書を書いた。
Szaboは自動販売機を原始的なスマートコントラクトの先祖の例として用いてあげた、何故ならば自動販売機はハードウェアとソフトウェアがシンプルな契約的な合意を行うものであるからだ。
お金を入れた人はだれでもスナックを代わりに受け取るだろう、たとえそれがマシーンの所有者によって作られた明文化された契約でなくても。
Wei Deiは同じくデジタルの契約について、1990年代後半の彼のB-moneyという提案の中で記載した。そして、自己効力的で、暗号をベースとしたコントラクトはSzaboのアイディアとかけ離れているとはいえないものだった。

最近になって、暗号通貨に対しての関心が高まるにつれて、再度スマートコントラクトについての関心も高まってきた。
数学を基礎とした通貨のネットワークがスマートコントラクトにとって重要な礎を築いた。
プロトコルの中での資産は、 [ビットコイン](https://www.youtube.com/watch?v=Um63OQz3bjo) や [Ripple](https://ripple.com/) のように公開鍵と秘密鍵によって所持者が同定されるものがある。
アカウントの秘密鍵を行っている人のみが行えるトランザクションによって作られる暗号的な署名によって支払いが実行される。
スマートコントラクトはそのような暗号的な署名を作り出すことが出来、
そのようにして、どのような種類のデジタルアセットであっても、いくつか、もしくは1人の所有者を判定する。

不幸なことに暗号通貨の開発者は、強力なスマートコントラクトの言語と、頑丈なコンセンサスの両方を持ったシステムをつくるという
試練が分かってしまった。
Bitcoinのスクリプトでは、シンプルなロジックをbitcoinのネットワーク上でコードとして実行できるが、
しかしながらエンコーディングの進んだ論理と、信頼出来ないコードの実行は実装するのに一層の困難が伴うことが証明されている。

コンセンサスネットワークは、機能的に保守的なものに違いない。なぜならネットワークの誰もが合意した変更・、比較的変更と更新が難しい。[Bitcoin wiki](https://en.bitcoin.it/wiki/Script#Words) ではこの問題について現況している。"クライアントが実装の際にバグを作ってかも知れない、問題を抱えている幾つかの複雑なopcodesを使えなくした。喩えとらなくションががそのようなopcodeをチェーン上で使えるように含めれば、どのような修正を持ってしても、そのチェーンをフォークするリスクがある。"
ブロックチェーンや、分散形の台帳をフォークすることは多数の競合する状態をネットワークに作り出すことになるため、
コンセンサスに基づくシステムにとっては大変望ましくない結果を生み出す。

我々は強力なスマートコントラクトを安全で信頼出来るやり方で、
現在のコンセンサスに基づくのRipple や Bitcoinのようなネットワークの複雑さを増やさない形で、実装する可能性を議論した。

信頼出来ないコードの実行はコンセンサスのデータベースと、アセットの所有権の移管を追跡する他のサービスから切り離されるべきだ。
切り分けられてコントラクトのシステムは、信頼出来ないコードの実行を可能にし、暗号的署名を通じてコンセンサスのデータベースとのやり取りを可能にする。
このような署名は既に現在のコンセンサスのプロトコルの中に何も編集を加える必要無く存在している。
コントラクトをコンセンサスのネットワークから切り離すことは、このトラクトが様々なネットワークと同時にやりとりが出来、同様に仮想的にあらゆる種類のオンラインサービスをともやり取りが出来るようになる。
これは、1つのスマートコントラクトがBitcoinや、Ripple、WebベースのPaypalや、Googleや、Ebay等その他のSSH,LDAP,SMTP, XMPPのようなインターネットのプロトコルともやり取りが出来るようになることを意味する。

もしコントラクトの実装が既存のシステムと切り離されたとしたら、どのようにしてコードは実行されるのだろうか。
ここにスマートオラクルが必要となる。

大半のスマートコントラクトに対しての提案は、コンセンサスのネットワークの内部にあるビットコインでさえも、
外部世界の情報を伝える外部の独立した団体に依拠している、ビットコインのコントラクトは["oracles"](https://en.bitcoin.it/wiki/Contracts#Example_4:_Using_external_state) に依拠しているが、

スマートオラクルでは、この概念を先に進め、オラクルの手に依って信頼出来ないコードが実行される概念を考える。
このときスマートコントラクトは外部世界についての情報を提供する事が出来る信頼されている機関か、半分信頼されている機関であり、
そしてこのコントラクトの当事者が合意したコードの実行を行う。

# スマートオラクルの実装
スマートオラクルの実装方法は幾つかの異なる方法がある。
この大きな構想に対して一層の興味をもった読者の方は最後の3つのセクション[Offline Contracts](#offline-contracts), [Financial Applications and Beyond](#financial-applications-and-beyond) and the [Conclusion](#conclusion)
へと読み飛ばして欲しい。

# IDが安全に確認されたコード
一旦コントラクトを結ぶ両者が、ルールをコードへと翻訳しなければならなかった彼らが制作した規則に合意した。
これは両者が提案されたコートを確認し、合意したものビジネスロジックをコントラクトがきちんと表してるかを確認することは致命的である。
同様に重要な事は、スマートオラクルにアップロードされたコードを簡単に認証することが出来、
既に確認した形と全く同じように出来る再実行できることだ。
これは決定論的なコードの生成、ハッシング、そしてモジュールと共にコードを再利用するきっかけである。

## 決定論的なコンパイル
全てのコントラクトを持っている両者はその最終版の機会が実行できるコードが、全員が納得した論理であることを確認することに対して
これによって、ソースコードは再利用可能なプロセスを通して機械語へとコンパイルされ、シェアされなければならないことを意味している。
 [interpreted languages](http://en.wikipedia.org/wiki/Interpreted_language) にとっては、ソースコードを共有するだけで順分である。いずれにせよ、参加者がスマートオラクルによって実行される最終内容に納得しなければならないということはとても重要だ。

## ハッシング
セキュアなハッシュによる暗号化は、合意したバイナリとソースコードを同定するのに便利な方法だ
ハッシングによって、任意の量のデータのインプットを、短く決まった長さのストリングへとする操作であり、
実用的な使い方として、このハッシュをもちいてあらゆるテキストやデータを一意的に同定するために用いられる。

必ずしも強く必要なわけではないが、我々は[名前空間の衝突に対しての耐久性](http://en.wikipedia.org/wiki/Collision_resistance)があるハッシュ関数を用いることを薦める
同じアウトプットのハッシュをもつ2つのinputを見つけようとすることは、現実的に出来ることではないだろう。
同じハッシュをもつ、動作する2つのコードを作り出すことは非常に難しいだろう、それが、喩え
喩え、ハッシュ関数が[second preimage resistant](http://en.wikipedia.org/wiki/Preimage_attack)なものであったとしても。

しかしながら、もし誰かが同じハッシュを持つ2つの異なるコントラクトを作り出したときには、それは重大な問題を引き起こす。
それゆえに我々はsecond preimageかつ、名前空間の衝突に対する耐久性のある、ハッシュ関数を使用する事を薦める。


# モジュール
伝統的な契約では、良く"ひな形”を共有してきたが、スマートコントラクトでもそれは何も変わらない
あらゆるスマートオラクルのシステムは、一定の形式の再利用したコードを用いようとするだろう。
それによって、便利であると同時にセキュリティも増加する。

様々なコントラクトは、広く使われているモジュールの上に作られる、比較的シンプルで簡単なロジックをもつだろう。
例えばBitcoinや、Rippleと接続するための基本的な機能を内包するモジュールである。
Escrowや、担保などの更に進んだ機能を含むものもありえるだろう。
それらのロジックは多くの独立した機関によって広く使われ、認証されるものとなるだろう。
Codiusは様々なコントラクトによって共有され取り入れられたハッシュによって同定されたモジュールを使用する。

# コードのサンドボックス化
スマートオラクルのコンセプトの核は、ユーザーがコントラクト上のコードに対して合意する事が出来、
そして信頼出来る第三者の機関にアップロードすることが出来、信頼する機関がコードを実行できることだ。
スマートオラクルは、ユーザーのコードを信頼する事はできず、そのコードは悪意のあるコードかもしれないが、
スマートオラクルは、安全にユーザーのコードを実行できなければならない。
オラクルは、自らのシステムを守り、実行している外部の他のコントラクトとの整合性を守らなければならない。

下記の4つがもっとも一般的な、信頼出来ないコードに対してサンドボックス化をするか、もしくは機能を制限するための方法となる。
異なるスマートオラクルのシステムは異なるオプションのセットを選ぶかもしれないが、
セキュリティの増加のために一緒のレイヤーに置かれても良い。
このセクションの最後には、我々は4つの方法をまとめて議論し、Codius のために我々が選んだGoogleのネイティブクライアントに対して説明を行う。

## 1. 仮想マシーン
仮想マシーン環境は1つの物理的なマシーンの中で、分割されているいくつものコンピューターを動作させるための環境のことをいう。
サーバーか、コンピューターは様々なBMを起動することができ、それぞれのVMは単体で完全な動作環境を持っている。
もっとも最近の実装ではVMのセキュリティはコンピュータのプロセッサーの仮想化の仕組みに依拠している。
VMと外の世界とのやり取りや、ホストマシーンが仮想マシーンモニターによって厳しく管理されている、hypervisorとしても知られている。

VMの技術は1960年代に遡る。それはコードのサンドボックス化のために広く使われ
大半のクラウドコンピューティングのプロバイダーは様々なユーザーがサーバーごとにコードを走らせられるようにするために仮想マシーン(VM)を取り入れた。VMは、コードをサンドボックス化するための最もセキュアな方法かも知れないが、不利な点としてはコンピュータの資源の面で、比較的にハイコストであるということだ。
1つ1つのインスタンスが完全なOSを持つため、1つのコントラクトを実行するために時間とエネルギーを必要とする仮想マシーンは、多くのコントラクトを実行するためには不向きである。
それにもかかわらずホストがVMを選択肢として選ぶかもしれないのは、所有者がより一層安全な動作環境のために費用を払おうと思うような
高価なコントラkとの選択肢としてVMがホストに選ばれるかもしれないからだ。


## 2.  保護されたドメインによるOS
保護されたドメイン、いいかえると、"rings"は有名なx86のような多くのプロセッサーの構造の上に立てられている。
保護されたドメインは一般的にOSによって使用され、他のプロセスや、ハードウェアに対してのアクセスから独自のプロセスを孤立させることを可能にしている。完全に保護されたドメインに依存するセキュリティの技術は、プロセスベースの孤立化を含み、FreeBSDや、jailsや、Linux Containers(LXC), [SELinux](http://selinuxproject.org/), [AppArmor](http://wiki.apparmor.net/index.php/Main_Page) など様々なものがある。


[Docker](http://www.docker.com)のようなコンテナシステムは、急速に [有名になった](http://googlecloudplatform.blogspot.com/2014/07/welcome-microsoft-redhat-ibm-docker-and-more-to-the-kubernetes-community.html) 。
何故ならば軽量で直ぐにスタートが出来るためだ。しかしながらコンテナは[十分なセキュリティを持たない。](https://developers.google.com/compute/docs/security-bulletins?_ga=1.91563352.392654364.1401901573)
しかしながらコンテナは信頼出来ないコードをサンドボックス化するために使われることとなるだろう。

このモデルにおいて、全てのセキュリティはオペレーティングシステムが特権的なレイヤーを強制できるかの能力に依拠してしまう。
このことはカーネル上のバグがあった場合には、サンドボックスが破壊されることに繋がるかもしれないことを意味する。
更にいえば、最も有名なカーネルが大きな攻撃の表面を作ってしまっていることは
小さな信頼できるコードベースに依存するサンドボックスに比べるとセキュリティを確保することは根本的に難しくなってしまっている。

いわば、オペレーティングはシステムベースであり、Protection ringsのような機能と、プロセスべースの孤立化のような機能は、セキュリティを増加するために他のメカニズムによってレイヤーを追加されるかもしれない。tional security.

## 3. ソフトウェアの障害分離
[障害分離 (SFI)](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/35649.pdf)
マシーンコードのレベルでソフトウェアを減少された詳細とコマンドが制限された状態にソフトウェアをコンパイルすることによるものである。
許されてない一連の外部のオペレーションを含まないことが
保証されているバイナリーであるかどうか解析的に調べることによって、
サンドボックスはそのルールを強制することが出来る。

SFIは魅力的なサンドボックス化の手段のひとつだ。何故なら証明手段はただ信頼されている構成要素であり、最小の信頼されているコードを使うだけで実装できる。
これは小さい信頼出来るコードベースとなり、コードベースによって、システムを簡単に証明することが出来る、
そしてそれゆえにより一層安全となる。

## 4. 可能性によるセキュリティ
可能性によるセキュリティはプログラムは使われるべきでない機能や資源についての参照を持つことが決して出来るべきではないという設計原理である。
Orwellの1984年の [“英語の表現力を制限することによる個人の思考の抹消”](http://en.wikipedia.org/wiki/List_of_Newspeak_words) による"Newspeak"に似ているものとして、最も単純に分かりやすい。
もし不法な思考を述べるための言葉さえも持たなければ、法を犯すことは出来ないだろう。
プログラムにおいての原理とよく似ている。

スマートコントラクトのシステムは、特定の能力を持った言語の中で書かれる必要なコントラクトによる信頼出来ないコードを
サンドボックス化することが出来る。
そのプログラム言語[E](http://erights.org/index.html)は、騙すことが出来ない可能なトークンを使うことによって、
全てのリソースがアクセスされるようにデザインされた言語である。
Javascriptのような根本的にインタープリター型の言語が根本的に似ている原理を用いている。
その言語は只特定のクラスと機能を持っている、ー例えばブラウザ上で動くwebのAPI-である。
あるシステムはこれらの同じプロパティーを用いて、別々のカスタマイズされた言語を実装することも出来る。
しかし不幸なことに、もし可能性ベースのセキュリティは、使われているサンドボックス化のレイヤーただ1つのレイヤならば
全てのコントラクトの作者は他のコンテキストでは広く使われていない1つの言語を使わなければならなくなってしまう。

## Codiusとgoogle native client Codius and Google Native Client
[Google’s Native Client](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/34913.pdf) 
は大半のコンピュータのプロセッサーによって用いられている低レベルのコマンドである、信頼出来ないx86コードを実行するためのサンドボックスである。
ネイティブのクライアントは、ウェブサイトが通常HTML/CSS/Javascriptに制限されていることに反して、
コンパイルされたバイナリのコードをウェブ上で走らせるために開発されている。
ネイティブのクライアントは、潜在的に悪意あるコードからユーザーを守るために、
制限されたソフトウェアの障害分離の上に数々の改善を行っている。

ネイティブのクライアントはあらゆるプログラミング言語を走らせるために使われる事ができ、
現在はC, C++, Python,V8 Javascript, Ruby, Go, Mono, Lua そして最新のNaClのX86-32とx86-64の構造もサポートしている。
同様にARM、MIPSもサポートしている
Goolge はネイティブクライアントを、多大なコンピューターパワーを必要とするウェブアプリに使用している、例えば[Hangouts Video](http://www.cnet.com/news/in-chrome-googles-hangouts-plugin-goes-extinct/) や [QuickOffice](http://techcrunch.com/2013/02/22/google-ports-quickoffice-to-native-client-for-chrome-will-launch-with-full-editing-features-in-about-3-months/)でありこれらの中で、chrome OSのアプリと信頼出来ないコードのホスティングを行うデータセンターにも使用している。
最新のベンチマークでは、 [benchmarks](https://developer.chrome.com/native-client/faq) 
最新のものは運べるネイティブのクライアントのモジュールを店、10~25% LLVMでコンパイルされたネイティブのコードよりも遅くなっていることを示している、それゆえに、ネイティブクライアントは立ちあげの際に効率的なだけでなく、高性能な実行をもっている。

Codiusはネイティブクライアントを用いている何故ならば、セキュリティ、パフォーマンス、柔軟性の独自のコンビネーションを提供しているためだ。
ネイティブクライアントはVMよりもかなり軽く、コンテナを扱うOS全体の表面よりも小さな攻撃面となっている。
仮想マシンとコンテナは将来的にパフォーマンスとセキュリティのより良いバランスになるように開発されていくかもしれないが、
現在のところは我々の要求を満たしていない。

コントラクトが特定の機能ベースのプログラミング言語によって書かれているように求めることは、
システムに採用されることを不必要に遅らせることになるだろうと議論した。
むしろ、ホストのいくつかの著者が、カスタムか、資格準拠の言語によってコントラクトが書かれることを好むのであれば、
彼らはネイティブクライアントのサンドボックスの中でも書くことが出来るだろう、そして他のセキュリティレイヤーを与えることが出来るだろう。
全てのプログラミングをサポートするために十分に柔軟である一方で、
ソフトウェアの障害分離とネイティブクライアントは小数の信頼できるコードには依拠しており、
そして既に開発されて広く使われていrうモジュールの再利用を認めている。

# コントラクトnoAPI
喩えスマートコントラクトのコードがサンドボックス化され、そして機能が制限されてもスマートオラクルは
特定のAPIを、スマートオラクルが走らせるコントラクトに対して用いることを望むだろう。
機能的により粒度の大きなコントロールをコントラクトに与えるために、
Codiusのコントラクトの執筆者は、どのAPIに対してアクセススべきなのかを明白に定義する。

コントラクトのホストが彼らが選んだAPIを開発し、提供する事が出来るとしても、
我々はサンドボックス内での外部のAPIを用いたコードの実行に対して全体的に議論する。
APIは、複雑な機能を提供するためのブロックであるが、スマートオラクルはの信頼出来るコードの一部でならなければならない。
モジュールは、一方で開発され、コントラクトに組み込まれる事が簡単に出来るが、ホストに組み込まれるものではない。

Although contract hosts can develop and expose any APIs they choose, we would in general argue for an approach that emphasizes code inside the sandbox over external APIs. APIs are the building blocks for complex functionality, but they must become part of the trusted code base of the smart oracle. Modules, on the other hand, can be easily developed and included for specific contracts and are not integrated into host.

Below we describe some of the core APIs we expect smart oracles to offer, and those that Codius will provide.

下記がスマートオラクルが提供すると想定している核となるいくつかのAPIである。
これらはコーディウスによって提供されるだろう
## 一意の秘密鍵の組み
コントラクトの鍵となるプロパティの一つに暗号的なIDを持っていることがある。
とりわけ、走っているコントラクトのインスタンスは、
コントラクトの当事者に対して、コントラクトのホスト上で特定の同定されたコードベースを実行していることを証明しなければならない。

以前のセクションでは、どのようにして契約当事者がコードのハッシュに対して同意するのかを述べた。
特定のホストにおいて走っている特定のインスタンスのハッシュと結びつけるために、ホストはユニークなコントラクトとその公開鍵のキーペアを生成するだろう。

## エントロピー(乱雑さ）

多くのコントラクトの使われ方は暗号を求めている。原始的な暗号はサンドボックス内で実装される一方で、多くの暗号的なプロトコルは
乱雑さを生成するためのよい源、ランダムな値を求めている。
それ故にスマートオラクルは乱雑さを手に入れるためのAPIを提供し、ホストが十分に安全だと考える暗号アプリケーションを提供できるようにするべきだ。

## インターネット

古典的なオラクルの目的は情報交換の現実世界と、スマートコントラクトの状態に対しての情報を提供するためだ。
一般的にはこれはインターネットを通じたサービスによって提供される。
たとえHTTPサービスがはるかに面白くないものであるとしても、（OSI Layer 4, 例えばTCP/UDPのように）
APIの可能性を制限する理由がない。
このことは全てのアプリケーションのプロトコル、例えばHTTP,SMTPそしてbitcoin,Rippleでさえもた外部に向けて直接トランスポートレイヤーを作ってやるだけで、サンドボックス内から呼び出せすことが出来るということだ。

CodiusはTCPとUDPのためのAPIを提供している。現在は、外部に向けたソケットのみが許されている。
なぜなら我々はコントラクトが短い間だけ実行されるプログラムであるだろうと捉えているためからだ。
しかしながら今後、リッスンとハンドリングのイベントのための機能も同様にていきょうするかもしれない。
（コントラクトがリクエストが来るまで保留されてもよい等）


## ファイルシステム
コントラクトが一層複雑になるにつれて、その複雑さを管理しなければならなくなるだろう。
このとき個々のコントラクトをコンパイルして1津のバイナリーかソースコードのファイルとすることが可能かもしれない。
しかしながら、コントラクトがアクセス可能な仮想的なファイルシステムを実装することは一層うなずけることだ。
Codiusのコントラクトでは、スマートオラクルがアクセスコントロールを強制出来るように、
コントラクトがリンクしたあらゆる静的なファイルのハッシュを含めなければならない。

正確な実装は似ているかもしれないが、ファイルシステムのAPIでは、
モジュールを含む機能とは少しことなっている。
モジュールを含むことは他が書き、完全なものとなったコードとの重複をコントラクトが避けるために役立つ。
仮想ファイルシステムを持つことに依って、コントラクトの記載社は論理的にプロジェクトを構造化することが出来る。
更に言えば多くの普通のコードのプロジェクトやユーティリティが、
ファイルシステムのコマンドを使って書かれ、そしてファイルシステムの構造を真似ることで、既存の問題をサンドボックスに追いやることを劇的に簡単にする。

我々はコントラクトがローカルのストレージの有用性を利用することを望むだろうと想定している。
ファイルシステムに書き込み権限を与えることは賢くないように見えるが、ウェブブラウザのローカルストレージと同等のものとして有用なものであると証明されるだろう。


## 時間
正確な時間の情報に対するアクセスが出来ることはあらゆるコンピューティングを行うプラットフォームにとって有用である。
例えば、いくつかの暗号アルゴリズムでは、例えば[時間制ワンタイムパスワード (TOTP)](http://en.wikipedia.org/wiki/Time-based_One-time_Password_Algorithm), では正確な時間への参照を必要とする。

分散形データベースをより効率的に公平に正確にするために、高度に正確な時計は分散形のデータベースにて用いられている、例えば、[Google’s Spanner](http://static.googleusercontent.com/media/research.google.com/en/us/archive/spanner-osdi2012.pdf)である。
Google はGPSと原子時計と作動している、何故ならこれらのデバイスは安く購入出来、
とても正確な、とりわけ一緒に使う際により正確なタイミングのデータを提供しながら作用するためだ。
コントラクトのホストは、呼び出すことが出来る最も正確な時計を使うことを推奨する。


## 追加のAPI
我々が上記のようにAPIが大半のスマートオラクルによって、利用可能になることを望むとしても、
包括的な可能性を全て上げたわけではない。スマートオラクルは一連のAPIを定義し、カスタムのAPIの開発を提案し、開発することさえ行うだろう。
しかしながら、先に述べたように、モジュールはより複雑な機能を装備するための主要な仕組みであるべき一方で、
APIは建設するためのブロックであると考えられるべきだと、我々は主張する。

BitcoinやRipple によってこのシステムが触発されたものであったとしても、
スマートオラクルシステムは特定の分散形のネットワークから独立しており、
そして上記のようなネットワークとやり取りすること制限すらされないことを
我々はこの事実を強調しなければならない。

# コントラクトのホスティング

## 1つの（信頼された）ホストによるモデル
大半の基礎的なスマートオラクルの実装においては、1つのオラクルだけを含む
オラクルはコードを適切に実行すると信頼されており、参加者は誠実に
スマートオラクルが何かのアセットや、契約の支配権と共に消失してしまわないだろうことや、契約当事者との腐敗に手を染めないことを信頼出来なければならない。

現在の多くの会社はコードを他のビジネスや、個人のためには走らせる事を提供している、そしてそのようなものであると想定されている。
1つの信頼されていrうホストのモデルは、インターネットやソフトウェのホスティングサービス,SaaSのプロバイダーの仕組みとよく似ている。
我々は多くの使い方において、1つのホストを使うことによるセキュリティが十分であるだろうことを予想し、
そしてそのような設定がシンプルであることが、より一層魅力的な選択肢となると考えている。

スマートコントラクトが、認められうる方法によって、アウトプットを公開するためには、
スマートオラクルはそれぞれのコントラクトを、固有の公開鍵と秘密鍵の組とともに提供するだろう。
そのオラクルは暗号的にそれぞれのスマートコントラクトに対してのトークンに署名を行うことが出来る、
彼らが公開鍵と秘密鍵の組みを創りだしたことを公に主張する
そのスマートオラクルはとよく知られているものか、もしくは簡単にアクセス可能な公開鍵をもち、　
そのため、契約当事者はお互いの署名を確かめることが出来る。

1つのホストのモデルでは、共有され、与えられる秘密の値によって、契約は共有される。
例えば、中央集権的なウェブサービスでいうところのに対してのAPIの鍵などだ。
このようにして、暗号的な署名を使う代わりに、APIの鍵をを使って
契約の結果もしくは、ある種のトランザクションを開始したことを知らせる事が出来る。

## 複数の（信頼出来ない）ホストのモデル

喩え1つのホストのモデルが数多くの使い方やシナリオに十分であると考えられるかもしれないが、
高額、もしくは信用度の低いシナリオである場合には、多数のホストのモデルに依ってスマートコントラクトのシステムは提供されるのが一番良いだろう。
このモデルでは契約コードは幾つかの独立したスマートオラクルに分散される。例えば10個である。

そして契約の結果が実現するために、多数のオラクルがその結果に合意しなければならず、幾つの合意が必要かがしきい値として設定される。
これは1つのホストだけのモデルよりも設定に費用が掛かるが、
潜在的な単一障害点が無くなるために、より良いセキュリティを保障することが出来るだろう。

実用的には、多数のホストのモデルでは、
下記に詳細を記す、複数の署名（マルチシグ）もしくはしきい値をもつ署名を使うことに依って、実装されることになるだろう。

### 複数の署名（マルチシグ）
マルチシグの仕組みは、多数の予め決められたエンティティが1つの情報に対して署名を行うことで、
特定の数の固有のエンティティの署名が存在しているのであれば、結果は有効であると考えられる。
そして、それぞれのインスタンスは固有の公開鍵と秘密鍵の組みを与えられ、
1つのホストのモデルと似ていて、それぞれのスマートオラクルは公開的にキーペアが、
システムの中で走ってるコントラクトに対して固有であることを公衆に対して証言するだろう。
コントラクトのインスタンスは互いに署名を中央のエンティティに送るか、もしくはどこかに公に公開する。

現在はビットコインのスクリプトはアカウントの管理下にあるマルチシグを可能としており、
Rippleでは、現在マルチシグを対応中である。
BitcoinかRippleのアカウントが幾つかのスマートオラクルの上で走っているコントラクトの鍵のペアによって
コントロールされるようにせて値されることが出来るのであれば、共に存在するって
コントラクトは排他的なコントラクトを他のアセットに対して持つことになるだろう。

現在のところビットコインのスクリプトはアカウントの管理下にある複数の署名を可能としていて、
Ripple のまるち

マルチシグの欠点は、署名が有効であることを証明するのは、
ビットコインと、Rippleのトランザクションの証明者にとって比較的に費用がかかるオペレーションであることだ。
それゆえ、一層の署名を1つのトランザクションに加える事は、
高価なトランザクションの費用を必要とすることとなるだろう。
それにもかかわらず存在するこのモデルの利点は、全てのコントラクトが互いの結果と関係が無い結果をアウトプット出来,
例えば契約の資本について絶対的な支配権を持っている契約当事者のような、他のエンティティによって
自明に集めることが出来ることだ。

不幸なことに、このスキームに参加する大半のホストは、
一層の署名が送られなければならない。
この問題はとりわけ、全ての証明者が全ての署名を承認しなければならない分散形のコンセンサスネットワークに対して生じる。
このため、大半のコンセンサスネットワークは、署名の数と、署名者の数に上限を設けている。
例えば、これを書いている間、ビットコインでは、[15人の署名者迄の許可](http://bitcoin.stackexchange.com/questions/23893/what-are-the-limits-of-m-and-n-in-m-of-n-multisig-addresses)を通常のトランザクションに設けている。
この問題をいえば、しきい値をもつ署名のスキームは、魅力的な選択肢となる。
何故ならば、どれだけ多くの当事者が署名に参加したとしても、これらの結果はただひとつの有効な署名となるためだ。
次のセクションにてしきい値をもつ署名のスキームについて議論する。

### しきい値を持つ署名Threshold Signatures

しきい値をもつ署名は数学的に多数の異なる署名を組み合わせて計算される署名である。
ことなるしきい値署名のスキームは、使われている正確なしきい値に対して異なるレベルのカスタム性を許容している。
だが恣意的なしきい値も支持してしまう。
秘密鍵を組み合わせることは決して再生性することではなく、
むしろ署名を独立した断片として、別々に計算して導き出し、断片を統合して1つのデータのかけらに対する1つの署名へとする

#### 楕円曲線暗号について
楕円曲線暗号のアルゴリズムのしきい値は、 [Ibrahim, M.H. et al (2003)](http://ieeexplore.ieee.org/xpl/login.jsp?tp=&arnumber=1562272&url=http%3A%2F%2Fieeexplore.ieee.org%2Fxpls%2Fabs_all.jsp%3Farnumber%3D1562272) と [Goldfeder, et al (2014)](http://www.cs.princeton.edu/~stevenag/bitcoin_threshold_signatures.pdf) によって示された方法である。
他の間にあるBitcoinとRippleが使われているタイプである。
そのアルゴリズムによって、どの当事者も互いの秘密の値を知ることは出来ない。
(A+B) G = AG + BG
署名は不可分なものとして通常の楕円曲線暗号の署名から生成され、
BitcoinやRippleと共にすぐに動くようになる。このことは恣意的なしきい値のスキームは不可能にしている。
更に言えばこのアルゴリズムによって、多数の当事者の計算をもちい、
署名を生成するためにはコントラクトのインスタンス同士が互いに通信し、お互いを知らなければならないことを示している。

#### (EC)Schnorr 署名について
Sc
The Schnorr signature algorithm is an example of a scheme that allows for the composition of multiple independently generated signatures into one. Each signing entity, a contract instance running on one of the smart oracles, would be able to produce and publish their signature. Another entity could verify each of the shares of the signature and, if there are a sufficient number, compose them. [OpenSSH](http://www.openssh.com/txt/release-6.5) recently added support for a particular type of Schnorr signature called [Ed25519](http://ed25519.cr.yp.to/), and [Ripple](https://ripple.com/dev-blog/curves-with-a-twist/) is currently considering adding support for this signature algorithm. Unfortunately, Bitcoin does not support Ed25519 so this particular threshold scheme would not currently be compatible with it. Nevertheless, Ed25519 represents an efficient algorithm for composable, flexible threshold signatures so we believe it may be a good scheme to be used in concert with the multiple host smart oracle model.

## Billing

One of the most flexible pieces of smart oracles is the billing system that allows contracting parties to pay the smart oracles for the contract execution. The billing system is entirely decoupled from the core system design so smart oracles can accept any payment methods they choose, from credit cards to Bitcoin. The decision to require costs to be prepaid or billed after the fact is also left entirely to the oracles’ operators.

## Fault Tolerance

There are several guarantees that a smart contract could aim to provide, including:

* Validity - The code is faithfully executed as written.

* Availability - It is possible to interact with the contract at any time.

* Confidentiality - Values that are not explicitly meant to be disclosed, will not be disclosed.

Our proposal for smart oracles does not mandate a specific algorithm to be used for fault tolerance, meaning the level of fault tolerance depends entirely on the contract.

For our analysis we assume an example contract using a threshold signature scheme where *t* is the threshold and *n* is the total number of contract hosts. The threshold *t *must be greater than one and less than *n*. To create a signature *t+1* signers are required. We assume that all requests to the contract hosts are initiated by some client. We assume that each client wants its own request to succeed.

Such a contract would provide validity guarantees for up to *t* faults, availability guarantees for up to (*n - t) - 1* faults and no fault tolerance for confidentiality guarantees.

### Confidentiality

If stronger confidentiality guarantees are required, the parties have several options. They may choose to compartmentalize parts of the contract and use different sets of contract hosts for each part. In this case it would be possible to use blind signatures to hide the association between the different parts of the contract.

Another option is to use cryptographic techniques such as homomorphic encryption and zero-knowledge proofs to hide the actual data that the contract hosts are operating on from them.

Finally, in many cases, parties may choose to use offline contracts, which means they do not have to reveal any information to any contract host unless a dispute arises. See section [Offline Contracts](#offline-contracts).

# Contract Clients

In order to manage their participation in smart contracts, the parties need software which implements their side of the interaction with the contracts host.

For many contracts modules we expect there to be corresponding client software. Depending on the use case, this software may have very different characteristics, from elegant graphical user interfaces to barebones command-line tools. For the purposes of this white paper, we assume that the authors of contracts will also provide suitable clients or instructions for third-party developers to let their existing clients interact with the contract.

# Offline Contracts

In the current legal system, most contracts complete "offline", i.e. without invoking the legal system. It is the threat of invoking the legal system which incentivizes the parties to adhere to the agreed-upon terms.

In the realm of smart contracts, offline contracts are also possible and useful. Parties would follow a protocol along these lines:

1. Create a contract with penalties for each party if they violate the agreed-upon terms.

2. Add a random value to the end of the contract code. This will make it intractable to gain any knowledge about the contract details from the hash of the code.

3. Request the public key or keys that the contract *would* receive from the contract host or hosts, but do **not** upload the actual contract.

4. Give the public key(s) access to escrowed funds or some other form of power over the parties’ assets.

5. The parties can now proceed to interact with each other offline.

6. If any party cheats any other, the victim can upload the contract and run it to impose penalties for breach of contract.

As long as none of the parties cheat, the contract will never get uploaded and executed. Some notes:

* Parties will have to make credible threats that they will actually upload the contract and impose penalties if the other side cheats. Again, this is analogous to the current legal system, where parties have to have a convincing threat that they will sue.
One difference is that with smart contracts, the "suit" may be cheaper (nearly free), faster (nearly instant) and have a predictable outcome. 

* As mentioned, this type of contract avoids the costs of running the contracts except in the event of a dispute. This may raise the question how contract hosts make money. We can see two ways:

    1. Contract hosts make money from disputes

    2. Contract hosts make money from issuing the public keys (see step 3 above)

* It is possible to avoid the call to the contract host in step 3 using [identity-based cryptography](http://en.wikipedia.org/wiki/ID-based_cryptography) or by allowing all contracts on the same host to sign messages with a common key (but certain constraints on the message, e.g. forcing the message to adhere to a specific format which includes the contract hash.) It would be the contract host’s choice whether or not to offer such functionality.

# Financial Applications and Beyond

Smart contracts in general can be used to model any type of agreement or relationship that consists of clear conditions and outcomes. Smart oracles makes the implementation simple, flexible, and powerful. 

The following are some of the applications we can anticipate now, loosely ordered from the simplest to the most complex. Since the system is so extensible, we expect the functionality to expand greatly from here as the ecosystem develops and contract authors build on the ever growing base of modules and existing contracts.

1. Bridges between value networks. Distributed networks like Bitcoin and Ripple maintain separate ledgers or blockchains that track accounts and balances. Traditional financial systems have their own ledgers as well. Contracts built on smart oracles can create automatic and fully trustworthy bridges between disparate systems. Such a bridge could accept payments in one system and immediately issue a balance or initiate a payment in another.

2. Escrow. Smart contracts can easily be set up as escrow accounts that monitor an exchange between two people. The buyer of some goods, property, or services would transfer the payment to the contract account. The contract would monitor external services, such as WHOIS registries for domain names or public home ownership records for real estate purchases. When the ownership has been transferred from the seller to the buyer, the contract would automatically release the funds to the seller.

3. Cryptocurrency wallet controls. Currently Bitcoin and Ripple have no good mechanism for enabling pull payments, where the seller can initiate a payment on behalf of the buyer in the way that credit and debit cards do. Wallets controlled by contracts could include many different types of complex controls, from daily withdrawal limits to granting and revoking access for specific entities. This would enable subscription and conditional payments, and granular controls over wallet access without disclosing the private key.

4. Auctions for digital assets. A smart contract can trivially carry out the rules for an auction if it is given ownership over a digital asset or title. It can either be setup to accept payments on a network like Bitcoin or Ripple as bids, and return all but the winning person’s bid, or signed transactions can be stored by the contract code directly and only the winner’s submitted.

5. Derivatives. Contracts that monitor the performance of digital or non-digital assets can also be used as futures, forwards, swaps, options.

6. Debt and equity. Other securities based on payments and rights that are carried out according to predefined rules can also be written as smart contracts. 

7. Smart property. The classic example of smart property is a car that knows who its owner is based on a transferable but non-forgeable digital token. Contracts can be set up to govern the transfer of ownership and accompanying rules. This includes temporary delegation and potentially use of the property as collateral in other agreements.

8. Voting. In the future smart contracts can be used to enforce democratic, bureaucratic, and other types of control structures over assets or even organizations. As with all of the other applications, the contracts enforce predefined rules, even including rules for modifying the contract’s own code. Many non-financial applications require more complicated infrastructure and a more developed ecosystem so we expect that it will take some time for this to be built.

# Conclusion

Smart contracts are an exciting new frontier for technology, business, and law. We hope that this paper and our implementation is a contribution towards bringing these concepts to life.

Smart oracles combine the idea of an oracle, which provides information about the real world, with a sandboxed code execution environment. It is independent of existing distributed networks such as Bitcoin and Ripple and can interact with any Internet-based service, including all distributed consensus databases. Separating the untrusted code execution from distributed networks reduces the complexity and thus increases the security of both systems.

The Codius implementation uses Google’s Native Client to sandbox untrusted code, which enables developers to write contracts in any programming language. It uses deterministic compilation, hashes and signed keys to securely identify contracts and modules. We suggest methods for multi-party signatures to distribute computing for lower trust or higher value scenarios.

Codius and smart oracles in general open up new possibilities for developers, entrepreneurs, and enterprising legal and financial professionals. Agreements that previously required lengthy legal contracts can be translated into code and run automatically by smart oracles. Smart contracts hold the potential to empower people to build a fairer, more affordable and more efficient legal system and smart oracles are one of the simplest ways to realize that dream.

Want to get involved? Join the community! Visit [www.codius.org](http://www.codius.org)

# Acknowledgements

This paper was authored by Evan Schwartz and Stefan Thomas at Ripple Labs in San Francisco. Special thanks to David Schwartz for pointing out the concept of Offline Contracts.

The contributions from the community are too numerous to list, but we would like to acknowledge a few highly dedicated individuals and teams.

* Gavin Andresen, who independently arrived at the idea of [programmable ](http://gavintech.blogspot.com/2014/06/bit-thereum.html)[oracles](http://gavintech.blogspot.com/2014/06/bit-thereum.html).

* Mike Hearn for his feedback, his inspiration and pioneering work on [smart contracts](https://en.bitcoin.it/wiki/Contracts) and for his relentless drive to make them a reality.

* Social Minds Inc. ([Reality Keys](https://www.realitykeys.com/)), the[ Orisi](https://github.com/orisi/wiki/wiki/Orisi-White-Paper) team and the [Early Temple project](http://earlytemple.com/) for their implementations of real-world - solo and multi-signature - oracles.

* The [Ethereum](https://www.ethereum.org/) team for giving smart contracts a platform and introducing thousands of new people to the concept.

* [Google](http://www.google.com/) and the [Native Client](http://www.gonacl.com/) team for their feedback and continued support.

* James Hazard of [CommonAccord](http://www.commonaccord.org/) for his feedback on the white paper.