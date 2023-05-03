*  New methods
    * Mahalanobis detector that only uses the penultimate layer's features (named `MDS` or `mds`). In v1 the implemented MDS detector uses feature ensemble (i.e., collects multiple intermediate layers' features) and is now renamed to `MDSEns` or `mds_ensemble`. Empirically we find that `MDS` outperforms `MDSEns`. [Paper](https://papers.nips.cc/paper/2018/hash/abdeb6f575ac5c6676b747bca8d09cc2-Abstract.html)
    * [Relative Mahalanobis](https://arxiv.org/abs/2106.09022) (named `RMDS` or `rmds`).
    * [RotPred](https://papers.nips.cc/paper/2019/hash/a2b15837edac15df90721968986f7f8e-Abstract.html) (NeurIPS'19)
    * Cutout, RandAugment, AugMix, DeepAugment
    * [MixOE](https://openaccess.thecvf.com/content/WACV2023/html/Zhang_Mixture_Outlier_Exposure_Towards_Out-of-Distribution_Detection_in_Fine-Grained_Environments_WACV_2023_paper.html) (WACV'23)
    * [RegMixup](https://openreview.net/forum?id=5j6fWcPccO) (ICLR'23)
    * [RankFeat](https://openreview.net/forum?id=-deKNiSOXLG) (NeurIPS'22)
    * [ASH](https://openreview.net/forum?id=ndYXTEL6cZz) (ICLR'23)
    * [SHE](https://openreview.net/forum?id=KkazG4lgKL) (ICLR'23)
    * [CIDER](https://openreview.net/forum?id=aEFaE0W5pAd) (ICLR'23)
    * [NPOS](https://openreview.net/forum?id=JHklpEZqduQ) (ICLR'23)

* Fixed bugs and improved efficiency for several methods
    * Previous implementation for certain methods (e.g., KLM) used ID/OOD **test** samples for setup or hyperparameter search.
    * Improve efficiency and remove redundancy for several postprocessors.
    * Fix OE training bugs and recover the expected performance.
    * ODIN and G-ODIN's postprocessors used input std (of CIFAR-10) for all datasets.
    * Enable seeding for multiple independent training runs.
    * Add validation for OpenGAN training.
    * Fix the wrong loss of MCD training.
    * Fix several bugs in the whole pipeline.
    * Enable hyperparameter search for ReAct and KNN. The search list is taken from the papers.
    * The "class_labels" in the provided imglist files of MOS ([here](https://github.com/Jingkang50/OpenOOD/issues/120)) are wrong. Also, MOS's code is designed to work with fine-tuning; training from scratch (which was the case in v1 results) won't work desirably. MOS evaluator was also wrong: Val ID data, rather than test ID data was used. 

* An easy-to-use evaluator

* Reconfigure data splits
    * **Val OOD splits.** In v1 the OOD validation samples leak information about OOD test samples. For example, the val OOD samples for CIFAR-10 contain samples from all 100 categories of CIFAR-100. What is more realistic is that the val OOD categories do not overlap with the test OOD distributions. To this end, we randomly select 20 categories from TIN test OOD split to serve as the new val OOD split for CIFAR-10/100. The picked 20 categories are removed from the original TIN test OOD split.
    * **OE data.** In v1 the OE data for CIFAR overlaps with TIN test OOD split: All 10000 training images from TIN which cover all 200 TIN categories are used in OE training. In v1.5, we start from the 800 remaining categories of ImageNet (apart from the 200 categories of TIN) and filter out categories that may relate to CIFAR-10/100 based on WordNet. This results in a dataset with 597 categories, which we use as the new OE dataset for CIFAR experiments.
    * **ImageNet OOD splits.** We first remove MNIST and SVHN from the far-OOD splits as these low-resolution images of numerical digits are too far away from ImageNet in both non-semantic and semantic aspects and do not represent a meaningful test. We also remove ImageNet-O from the near-OOD splits, as it was adversarially constructed by targeting the MSP detector on a ResNet-50 model and is known to cause biased evaluation for other detectors and models (reference). Instead, we add images carefully selected from ImageNet-21K by (A good closed-set classifier is all you need) to near-OOD splits. We also add Places and SUN from the MOS paper which are commonly used to evaluate ImageNet models in the literature. Finally, we reorganize the near-OOD and far-OOD splits based on difficulty. For ImageNet which consists of 1000 diverse visual categories, it's difficult to define "near" or "far". So in this case it's more like "hard-OOD" and "easy-OOD".

* A leaderboard with more accurate, comprehensive results

* New architectures support
    * ViT-B-16, Swin-T
