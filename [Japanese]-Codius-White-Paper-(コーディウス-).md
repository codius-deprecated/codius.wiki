Stefan Thomas, Evan Schwartz — info@codius.org
***

> 私達が紙の世界に生きていることを、現在の機関は当然だと思っている。私達は紙に書かれた契約、法律、形式と関係を持っている。
> スマートコントラクトは、理論や、第三者や、それらのツールによって、強いられているメンタルとコンピューターのトランザクションのコストを削減することが出来る。検索し、交渉し、コミットし、実行し、判決を行う契約の段階がスマートコントラクトの領域を構成する。

> \- Nick Szabo, [Formalizing and Securing Relationships on Public Networks (1997)]より(http://szabo.best.vwh.net/formalize.html)


> [O]ur institutions still take for granted that we live in a world of paper. We formalize our relationships with written contracts, written laws, and forms designed for paper [...]

> Smart contracts reduce mental and computational transaction costs imposed by either principals, third parties, or their tools. The contractual phases of search, negotiation, commitment, performance, and adjudication constitute the realm of smart contracts. 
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

スマートオラクルでは、この概念を先に進め、信頼出来ないコードがオラクルの手に置くコンセプトを考える。
スマートコントラクトは信頼されている期間と、半分信頼されている期間の両方が外部世界についての情報を提供する事ができ、
コントラクトを行っている両者が納得できるコードの実行を行う。

proposals for smart contracts, even those that are internal to consensus networks like Bitcoin, depend on independent entities to inform contracts about the state of the outside world. Bitcoin contracts rely on ["oracles"](https://en.bitcoin.it/wiki/Contracts#Example_4:_Using_external_state) to attest to facts from the outside world by [introducing signatures into the network](https://github.com/orisi/wiki/wiki/Orisi-White-Paper) if and only if specific conditions are met. Smart oracles takes this concept a step further to place the untrusted code execution in the oracles’ hands. The smart oracles are trusted or semi-trusted entities that can both provide information about the outside world and execute the code to which the contracting parties agreed.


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

とても重要というわけではないにしろ、我々は[名前空間の衝突に対しての耐久性](http://en.wikipedia.org/wiki/Collision_resistance)があるハッシュ関数を用いることを薦める
喩え、ハッシュ関数が[second preimage resistant](http://en.wikipedia.org/wiki/Preimage_attack)な
しかしながら誰かが同じハッシュを持つ2つの異なるコントラクトを作り出したときには、それは重体な問題を引き起こす。
これは2つのインプットが同じアウトプットのハッシュになることように、動作可能な2つのコードを作ることが例外的に難しいだろうが、
## Hashing

Cryptographically secure hashes are a convenient way to identify agreed-upon binaries or source code files. Hashing functions take arbitrary amounts of data as inputs and produce a short, fixed-length string of characters that. For practical purposes, this "hash" can be used to uniquely identify any text or data. 

Although it might not be strictly necessary, we recommend using [collision-resistant](http://en.wikipedia.org/wiki/Collision_resistance) hash functions. This means that it would be impractical to attempt to find two inputs with the same output hash. It would be exceptionally difficult to produce two pieces of working code with the same hash, even using a hash function that is only [second preimage resistant](http://en.wikipedia.org/wiki/Preimage_attack). However, it would cause serious problems if someone could create two distinct contracts with the same hash. Therefore we recommend hash functions that are second preimage and collision resistant.

# モジュール
伝統的な契約では、良く"ひな形”を共有してきたが、スマートコントラクトでもそれは何も変わらない
あらゆるスマートオラクルのシステムは、一定の形式の再利用したコードを用いようとするだろう。
便利であると同時にセキュリティも加えることとなる。

様々なコントラクトは、広く使われているモジュールの上に作られる、比較的シンプルで簡単なロジックをもつだろう。
多くの独立した期間によって広く使われ、認証されるであろうロジックである。



## Modules

Traditional contracts often share common "boilerplate" elements and smart contracts are no different. Any smart oracle system is likely to offer some form of code reuse. This adds convenience as well as security. 

Many contracts will have relatively simple and easy to understand logic built on top of well-known and widely used modules. Modules could encompass basic functionality, such as mechanisms to connect to Bitcoin or Ripple. They could also include more advanced features such as a standard auction, escrow, or bond implementation. The logic would likely be widely used and verified by many independent parties.

Codius uses modules identified by hashes that can be shared and imported by multiple contracts.

# Code Sandboxing

The heart of the smart oracles concept is the ability for users to agree on the code of a contract and then to upload it to a trusted third party or parties for them to execute it. Smart oracles must be able to safely execute the user code, which is untrusted and may actually be malicious. Oracles must protect their own systems and the integrity of the other contracts they are running.

The four most commonly cited methods for sandboxing, or constraining the functionality of, untrusted code are described below. Different smart oracle systems may choose to use distinct subsets of these options, but they can be layered together for increased security. At the end of this section we will discuss the four methods together and explain our selection of Google’s Native Client for Codius

## 1. Virtual Machines (VMs)

Virtual Machines (VMs) are environments that emulate separate computers within a single physical machine. A server or computer can run multiple VMs and each will have its own complete operating system. In most modern implementations, VM security relies on the computer processor’s virtual instruction set. Communications between the VM and the outside world or the host machine are strictly managed by a Virtual Machine Monitor, also known as a hypervisor. 

VM technology dates back to the 1960s and is now widely used for sandboxing code. Most cloud computing providers use VMs to run multiple users’ code per server. VMs may be one of the more secure methods for sandboxing code but the downside is that they are relatively costly in terms of computer resources. Since each instance contains a full operating system, the time and energy to start one each time a contract is run is impractical for many contracts. Nevertheless, hosts may choose to offer VMs as an option for high value contracts where the owners will be willing to pay more for a safer execution environment.

## 2. Operating System Protection Domains

Protection domains, or "rings", are built into many processor architectures, notably x86. They are used typically by the operating system and allow it to isolate individual processes from each other and from access to the underlying hardware. Security techniques that ultimately rely on protection domains include process-based isolation, FreeBSD jails, linux containers (LXC), [SELinux](http://selinuxproject.org/), [AppArmor](http://wiki.apparmor.net/index.php/Main_Page) and many more.

Container systems, such as [Docker](http://www.docker.com), are quickly [gaining popularity](http://googlecloudplatform.blogspot.com/2014/07/welcome-microsoft-redhat-ibm-docker-and-more-to-the-kubernetes-community.html) over traditional VMs for software deployment because they are lighter and faster to start. However, these containers are [not secure enough](https://developers.google.com/compute/docs/security-bulletins?_ga=1.91563352.392654364.1401901573) to be used as a sandboxing technology for untrusted code. 

Under this model, all of the security relies on the host operating system’s ability to enforce the privilege layers. This means that bugs in the kernel may lead to sandbox exploits. Furthermore, most popular operating system kernels provide a very large attack surface making it fundamentally harder to guarantee their security compared to a sandbox that relies on a smaller trusted code base. That said, operating system-based features such as protection rings and process-based isolation can be layered with other mechanisms for additional security.

## 3. Software Fault Isolation

[Software Fault Isolation (SFI)](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/35649.pdf) relies on compiling software to a reduced instruction set, or constrained set of possible commands at the machine code level. The sandbox can enforce its rules by statically verifying the binary to ensure that it does not include any operations outside of the allowed set.

SFI is an attractive form of sandboxing, because the verifier is the only trusted component and can be implemented using very little code. This results in a minimal trusted code base, which makes the system easier to verify and therefore more likely to be secure.

## 4. Capability-based security

Capability-based security is the design principle that programs should not even be able to reference functionality or resources that they are not meant to use. It is most simply understood as akin to "Newspeak" from Orwell’s *1984*, which seeks to [“eliminate personal thought by restricting the expressiveness of the English language.”](http://en.wikipedia.org/wiki/List_of_Newspeak_words) You cannot break the law if you do not even have the words to express an illegal thought. The principle for programs is similar.

A smart contract system could sandbox the untrusted code by requiring contracts to be written in a specific capability-based language. The programming language [E](http://erights.org/index.html) was specifically designed to require that all resources be accessed using unforgeable capability tokens. Interpreted languages such as JavaScript fundamentally use a similar principle: the language only exposes certain classes and functionality – such as web APIs – in the browser. A system could also implement a separate custom language with these same properties. Unfortunately, if capability-based security is the only sandboxing layer used, every contract author will be forced to use a single language that is not widely used outside of this context.

## Codius and Google Native Client

[Google’s Native Client](http://static.googleusercontent.com/media/research.google.com/en/us/pubs/archive/34913.pdf) is a sandbox for running untrusted x86 code, the low-level commands used by most computer processors. Native Client was developed to run compiled binary code on the web, as opposed to the HTML/CSS/Javascript that websites are normally limited to. Native Client makes a number of improvements on top of software fault isolation (described above) to provide a constrained execution environment that protects users from potentially malicious code. 

Native Client can be used to run any programming language and currently supports C, C++, Python, V8 JavaScript, Ruby, Go, Mono, and Lua. Recent versions of NaCl support x86-32 and x86-64 architectures, as well as ARM and MIPS. Google uses Native Client for computationally intensive web apps, such as [Hangouts Video](http://www.cnet.com/news/in-chrome-googles-hangouts-plugin-goes-extinct/) and [QuickOffice](http://techcrunch.com/2013/02/22/google-ports-quickoffice-to-native-client-for-chrome-will-launch-with-full-editing-features-in-about-3-months/), among others, as well as ChromeOS apps and datacenter hosting of untrusted code. The latest [benchmarks](https://developer.chrome.com/native-client/faq) have shown that Portable Native Client modules run only 10-25% slower than LLVM-compiled native code, so Native Client is not only efficient to start up but it also provides performant execution.

Codius uses Native Client because it provides a unique combination of security, performance, and flexibility. 

Native Client is lighter weight than a VM and provides a much smaller attack surface than an entire operating system managing containers. VMs and containers may develop a better balance of performance and security in the future, but they do not meet our requirements at present. 

We argue that requiring contracts to be written in a specific capability-based programming language would needlessly hamper the adoption of the system. Rather, if some authors or hosts prefer contracts to be written in a custom or capability-based language they can also do so within the Native Client sandbox and it will provide yet another security layer.

Software fault isolation and Native Client rely on a minimal trusted code base while being flexible enough to support all programming languages and allow for the reuse of already-developed and widely-used modules.

# Contract APIs

Even though the smart contract code is sandboxed and the functionality is constrained, smart oracles will want to expose specific APIs (Application Programming Interfaces) to the contracts they run. In order to give more granular control over contract functionality, Codius contract authors explicitly specify what APIs they should be able to access.

Although contract hosts can develop and expose any APIs they choose, we would in general argue for an approach that emphasizes code inside the sandbox over external APIs. APIs are the building blocks for complex functionality, but they must become part of the trusted code base of the smart oracle. Modules, on the other hand, can be easily developed and included for specific contracts and are not integrated into host.

Below we describe some of the core APIs we expect smart oracles to offer, and those that Codius will provide.

## Unique Secret and Key Pair

One of the key properties of a contract is that it has a cryptographic identity. Specifically, a running instance of a contract has to be able to prove to the contracting parties that it is indeed a specific, identified code base running on a specific contract host.

In a previous section we addressed how parties can agree on the hash of the code. To associate this hash with a given instance running on a specific host, this host will generate a unique key pair for each contract and sign the public key.

## Entropy (Randomness)

Many contract use cases require cryptography. While cryptographic primitives can be implemented inside of the sandbox (assuming the sandbox is efficient enough), many cryptographic protocols require a good source of entropy, or random values. Therefore smart oracles should provide an API for obtaining entropy that the host deems secure enough for cryptographic applications.

## Internet

The classic use of oracles is to interact with the real world and provide information about its state to smart contracts. Generally this means interacting with services via the Internet. Even though HTTP services are probably the most interesting by far, we see no reason to restrict API capabilities higher than the transport layer (OSI layer 4, e.g. TCP/UDP). This means that any application layer protocols, such as HTTP, SMTP, even Bitcoin or Ripple can be used from within the sandbox simply by making direct transport layer calls to the outside.

Codius provides APIs for TCP and UDP. Currently, only outgoing sockets are permitted, due to the fact that we assume contracts will be short-running programs. However, in the future there may be functionality for listening and handling events as well. (Contracts may be suspended until a request arrives etc.)

## Filesystem

As contracts grow in complexity so too will the need to manage this complexity. It may be possible to compile each contract into a single binary or source code file. However, it makes more sense to implement a virtual filesystem that contracts can access. This provides a way to bundle contracts with static data. Codius contracts must include the hashes of any static files they link to so the smart oracle can enforce access controls.

The filesystem API is slightly different than the functionality to include modules, although the exact implementation may be similar. Including modules allows contracts to avoid duplicating code that others have written and perfected. Having a virtual filesystem allows contract authors to structure their projects in logical ways. Furthermore, many normal code projects and utilities are written using filesystem commands so emulating that structure makes it significantly easier to port existing programs into the sandbox.

We also anticipate that contracts will want to make use of some local storage facility. Providing filesystem write access seems unwise but an equivalent to the web browser’s local storage may prove useful.

## Time

Having access to accurate time information is a useful ability for any computing platform. For example, some cryptographic algorithms, such as [time-based one-time password (TOTP)](http://en.wikipedia.org/wiki/Time-based_One-time_Password_Algorithm), require an accurate time reference.

Highly accurate clocks are also used in distributed databases, such as [Google’s Spanner](http://static.googleusercontent.com/media/research.google.com/en/us/archive/spanner-osdi2012.pdf), in order to make these more efficient, fair and accurate. Google operates GPS and atomic clocks, because these devices are cheap to purchase and operate while providing very accurate timing data, especially when used together. We recommend that contracts hosts provide a timing API using the most accurate clock they can muster.

## Additional APIs

Although we expect the aforementioned APIs to be made available by most smart oracles, this is not an exhaustive list of possibilities. Smart oracles can define the sets of APIs they will offer or even develop custom ones.  However, as was previously mentioned, we argue that APIs should be thought of as building blocks while reusable modules should be the main mechanism for harnessing more complex functionality.

We should highlight the fact that although this system has been inspired by Bitcoin and Ripple, it is independent of any particular distributed network and is not even limited to interacting with these types of networks. 

# Contract Hosting 

## Single (Trusted) Host Model

The most basic implementation of smart oracles involves only one oracle. The oracle is trusted to execute code properly, and the participants must have faith that it will not disappear with any assets the contract controls or collude with any of the contracting parties.

Many companies today offer to run code for other businesses and individuals, and are trusted to do so. The single trusted host model is similar to internet hosting services and software as a service (SaaS) providers. We anticipate that for many use cases the security of using a single host will be sufficient, and the simplicity of such a setup will make it an attractive option.

In order for smart contracts to publish their outcomes in a verifiable way, smart oracles will likely supply each contract with a unique public/private key. The oracles can cryptographically sign a token for each smart contract to publicly assert that they generated that public/private key pair specifically for the instance of that particular contract running on their system. The smart oracles would have well-known or easily accessible public keys so that contracting parties could verify these signatures. In the single host model, contracts could also be given shared private values, such as the API keys for other centralized web services. A contract could thus report its results or initiate some kind of transaction using the API key instead of using a cryptographic signature.

## Multiple (Untrusted) Host Model

Although the single host model may be deemed adequate for a large number of use cases, scenarios that involve high value or low trust will be served best by the multiple host model. In this model the contract code is distributed to some number of independent smart oracles, for example 10. A threshold is set such that some number of those oracles must agree on the results in order for the contract outcomes to be realized. For example, one could use a 7-of-10 scheme that allows for up to three oracles to behave maliciously, be offline, or even be hacked without affecting the execution of the contract. This would be more complicated and costly to setup than the single host model, but it would provide better security guarantees because there would be no single point of potential failure. In practice, the multiple host model would likely be implemented using cryptographic multi-signatures or threshold signatures, both described below. 

### Multi-Signatures

Multi-signature schemes involve multiple predetermined entities signing a single bit of information such that the result is only considered valid if a specific number of the original entities’ signatures are present. Smart contracts that are set up to use multi-signatures would be run on independent smart oracles, and each instance would be given a unique public/private key pair. Similar to the single host model, each smart oracle would publicly attest to the fact that the key pair is unique to the specific contract running on its system. The contract instances would each send their signatures to some central entity or publish them somewhere publicly. 

Currently, Bitcoin scripts enable multi-signature controlled accounts and Ripple multi-signature support is under development. A contract Bitcoin or Ripple account could be set up to be jointly controlled by the key pairs of the contract instances running on a number of smart oracles so that the contract would have exclusive control over those assets. The downside of multi-signatures is that verifying signatures is a relatively costly operation for the Bitcoin and Ripple transaction validators, so adding more signatures for a single transaction will lead to higher transaction fees. Nevertheless, the advantage of this model is that all of the contracts can produce their results independent of one another, and the signatures can be trivially collected by another entity, such as the contracting party that ultimately "wins" control of the funds.

Unfortunately, the more hosts are participating in the scheme, the more signatures have to be submitted. This matters especially for distributed consensus networks, where every validator has to verify every signature. Because of this, most consensus networks impose limits on the number of signatures or the number of signers. For example, at the time of writing, Bitcoin [allows up to 15 signers](http://bitcoin.stackexchange.com/questions/23893/what-are-the-limits-of-m-and-n-in-m-of-n-multisig-addresses) in standard transactions.

To address this issue, threshold signatures schemes are an attractive option as they result in a single valid signature, no matter how many parties have participated in the signing. We’ll discuss them in the next section.

### Threshold Signatures

Threshold signatures are signatures computed by mathematically combining multiple distinct signatures. Different threshold signature schemes allow for different levels of customizability for the precise threshold used, but some support arbitrary thresholds. It is important to note that the joint private key is never recreated but rather the independent pieces of the signature are computed separately and then merged into a single signature for a specific piece of data.

#### For (EC)DSA Signatures

The Threshold Elliptic Curve Digital Signature Algorithm is a method described by [Ibrahim, M.H. et al (2003)](http://ieeexplore.ieee.org/xpl/login.jsp?tp=&arnumber=1562272&url=http%3A%2F%2Fieeexplore.ieee.org%2Fxpls%2Fabs_all.jsp%3Farnumber%3D1562272) and [Goldfeder, et al (2014)](http://www.cs.princeton.edu/~stevenag/bitcoin_threshold_signatures.pdf) to jointly generate an ECDSA signature, the type used by Bitcoin and Ripple amongst others. The algorithm is designed so that none of the parties learns anything about the secret values of the others. The signature produced is indistinguishable from a normal ECDSA signature so it would work immediately with Bitcoin, Ripple, and other systems without any modifications. The downside is that at present the best version of the algorithm requires that the total number of parties, n, be at least 2t+1, where t is the security threshold. This would make arbitrary threshold schemes impossible. Furthermore, this algorithm uses multi-party computation, which means that the contract instances must know about and communicate with one another to generate the signature.

#### For (EC)Schnorr Signatures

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