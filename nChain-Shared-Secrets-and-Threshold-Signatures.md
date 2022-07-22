声明：github markdown 文件无法支持公式渲染, 安装插件 MathJax Plugin for Github [Click](https://chrome.google.com/webstore/detail/mathjax-plugin-for-github/ioemnmodlmafdkllaclgeombjnmnbima) 即可解决.

# 一. 介绍

本文包含以下内容：

1. 介绍如何在 N 个实体间共享秘密，如何实现两个共享秘密的加法和乘法以及求逆；介绍拥有一般数量的参与者的情况，然后，给出一个只有三个参与者的实例。

2. 研究一个具体的使用案例：门限签名方案；在该方案中，参与者必须合作才能生成消息的签名；同时，介绍拥有一般数量的参与者的情况下的方案，并研究一个实例。

3. 门限签名方案允许在不生成签名私钥的情况下产生合法的数字签名；所谓的“门限非最优”, 是指重构秘密所需的秘密份额数量小于生成签名所需的秘密份额数量，因此，当某个秘密份额丢失时, 签名的私钥（即共享秘密）仍然可以恢复出来；同时，这种方案计算高效、容易实现；

4. Shamir 秘密共享 [Click](https://dl.acm.org/doi/abs/10.1145/359168.359176)

    Shamir 门限共享是理解后面内容的基础, 一定要理解！！！


* 历史

  1979年，Adi Shamir 基于多项式插值算法设计了 Shamir(t,n) 门限秘密共享体制;


* 用途：

  假设我们需要在 n 个用户间共享一个秘密 S，首先，我们把秘密 S 进行特定运算，得到 n 个秘密碎片 S_i (0 < i <= n),交给 n 个人保存，当至少 t 个人同时拿出自己所拥有的秘密碎片 Si 时，即可还原出最初的秘密 S; 如果只有 t-1 个秘密碎片（甚至更少）, 则无法得到关于秘密 S 的任何信息.


* 算法

  包括两个算法: 秘密份额生成 和 秘密重构

  a. 秘密碎片生成：
  首先，构造一个 t-1 阶多项式 F, 即: $F = c_{t-1}x^{t-1} + ... + c_1 x + S \mod p$
  其中, S 为我们想要共享的秘密, p为素数, 且 $S \in Z_p$
 
  取 n 个不相等的 x 值, 如 x = 1, 2, ..., n, 代入 到 F(x) 中, 得到 n 组 $(x_i, y_i)$, $1 \le i \le n$, 分配给 n 个人, 同时公开 p, 销毁多项式，每个人 
  负责保密自己的 $(x_i, y_i)$.

  b. 秘密重构
  给定 t 个点, 可以确定一个唯一的 t-1 阶多项式, 因此，拥有秘密份额的 n 个人中的任意 t 个人就可以恢复出 t-1 阶多项式 F;

  当 x=0 时, 可通过 F(0) = S 恢复出 S.


5. 椭圆曲线 [Click](http://aeuso.org/includes/files/articles/Vol5_Iss18_2577-2584_An_ElGamal_Encryption_Scheme_of_Pau.pdf) 


    椭圆曲线在密码学中的使用是在1985年由 Neal Koblitz 和 Victor Miller 分别独立提出的, 并在2004年至2005年开始广泛应用. 与已有的方案相比，椭圆曲线密码能够大大缩减所需的密钥长度(实现同等安全强度).


# 二. 秘密共享

  此章节围绕着 如何创建共享秘密, 如何验证多方共享信息的正确性(称为联合可验证随机秘密共享)进行介绍，同时讲解如何计算两个秘密的加法, 乘积和逆元的秘密份额; 

2.1 联合可验证随机秘密共享 [1]

这一节里面，重点关注的问题：

* 如何创建秘密共享?

  这一小节主要是对 Shamir 门限秘密共享的深入理解和灵活运用. 前面的“介绍”部分已经强调了 Shamir 门限共享的重要性, 从这节开始, 以及后面的每个章节也都躲不开对Shamir门限共享的讨论. 

  总体来说, 秘密共享的创建方式就是对 Shamir 门限秘密共享的叠加使用.

  这里的公式原理讲解有待补充！！！ 

* 如何验证多方共享信息的正确性?

    由于每个参与者 p_i 都构造了一个多项式来共享秘密, . 

* 如何联合计算 椭圆曲线 (ECC) 的公钥?

   假设 ECC 的私钥为 S, 群的生成元为 G, 则公钥为 SG, 那么, 根据 椭圆曲线密码的安全性假设, 知道 G 和 sG, 想要解出 s 在计算上是一件非常困难的事情. 因此, 要想求出公钥, 首先必须计算出私钥, 即共享的秘密 S. 

    由于私钥 S 由 N 个参与者共享, 因此, 需要根据拉格朗日插值算法重构出每个参与者 p_i 自己的秘密份额 s_i, 然后计算得到公钥份额 s_iG, 最后, 通过 $\sum_{i=1}^{t+1}G$, 就可以得到 SG.    

2.2 共享秘密的加法


2.3 共享秘密的乘法


2.4 求一个共享秘密的逆


# 三. 秘密共享实例
3.1 联合可验证随机秘密共享


3.2 共享秘密的加法


3.3 共享秘密的乘法


3.4 求一个共享秘密的逆


# 四. 门限签名
4.1 共享密钥生成和验证


4.2 临时密钥份额生成


4.3 签名生成


# 五. 门限签名实例
5.1 共享私钥生成和验证


5.2 临时密钥份额生成


5.3 签名生成


# 六. 参考文献
[1] Pedersen, T. P. "A threshold cryptosystem without a trusted
party." Workshop on the Theory and Application of Cryptographic
Techniques. Springer, Berlin, Heidelberg, 1991. [Click](https://link.springer.com/chapter/10.1007/3-540-46416-6_47)

[2] Gennaro, R, et al. "Robust threshold DSS signatures." International
Conference on the Theory and Applications of Cryptographic Techniques.
Springer, Berlin, Heidelberg, 1996. [Click](https://link.springer.com/chapter/10.1007/3-540-46416-6_47)
