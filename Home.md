# Fast Gauss Transform
## with application to color distribution modeling. 
Originally published in CVPR 2001 and later in PAMI 2003.

Many vision algorithms depend on the estimation of a probability density function from observations. Kernel density estimation techniques are quite general and powerful methods for this problem, but have a significant disadvantage in that they are computationally intensive. In this research we use of kernel density estimation with the fast Gauss transform (FGT) for problems in vision. The FGT allows the summation of a mixture of M Gaussians at N evaluation points in O(M+N) time as opposed to O(MN) time for a naive evaluation, and can be used to considerably speed up kernel density estimation. We present applications of the technique to problems from image segmentation and tracking, and show that the algorithm allows application of advanced statistical techniques to solve practical vision problems in real time with today's computers.

Paper: [[PDF]](https://www.researchgate.net/profile/Ahmed_Elgammal/publication/220182129_Efficient_Kernel_Density_Estimation_Using_the_Fast_Gauss_Transform_with_Applications_to_Color_Modeling_and_Tracking/links/00b7d51c9af173cd22000000.pdf)

Citation:
Elgammal, A., Duraiswami, R., & Davis, L. S. (2003). Efficient kernel density estimation using the fast gauss transform with applications to color modeling and tracking. IEEE transactions on pattern analysis and machine intelligence, 25(11), 1499-1504.

Bibtex:

@article{elgammal2003efficient,
  title={Efficient kernel density estimation using the fast gauss transform with applications to color modeling and tracking},
  author={Elgammal, Ahmed and Duraiswami, Ramani and Davis, Larry S},
  journal={IEEE transactions on pattern analysis and machine intelligence},
  volume={25},
  number={11},
  pages={1499--1504},
  year={2003},
  publisher={IEEE}
}
