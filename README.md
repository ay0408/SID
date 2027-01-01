# $(\epsilon,\beta)$-Smooth Indistinguishable Distributions

We propose $(\epsilon,\beta)$-smooth indistinguishable distributions, a novel family of probability distributions for $\epsilon$-differentially private mechanisms. **The idea enables the unified and more flexible constructions of global sensitivity- and smooth sensitivity-based mechanisms for the general $d$-dimensional cases.**

This page provides the results showing that the proposed distributions can significantly reduce the (expected) noise amount compared to existing basic distributions, including the Laplace distribution and $(\alpha,\beta)$-admissible distributions, which have been well-discussed also for various tasks other than numeric query. 

The "d=2" folder also contains image diagrams of two-dimensional $(\epsilon,\beta)$-smooth indistinguishable distributions.

In addition to the results presented in the paper, we also provide some results of the $d=3$ case. Due to intensive computational costs, we considered only the cases SID-I, II, III, and VI when $\epsilon=5$; nevertheless, the provided results indeed show the superiority of the smooth indistinguishable distributions. For practical purposes at this point, it might be advisable to focus solely on SID-I (and II) and pre-determine $r$ to a reasonably fixed value. (Naturally, finding the theoretically "optimal" distributions should remain an ongoing topic of research.)

## Regarding the $\beta$ Value

In general, the values of $\beta$ satisfying $S(x) = LS(x)$ are relatively large. By expanding the range of "possible" (e.g., to converge the expected noise amount) $\beta$ values, the possibility of using such $S$ in the mechanism increases.

In practice, the value of $\beta$ should be determined based on factors such as $\mathbb{E}\[S(x) \cdot \|Z|\_1\]$ and depends on the query function $f$; therefore, it must be considered in light of each specific analytical task. However, in any case, the experimental results suggest that using Smooth Indistinguishable Distributions can significantly reduce the expected noise amount compared to existing basic mechanisms.

## Important Future Challenges
・Theoretically investigating an "optimal" smooth indistinguishable distribution that, for example, minimizes the expected noise amount. (When $\beta = 0$, they should be the distributions associated with the staircase mechanisms [[Geng and Viswanath, 2016](https://ieeexplore.ieee.org/abstract/document/7345591), [Geng et al., 2015](https://ieeexplore.ieee.org/abstract/document/7093132)], but I have no awareness of the other cases and scenarios. By the way, the re-interpretation of the staircase mechanism via the smooth indistinguishable framework is also addressed in this study, and the evaluation files are provided in the "SM-SID" folder.) ← In this regard, I don't believe that a mechanism with smaller noise amount is necessarily "better". Therefore, in this study focusing primarily on proposing a new family of distributions for the unified and flexible constructions of mechanisms, we selected only the Laplace mechanism, a traditional basic mechanism, as our comparison when $\beta = 0$ for the first evaluation. (The results of our experiments comparing expected noise amount should be treated as purely indicative.)

・Regarding the PolyPlace distribution [[Hladík and Tětek, 2025](https://doi.org/10.4230/LIPIcs.FORC.2025.2)], given that the study was specialized for the $d=1$ and $\beta > 0$ case, and that the distribution converges to the Laplace distribution when $\beta \rightarrow 0$, this study does not include it as a comparison. However, because it may be possible to improve the PolyPlace distribution by integrating the idea with our proposed framework (and vice versa), we will continue to monitor the situation. (In [our next project](https://github.com/ay0408/StairPolyPlace), we propose the StairPolyPlace mechanisms using the smooth indistinguishable framework and compare them with the PolyPlace mechanism. They achieve a smaller noise amount than the PolyPlace mechanism when $\beta$ is small because they match the staircase mechanism when $\beta$ is 0, but as $\beta$ increases, the PolyPlace mechanism outperforms.) (By the way, note that the approach of the PolyPlace distribution is still based on "given" functions and lacks the flexibility of the mechanism construction. In contrast, our smooth indistinguishable framework does not require to fix a base function, and you can use just about any function (that you like) as a basis.)

・The differential privacy guarantees in Theorems 1 and 2 are not perfectly tight. For example, the value of $\frac{S(y)}{S(x)}$ should be handled with greater care, and mechanism (6) should satisfy  
$\ln\left( \max_{z \in [0,\infty)} \max_{k \in \[1/e^{\beta},e^{\beta}\]} \left( \frac{h(\max(0,k \cdot z - \min(1,k)))}{h(z)} \cdot k \right) \right)$-differential privacy.  
Addressing this issue alone should significantly reduce the amount of noise compared to the results on this page, and it should also broaden the range of possible $\beta$ values. However, the numerical discussion might prove more difficult. By investigating such tighter guarantees, I would like to find a more reasonable family of probability distributions for $\epsilon$-indistinguishable mechanisms that satisfies more detailed conditions and includes the PolyPlace distribution.

・Refining the convergence conditions of the expected noise amount for the multi-dimensional case. (In the experiments, we considered minimizing it under $\epsilon' > \beta \cdot (d+1)$ where the convergence is guaranteed in the paper. However, it might converge even when using a slightly smaller $\epsilon'$.)  
In addition, we should also consider the convergence of the variance of the noise amount. (It is easy to see that it converges when $\epsilon' > \beta \cdot (d+2)$; however, we have not yet discussed for the case where $\epsilon' \leq \beta \cdot (d+2)$. Therefore, in fact, any results in the paper where $\epsilon' \leq \beta \cdot (d+2)$ might be better regarded as merely a reference. (That said, the proposed distributions are still more recommendable than existing ones.))

・It cannot be ruled out that there may be $(\alpha,\beta)$-admissible distributions that outperform $(\epsilon,\beta)$-smooth indistinguishable distributions but are not yet known or have not been discussed or studied in detail. Keeping this in mind, if such distributions are found, we intend to incorporate them and (even if none are found, we will continue to) seek a family of probability distributions that is preferred over the current one. At that time, it might also be worthwhile to take a closer look at the relationship between the classes of $(\epsilon,\beta)$-smooth indistinguishable distributions and $(\alpha,\beta)$-admissible distributions. 

・Developing efficient computational methods for the multi-dimensional case, especially when $d >> 2$.  
← Can we develop them (even heuristically) based on the distributions for $d=1$ and $d = 2$ cases? (Note that in general, $d$-dimensional product of independent copies of a one-dimensional $(\epsilon,\beta)$-smooth indistinguishable distribution is not smooth indistinguishable.) / It might also be worthwhile to consider relaxing Definitions 7 and 8.

・Improving the smooth indistinguishable concept, for example, by making it possible to change the value of $\epsilon'$ for each block.

・Constructing advanced mechanisms, such as bounded and unbiased mechanisms.

## Note

For details of our methods and discussion, please see our paper entitled "Smooth Indistinguishable Distributions for Differentially Private Mechanisms" (https://doi.org/10.48550/arXiv.2612.31386).

### Contact
Akito Yamamoto

Division of Medical Data Informatics, Human Genome Center,

the Institute of Medical Science, the University of Tokyo

a-ymmt@ims.u-tokyo.ac.jp
