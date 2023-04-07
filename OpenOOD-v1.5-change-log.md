*  New methods
    * MDS (penultimate layer only) and RMDS (relative MDS)
        * The earlier MDS is named MDSEns (MDS with feature Ensemble)
    * RotPred
    * Cutout and RandAugment
    * SIO
    * MixOE
    * RegMixup
    * RankFeat
    * ASH
    * Watermarking
    * SHE
    * CIDER
    * NPOS

* Fix bugs and improve efficiency for several methods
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
