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

* An easy-to-use evaluator

* Reconfigure data splits
    * Val OOD for CIFAR-10/100, and their TIN split to ensure realistic and fair evaluation (Randomly select 20 categories out from TIN test split so that validation OOD does not leak information about test OOD. Previously it is not the case: For example the val OOD of CIFAR-10 contain samples from all 100 categories of CIFAR-100)
    * OE data for CIFAR. Previously all TIN categories which overlap with TIN test OOD. Current: Starting from the 800 remaining categories of ImageNet (apart from TIN-200), filter out categories that relate to CIFAR-10/100 classes based on WordNet (remains 597 categories). This is to ensure that OE data doesn't overlap with any of the test OOD categories. Then construct such OE set by creating TIN-597 similar to how TIN-200 was created.
    * ImageNet data splits

* A leaderboard with more accurate, comprehensive results

* New architectures support
    * ViT-B-16, Swin-T
