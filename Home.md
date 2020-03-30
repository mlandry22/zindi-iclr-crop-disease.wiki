FastAI Models
NB | Wt | Final CV | Pub. LB | Priv LB | Train | Notes
--- | --- | --- | ---- | --- | --- | ---
27h | 8 | 0.066757 | **0.26742** | 0.258943 | 0.410 | 45/15 d201 1%cv
27g | 322 | 0.054591 | **0.246061** | 0.247858 | 0.411 | 50/10 d201 1%cv
27f | 2 | 0.027322 | 0.278144 | 0.2852526 | 0.411 | 45/10 d201 1%cv
27e | | 0.146628 | 0.293242 | 0.273711 | 0.443 | 70/1 d161 mix 1%cv
27d | | 0.200732 | 0.31061 | 0.295843 | 0.446 | 65/1 d161 mix
27c | | 0.138391 | 0.296608 | 0.28528 | 0.427 | 55/1 d161 mix
27b | | 0.357577 |  | | 0.451 | 45/1 d161 mix
27a | 3 | 0.201604 | **0.275923** | 0.296126 | 0.434 | 60/1 d161 mix
26i | | 0.23163 | 0.305746 | 0.2974639 | 0.435 | 70/10 d161 mix
26h | | 0.23612 |      | | 0.103 | 60/10 d161 nomix
26g | | 0.446400 | | | 0.534 | 300/10 squeeze
26f | 1 | 0.04062 | 0.27974 | 0.276136 | 0.421 | 1%cv 75/5 res152
26e |  | 0.25333 | 0.28878 | 0.2789881 | 0.411 | 1%cv 65/5 res152
26d | 146 | 0.027806 | **0.26277** | 0.270978 | 0.415 | 1%cv 70/5 res152
26c | 267 | 0.146438 | **0.24963** | 0.2546553 | 0.413 | 1%cv 70/5 res152
26b | | 0.234968 | 0.31309 | 0.285668 | 0.426 | 40/10 dense201
26a | | 0.202986 | 0.30994 | 0.307822 | 0.426 | 40/10 dense201
25f | | 0.285352 |  | | 0.424 | 50/1 resnet 152
25e | | 0.164123 | 0.32283 | 0.298260 | 0.418 | 70/1 resnet 152
25d | | 0.205947 | 0.28502 | 0.288388 | 0.404 | 80/1 resnet 152
25c | | 0.296901 | | | 0.432 | 60/1 resnet 152
25b | | 0.291832 | | | 0.439 | 40/10 resnet 152
25a | | 0.292218 | | | 0.417 | 40/10 dense201
24f | 240 | 0.178137 | **0.25993** | 0.266470 | 0.429 | 40/10 dense201 
24e | | 0.249331 | 0.29926 | 0.288069 | 0.416 | 50/1 dense201
24d | | 0.140066 | 0.32847 | 0.285732 | 0.399 | 10% CV
24b | | 0.262923 | 0.30864 | 0.292896 | 0.401 | 45/1 dense201 5%CV
24a | | 0.081282 | 0.28607 | 0.272488 | 0.401 | 45/1 dense201 5%CV
23k | 6 | 0.250824 | **0.27098** | 0.280149 | 0.389 | 50/1 lr-norm d201
23j | | 0.222122 | 0.30565 | 0.288056 | 0.414 | 80/1 lr5e-4:5e-3 d201
23i | | 0.186790 | 0.31857 | 0.276816 | 0.386 | 80/30 lr5e-4:5e-3 d201
23h | | 0.2423 | 0.29054 | 0.265369 | 0.381 | 80/10 lr5e-4:5e-3 d201
23g | | 0.305471 | | | 0.413 | 40/10 z0.75-1.5 mix d201
23f | 5 | 0.2496 | **0.27308** | 0.251795 | 0.391 | 50/10 mixup dense201
23e | | 0.296604 | | | 0.396 | 50/10 z0.75-1 mix d201
23d | | 0.288661 | 0.29930 | 0.277285 | 0.407 | 40/10 z0.75-1 mix d201

Here are the actual models themselves. densenet201 is much more compact than the resnet152, at about 230MB versus 690MB, zipping to 200MB and 635MB respectively.

![](https://user-images.githubusercontent.com/2976822/77950311-ea97e600-728d-11ea-8e73-da29718d314e.png)

All in all, you can see that those that trained on nearly the full data set (99%, those marked as 1% CV) are fairly reliable. And I'd venture a guess that any straight-up ensembling of a collection of fully-trained densenet201 and resnet152 models would still get fairly close.
The actual weights used are certainly skewed toward the best on the public LB, but the difference between a more even weighting scheme and that produced the final model was actually fairly insignificant. There was only one place different from a model that gave simple 5,4,3,2,1 style weights to my top 8 submissions compared to the final submission that was more drastically favoring the top 4.
And the final performance is clearly improved by the blend: a difference of about 0.02 from the final blend to the best submission.

So, not setting a seed is a big problem (see main README). However, just running the listed 1% models with any seed and balanced weights would likely produce something fairly close: I'd guess still within the top 20.