*  New methods
    * RankFeat
    * ASH
    * Watermarking
    * SHE
    * CIDER
    * NPOS

* Fix bugs and improve efficiency for several methods
    * For example, OE
    * Add validation for OpenGAN
    * Fix that some methods used ID/OOD test samples for hyperparameter tuning

* An easy-to-use evaluator

* Reconfigure data splits
    * Val OOD for CIFAR-10/100, and their TIN split to ensure realistic and fair evaluation (Randomly select 20 categories out from TIN test split so that validation OOD does not leak information about test OOD. Previously it is not the case: For example the val OOD of CIFAR-10 contain samples from all 100 categories of CIFAR-100)
    * OE data for CIFAR. Previously all TIN categories which overlap with TIN test OOD. Current: Starting from the 800 remaining categories of ImageNet (apart from TIN-200), filter out categories that relate to CIFAR-10/100 classes based on WordNet (remains 597 categories). This is to ensure that OE data doesn't overlap with any of the test OOD categories. Then construct such OE set by creating TIN-597 similar to how TIN-200 was created.
    * ImageNet data splits

* A leaderboard with more accurate, comprehensive results

