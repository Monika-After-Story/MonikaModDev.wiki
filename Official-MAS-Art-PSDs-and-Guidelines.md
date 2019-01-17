Here is the official PSDs and guidelines for creating Monika art.

TOC:
1. Render Order
2. Hair Sprite Guidelines
3. Clothes Sprite Guidelines
4. ACS Sprite Guidelines
5. PSDs

# Render Order

When we render in-game sprites, we do in a very specific order. We also allow for several spots for accessories (ACS) to be rendered as well. These are marked below with "ACS".

Currently we have a mix of sprites that have split-hair and some that do not. Split-hair sprites allow for additional locations to put ACS as well as easier management and creation of new outfits. Non-split hair sprites don't have all ACS spots. 

**If you have an accessory that needs to be in a spot that is not available in non-split mode, you will need to make a version of that ACS that works in a non-split ACS layer**

## ACS render codes:

* PRE - ACS layer for accessories that should be rendered before everything
* BBH - ACS layer for accessories that should be rendered between back hair/body
* BFH - ACS layer for accessories that should be rendered between body/front hair
* AFH - ACS layer for accessories that should be rendered between front hair/arms
* MID - ACS layer for accessories that should be rendered between arms/face expressions
* PST - ACS layer for accessories that should be rendered after everything

## Split-hair render order
**NOTE:** Both leaning and non-leaning sprites will follow this order.

1. PRE ACS
2. Back hair 
3. BBH ACS
4. Body
5. BFH ACS
6. Front hair
7. AFH ACS
8. Arms
9. MID ACS
10. Facial expressions
11. PST ACS

## Non-split hair render order
**NOTE: AFH ACS are not rendered here.**

1. PRE ACS
2. Body
3. BBH ACS
4. BFH ACS
5. Arms
6. MID ACS
7. Facial expressions
8. PST ACS

# Hair Sprite Guidelines

## Split Hair

All new hair styles **MUST** be split into 2 layers, the back layer and the front layer. Think of the back layer as hair that would be _behind_ the body. Front layer should hair that would appear _on top of_ the body.

Both hair layers should be complete, without cuts for the body/arms. The render order will handle the appearance appropriately.

## Ribbon Concerns

If you are creating a hairstyle that uses the ribbon, **do not change the position of the ribbon.** Since we can different colored ribbons, changing the position of the ribbon would require an entire set of ACS sprites for your ribbon and will subsequently be rejected.

## Submitting New Hair

Ensure the following:
* Resolution is at 2560x1700
* Only day versions are required
* Both leaning and upright versions have been created
* Hair is split (see Split Hair above)
* PSD format or exported PNGs of the appropriate resolution. 

1. Create a new issue on github titled: `Hair - name of your hairstyle`
2. Link your issue to this one by typing #3174  in the body of the issue somewhere.
3. upload or link your PSD/images to the issue.

# Clothes Sprite Guidelines

## Poses

All new outfits should be created for **all** poses. There are currently 6 poses:

1. Steepling (upright body + steepling arms)
2. Crossed (upright body + crossed arms)
3. Rest Left Point Right (upright body + rest left point right arms)
4. Point Right (upright body + point right arms)
5. Leaning (leaning body + leaning (def) arms)
6. Down (upright body + down arms)

Some of these poses use the same arm pieces:

* Poses 1 and 3 have same arms, but different hand positions.
* Poses 4 and 6 share an arm (left arm).

Additionally, some of these poses need to have cuts for the boobs:

* Pose 2 (crossed - both arms)
* Pose 4 (point right - both arms)
* Pose 5 (leaning - right arm)
* Pose 6 (down - both arms)

Because of the difficulty in creating boob cuts for some arms (crossed, leaning right arm), we do not require the boob cuts in your submissions, but including them will make it easer for us to add your outfit.

## Outfits with custom hair

If you are creating an outfit that **must** use a specific hairstyle, you can bake your custom hairstyle into the outfit. **You must have a very good reason for doing this.** We are trying to avoid this since it locks changing hairstyles, limits the available ACS layers, and requires additional code to implement.

## Submitting New Clothes

Ensure the following:
* Resolution is at 2560x1700
* Only day versions are required
* Both leaning and upright versions have been created
* All poses are accounted for (See Poses above)
* PSD format or exported PNGs of the appropriate resolution. 

1. Create a new issue on github titled: `Clothes - name of your outfit`
2. Link your issue to this one by typing #3174  in the body of the issue somewhere.
3. upload or link your PSD/images to the issue.

# ACS Sprite Guidelines

## Render Layers

ACS can be rendered in a specific layer. This means you do not have to add cuts to your ACS for body/arm/hair layers. For a list of the layers, see the ACS Render Codes section in the Render Order section above.

Note that the AFH layer does not get rendered if hair is not split. Currently we only have 2 outfits where that is true. If your accessory must exist in this layer but still appear in a not-split hair style, build another version/set of versions of your ACS that can work with the non-split hair style. We can write custom code to handle these cases.

## Poses

Like clothes, ACS should be created for all poses, unless it is not visible in a pose (like hand jewelry). See the Poses section in the Clothes Guidelines for more info on Poses.

## Ideas

The sprite system is designed to be versatile with its layering rules, so we should be able to handle a variety of ACS. Here are some ideas:
* hairpins/hairclips
* rings
* chokers
* necklackes
* other jewlery
* glasses
* face tattoos
* whatever

## Submitting New ACS

Ensure the following:
* Resolution is at 2560x1700
* Only day versions are required
* Both leaning and upright versions have been created (if applicable)
* All poses are accounted for (if applicable) (See poses above)
* PSD format or exported PNGs of the appropriate resolution. 

1. Create a new issue on github titled: `ACS - name of your accessory`
2. Link your issue to this one by typing #3174  in the body of the issue somewhere.
3. upload or link your PSD/images to the issue.

# PSDs

All PSDS are located here:
[Link to Gdrive](https://drive.google.com/open?id=1HCgszrjH13C3eYNkMa4JJK5n3tGv8v35)

Important things to note:
* Layer order in the PSDs are the same as render order and is reflective of what actually happens in-game. Please ensure that you test your art in the correct layer level.
* Everything is at double the in-game resolution (2560x1700). Please create your art in that resolution.
* The Twilight Filter is our "night" filter. It **does** change the color of things, but if you are working with a color that gets filtered out, then we can render the night version without the color part (Twilight Color) of the filter.

## Base Monika

### Upright
File `uprightbase.psd`

Ideal for:
* Creating new outfits
* Creating new accessories
* Creating new hairstyles

Contains:
* Twilight Filter
* Sample Expression
* Base Monika body sprite
* Base Monika arm sprites
* Split Hair sprites
* Table sprite

### Leaning
File `leaningbase.psd`

Ideal for:
* Creating new outfits
* Creating new accessories
* Creating new hairstyles

Contains:
* Twilight Filter
* Sample Leaning Expression
* Base Monika leaning body sprite
* Base Monika leaning arm sprites
* Split Hair leaning sprites
* Table sprite

## Colored Ribbons
**NOTE: Not available yet...**

## Expressions
**NOTE: Not available yet...**