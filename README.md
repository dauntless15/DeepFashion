# DeepFashion

## Problem
  The problem is correctly categorizing clothes not just in a broad way of it is a shirt or a pant, but look more into the details. The model is supposed to predict what clothing category an image is, what gender it is for, and 18 attributes. It is worth doing because it would be really cool to potentially do something similar like this with a clothing catalog for high-end fashion companies like Dior and regular stores that have clothes like H&M.

## Data
  - source: https://drive.google.com/drive/folders/1An2c_ZCkeGmhJg0zUjtZF46vyJgQwIr2
    - I'm not supposed to use this for any commercial purposes.
  - size: I originally started with 43,405 images, 1,508 didn't have a matching shape annotation, so I didn't include them. The image pixels were also different for some, so I made all of them have 224*224 pixels.
  - there were 17 clothing categories and 2 genders:
            - `Tees_Tanks`: 13755
            - `Blouses_Shirts`: 7679
            - `Dresses`: 6811
            - `Sweaters`: 3317
            - `Jackets_Coats`: 1853
            - `Rompers_Jumpsuits`: 1660
            - `Shorts`: 1537
            - `Sweatshirts_Hoodies`: 1505
            - `Cardigans`: 1343
            - `Graphic_Tees`: 1133
            - `Skirts`: 840
            - `Pants`: 735
            - `Shirts_Polos`: 511
            - `Jackets_Vests`: 382
            - `Denim`: 224
            - `Leggings`: 97
            - `Suiting`: 23
    - there are also 12 shape attributes, 3 fabric attributes, and 3 pattern attributes.
    - Shape attributes (12): Sleeve length, Lower clothing length, Socks, Hat, Glasses, Neckwear, Wrist wearing, Ring, Waist accessories, Neckline, Outer clothing/cardigan, and Upper clothing covering navel
    - Fabric attributes (3): Upper fabric, Lower fabric, Outer fabric
    - Pattern attributes (3): Upper pattern, Lower pattern, Outer pattern

## Metric

## Work that influence my approach
  - I looked at this research paper, DeepFashion: Powering Robust Clothes Recognition and Retrieval with Rich Annotations, : https://ieeexplore.ieee.org/document/7780493
    - I was going to just predict the different clothing categories, but this paper showed me that you can get more nuanced with it and also predict attributes as well.
  - I looked this research paper, DINOv2: Learning Robust Visual Features without Supervision: https://arxiv.org/pdf/2304.07193
    - I learned about DINOv2 from this research paper to attempt it for my generalist model 

## Model I built

  - I’m starting with a standard 5*5 conv like in the steering slides
  - I’m starting with 64 for my filter, the conv2d uses 32, but that was for MNIST, so I’m increasing it. If this underfits I will increase it to 128. So that will be 3 color channels from RGB in and 64 channels out.
  - I’m just going from 64 → 117 directly- not changing anything
  - After global avaerage pooling there should be 64 features because there is one number per channel
  - I used the same architecture as the CNN slides in steering lecture. For the block it goes from group norm to ReLU to 3*3 conv to group norm to ReLU to 3*3 conv and a skip.
  - For the stem, I’m taking the 5*5 conv to maxpool 2.
  - For my head, I’m keepig the groupnorm to ReLU to general average pooling to linear. If the baseline overfits I will add a dropout.
  - I’m changing the 1*28*28 input to 3*224*224, 3 for the RGB channels, and 224 for the pixels
  - I changed the number of channels from 32 to 64 since this is bigger.
  - I changed the number of pools of 2 and number of blocks of 3 to 4 pools and 8 blocks because every unit should see every pixel to get the whole image. Each conv looks at a small portion and depth is what helps make the view global. I needed to increase to accomodate from 48*48 pixels to 224*224 pixels.

  - for the heads, cross entropy, softmax I mostly looked at 7.2 lecture slides for reference.
  - I’m making the clothing categories into 1 head. 1 image can have only 1 category, so each of the probabilities of the different categories would be good if they add to 1 to give everything their relevant chance which is why I think softmax would be a good idea. Gender has 2 outputs. And a separate for each of the 18 attributes because an image can have long sleeve and a round neckline, so having them all compete to come under 1 doesnt make sense. Softmax makes postive probabalities that sum to 1, so this gives everything an equal chance without making this compete with each other.
  - One layer would produce 117 outputs because 1 clothing category has 17 values, 2 gender values, and 18 attribute which gives 98 (im not keeping the na) different attribute values. This is split into 20 heads.
  - I’m going with cross enotropy loss for the category, the gender, and the 18 different attributes. I went with cross entropy because it is stable and cheap. Minimizing cross entropy also maximizes the probability of the model being assiged to its true labels. Also 7.2 slides used cross entropy with softmax, so that’s what I’m referencing.
  - total loss = cateogry loss + gender loss + each attribute loss, but this might make the attributes count more than category, but I’m not sure how to fix this.

  - I chose CNN bcause a ResNet reached 93.6% on CIFAR-10 with 50k images, so for my aaround 29k training images that should be good. Plus locality and shift are built in in CNNs.
  - I want to go with Norm → ReLU → conv with a skip connection. I’m also ging with a ReLU between the 2 convolutions because otherwise they would collapse into 1 linear map. a 3*3 after 3*3 would just become a 5*5.
  - I’m going with groupnorm for the normalization because that was in the slides for CNNs.
  - I’m going with 1 padding because wihtout padding the CNN can’t see the edge pixels as well, and for these images where you’re looking at the entired cloth and it’s shape you need to be able to clock everything.
  - I will do a maxPool 2 between stages because it keeps what it finds in the image and blurs out the rest. I’m doing the general average pooling at the last layer because pooling too early could drop my relative position. I would need to do pooling because my images need to be classified regardless of how they transform, so that means it must be invariant. A CNN with a GAP head had a 97.8% accuracy. This was in the steering lecture.
  - for the channels I was considering between 32, 64, and 128. If I got a chance to run my code correctly I would have been able to test it
  - I was thinking of using He initialization since it was used in the slides for the forward in the slides.

## Generalist

  - I went with the DINOv2 vit base because it learns visual things by comparing different views of images without needing labeling. It learns things like shapes, objects, textures, and spatial relationships. For this dataset, this is ideal since there are clothing, shape, and attributes to consider.
  - I went with the LoRA for my adaptation method since that was one of the suggestions in the project scope. And I thought I could do it because it would be less time-consuming than fine-tuning.

I didn't talk about everything because I didn't have the time to write all of it. 






    
