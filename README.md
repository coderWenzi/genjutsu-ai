# Genjutsu AI: Guide to Recasting Videos With Your Own Characters

[Genjutsu AI](https://genjutsu.video/) recasts a video with new characters, outfits or objects while keeping the original motion, timing and camera work. You upload one source video and one or more reference images; Genjutsu AI regenerates the clip so the new subject performs the original movement.

This repository is a practical guide: how the two modes work, how to pick source clips that recast cleanly, how to write optional instructions, and what the honest limits are.

![Motion Transfer: a dancer's movement is carried over to a new character from a reference portrait](images/motion-transfer.webp)

## Contents

- [Which mode should you use?](#which-mode-should-you-use)
- [How do you make a video with Genjutsu AI?](#how-do-you-make-a-video-with-genjutsu-ai)
- [What makes a good source clip?](#what-makes-a-good-source-clip)
- [What makes a good reference image?](#what-makes-a-good-reference-image)
- [How do you write instructions?](#how-do-you-write-instructions)
- [What are the limits?](#what-are-the-limits)
- [How much does Genjutsu AI cost?](#how-much-does-genjutsu-ai-cost)
- [FAQ](#faq)

## Which mode should you use?

Genjutsu AI has two modes. Use Motion Transfer to rebuild the whole video around the original motion. Use Object Swap to change one target and keep everything else.

| | Motion Transfer | Object Swap |
| --- | --- | --- |
| Best for | A new character or a new look with the same movement | Changing one person, outfit, product or object |
| What changes | People and visuals, rebuilt from your reference images | Only the selected target |
| What stays | Motion, timing and camera movement | Background, motion and camera movement |

**Motion Transfer** works best when the subject is fully visible and the movement is clear, for example a dance, a walk or a short performance.

**Object Swap** is most accurate when the target is large and visible in most frames, for example a person in the center of the shot or a product held up to the camera.

![Object Swap: a mug on a table is replaced with a vase while the rest of the scene stays the same](images/mode-object-swap.webp)

## How do you make a video with Genjutsu AI?

A Genjutsu AI video takes four steps:

1. **Upload your source video.** The source clip sets the motion, timing and camera movement. Clips of 4 to 30 seconds work directly. From a longer video, you choose the part to use, up to 30 seconds.
2. **Add one or more reference images.** The reference images set the new appearance. Genjutsu AI accepts up to 20 images.
3. **Optionally describe the changes.** A short instruction can say which subject to replace or which detail to keep. Simple clips need no instruction.
4. **Generate your video.** Choose 480P, 720P or 1080P and start the generation.

![Workflow: a source video and reference images of a character and outfit become a new clip](images/workflow.webp)

## What makes a good source clip?

The source clip matters more than any setting. A source clip recasts cleanly when:

- **One subject is clearly the focus.** A single performer who stays in frame gives the most reliable result. In a group shot, say in the instruction which person to replace.
- **The full movement is visible.** Hands, feet and face that stay on screen carry over better than movement that leaves the frame.
- **The lighting is steady.** Strong flicker, heavy smoke and strobe effects make the regeneration less stable.
- **The camera moves at a moderate pace.** Pans and slow push-ins work well. Very fast whip pans are harder to follow.
- **The clip is one continuous shot.** Hard cuts inside a clip are harder than a single take.

Tip: trim the source clip to its strongest few seconds. A clean 10-second clip often gives a better result than a 30-second clip with several cuts.

File limits: MP4 or MOV, up to 100 MB.

## What makes a good reference image?

The reference image tells Genjutsu AI what the new subject looks like.

- **Use a clear, well-lit image** in which the face, outfit or object is easy to see.
- **Match the framing to the clip.** For a full-body dance, a full-body reference works better than a close-up portrait.
- **Add more angles for turns.** If the subject turns around in the clip, add a side or back view so the new subject stays consistent.
- **Use separate images for separate parts.** A character image and an outfit image can be combined; say in the instruction which image is which.

## How do you write instructions?

Instructions are optional. Write one only when the source clip or the reference images leave something unclear. Good instructions name the target, say which reference applies to it, and say what must stay the same.

Examples of the kind of instruction that helps:

- "Replace the person on the left with the character in image 1. Keep the person on the right unchanged."
- "Use image 1 for the face and hair and image 2 for the jacket."
- "Keep the guitar the performer is holding."
- "Replace the bottle on the table with the product in image 1. Keep the hand and the background."

Short, concrete instructions work better than long descriptions of style.

## What are the limits?

Genjutsu AI is designed to follow the original performance, but AI video regeneration is not frame-perfect.

- **Fast spins and back views** can drift from the reference look, especially with a single reference image.
- **Multi-shot clips** with hard cuts are less consistent than one continuous shot.
- **Small text and detailed logos** on clothing or products may not reproduce exactly.
- **Small or partly hidden targets** are harder for Object Swap than large, visible ones.

Generate a short test at 480P before rendering a long clip at a higher resolution.

## How much does Genjutsu AI cost?

Genjutsu AI uses one-time credit packs instead of a subscription. Credits never expire, and a video is charged per second.

| Pack | Price | Credits |
| --- | --- | --- |
| Trial | $4.99 | 400 |
| Starter | $14.99 | 1,200 |
| Creator | $29.99 | 3,000 |
| Studio | $59.99 | 7,200 |

The exact credit cost of a video depends on its length and resolution and is shown before you generate. See the [pricing page](https://genjutsu.video/pricing) for current details.

## FAQ

**Does Genjutsu AI need a prompt?**
No. A source video and one reference image are enough for simple clips. Instructions help when there are several subjects or when a detail must stay unchanged.

**How long can the source video be?**
Genjutsu AI uses up to 30 seconds of video. Clips of 4 to 30 seconds work directly; from a longer video, you pick the part to use.

**Which resolutions are available?**
480P, 720P and 1080P.

**Can I use a real person's face?**
Only with that person's permission. Use footage you have the right to edit, and label AI-generated videos where platforms ask you to.

## Links

- Website: [genjutsu.video](https://genjutsu.video/)
- Pricing: [genjutsu.video/pricing](https://genjutsu.video/pricing)
- Support: support@genjutsu.video

The guide text in this repository is licensed under [CC BY 4.0](LICENSE).
