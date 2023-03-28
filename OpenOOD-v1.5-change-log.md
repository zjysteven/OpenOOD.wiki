*  New methods
    * RankFeat
    * ASH
    * Watermarking
    * SHE
    * CIDER
    * NPOS

* Fix bugs and improve efficiency for several methods
    * For example, OE

* An easy-to-use evaluator

* Reconfigure data splits
    * Val OOD for CIFAR-10/100, and their TIN split to ensure realistic and fair evaluation (Randomly select 20 categories out from TIN test split so that validation OOD does not leak information about test OOD. Previously it is not the case: For example the val OOD of CIFAR-10 contain samples from all 100 categories of CIFAR-100)
    * ImageNet data splits

* A leaderboard with more accurate, comprehensive results

