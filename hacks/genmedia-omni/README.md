# Chronicles of 802,701 AD: From Concept to Creation with GenMedia

## Introduction

Welcome to the future of animation! In this workshop, you will take on the role of a member of the creative team for the animated series *Chronicles of 802,701 AD*, a stylized sci-fi reimagining of H.G. Wells's classic *The Time Machine*. Your mission is to create a compelling teaser for a new character joining the show.

![Chronicles of 802,701 AD](./images/chronicles-of-802701-banner.png)

![Challenge Overview](./images/character-creation-overview.png)

This isn't about writing code. It's about mastering the art of the prompt. You will use Google Cloud's generative AI tools within Agent Studio to bring your vision to life. The challenge lies in guiding these models to produce a final teaser that is not just aesthetically pleasing, but also coherent, consistent, and true to the show's world, complete with expressive voice-over, graphic overlays, and a custom soundtrack.

## Learning Objectives

This hack will help you master the following skills:

- Advanced Prompt Engineering
  - Crafting detailed prompts to control style, composition, and character consistency.
- Consistent Generation
  - Creating a believable protagonist and maintaining their appearance across different shots and angles.
- Text-to-Image Generation
  - Composing character reference sheets, storyboard frames, and graphical elements to enhance visual appeal.
- Text-to-Video Generation
  - Directing AI to create dynamic, high-quality video clips from text and image prompts.
- Text-to-Speech Generation
  - Creating an expressive, professional voice-over that brings your teaser to life.
- Text-to-Music Generation
  - Composing a custom soundtrack that matches the mood of the teaser.
- Video Assembly
  - Stitching generated visual and audio assets into a final, polished video.

## Challenges

- Challenge 1: From Idea to Character Narrative
- Challenge 2: The Visual Blueprint
- Challenge 3: From Stills to Motion
- Challenge 4: The Assembly
- Challenge 5: Giving It a Voice
- Challenge 6: The Soundtrack

## Prerequisites

- Basic understanding of generative AI concepts (text-to-image, text-to-video, text-to-speech).
- Access to a Google Cloud project with Agent Studio enabled, including access to Gemini, Nano Banana, Gemini Omni Flash, Gemini TTS, and Lyria models.
- Access to a basic video editing tool (e.g., Google Vids, DaVinci Resolve, Adobe Premiere Pro, CapCut, iMovie, or any online editor).

## Contributors

- Gino Filicetti
- Kishen Gopinath
- Murat Eken

## Challenge 1: From Idea to Character Narrative

### Introduction

Every animated show has compelling characters that contribute meaningfully to the story arc. In this challenge we'll introduce a new character, establish guidelines for their look and personality, and design a backstory for them while making sure everything stays coherent.

#### The Character

Your mission is to introduce **a single new character** to the animated series *Chronicles of 802,701 AD* — someone who unmistakably belongs to either the Overworld **Eloi** or the Underworld **Morlocks**.

**Context:** *Chronicles of 802,701 AD* is an adventurous, stylized sci-fi animated series set in the distant Earth of H.G. Wells's *The Time Machine*, where an ancient equilibrium is beginning to shift between two starkly different worlds that evolved in isolation:

- **The Overworld & the Eloi**: Across the sunlit **Thames Valley**, ruined marble colonnades, blooming fruit orchards, overgrown botanical pavilions, and crystalline arches form an ethereal surface paradise. The **Eloi** are graceful, sun-kissed surface dwellers dressed in flowing woven tunics, sun-bleached ivory and sage linens, botanical gold accents, and living floral or jade ornaments—curious, expressive, and newly awakened to the forgotten history hidden among their sunlit ruins.
- **The Underworld & the Morlocks**: Far beneath the gardens lie the **Great Machine Caverns**, a vast nocturnal abyss of colossal churning brass-and-iron turbines, furnace-amber forge glow, electric-cyan condenser coils, and towering subterranean scaffolding. The **Morlocks** are pale, resourceful subterranean engineers recognizable by their large, expressive light-sensitive eyes, donning rugged workwear, weathered utility harnesses, and salvaged mechanical gear built to tend the ancient engines that sustain the world above.

Linking and haunting both realms are iconic thresholds from the book: **the White Sphinx** (the towering weathered marble monument on the Overworld lawn whose sealed bronze pedestal hides ancient secrets), **the Great Wells** (immense circular shafts plunging straight from the sunlit gardens down into the roaring Morlock machinery below), and **the Palace of Green Porcelain** (a vast, half-ruined ancient museum of forgotten science and glass-cased relics rising on a distant hill).

Within this world, you have wide creative freedom: invent your own unseen corners of the **Thames Valley** or the subterranean machine halls, choose any animation aesthetic you like, and design a protagonist who brings a **clear story arc** and an **unexpected twist** to 802,701 AD — whether they are a defiant Eloi relic-seeker, an inventive Morlock machinist, a secret archivist, or something that turns the established order upside down.

> [!TIP]  
> **Universe Lookbook & Inspiration Pack**: Want a visual spark before you start writing? Explore these **example only** world plates and sample character turnarounds created for *Chronicles of 802,701 AD*. Notice that **each example below was intentionally created in a different animation style**. These are **only examples to get your creative juices flowing**: pick whichever cohesive animation style excites your team, invent your own corners of 802,701 AD, and make your protagonist completely your own!
>
> - **World Plates**:
>   - [The Eloi Overworld — Stylized 3D CG](./images/world-overworld-eloi.png)
>   - [The Morlock Underworld — Stop-Motion Claymation](./images/world-underworld-morlocks.png)
>   - [The Great Wells — Stylized 3D CG](./images/world-great-wells.png)
> - **Sample Character Turnarounds**:
>   - [Typical Eloi — Illustrated Graphic-Novel 2D](./images/turnaround-eloi.png)
>   - [Typical Morlock — 2D Painterly Anime](./images/turnaround-morlock.png)

> [!NOTE]  
> This challenge is all about building our story and character. We're expecting you to craft descriptions, which we'll use in the subsequent challenges to create prompts. Your descriptions should be detailed enough to capture the essence of your story, but keep in mind that we're not designing prompts yet.

### Description

First, create a document (e.g. Google Doc) that's shared with your coach and your whole team, so you can collaborate and keep track of your work.

Then, start by designing the Core Identity for the character, which should include:

- **Character Name:** [Insert Name]
- **Animation Style:** [e.g., stylized 3D CG animation, 2D painterly anime, illustrated graphic-novel 2D, stop-motion claymation]
- **Core Vibe/Keywords:** [e.g., curious and bold, nocturnal and inventive, serene yet fiercely determined]
- **Key Visual Features:** [e.g., braided golden-vine headband and flowing ivory tunic, brass-rimmed nocturnal goggles and patched leather tool harness, carries a glowing relic lantern from the Palace of Green Porcelain]

These characteristics will guide all the visuals we create for the teaser.

Next, create a description of your character. Focus on **one original protagonist**. Your protagonist can be an **Eloi** or a **Morlock** or something completely different, eg: the Time Traveler who journeys to this world from the past and has their own backstory. Make the description detailed enough so that we can achieve consistency from shot to shot in the teaser.

Now, we'll craft an overall narrative with a **clear story arc** (who they are, what drives them, and what changes) that adds a **new twist to the universe of 802,701 AD**—a discovery, secret, ambition, or disruption that reshapes how viewers see the Overworld and Underworld. Bring this to life by creating textual descriptions of **at least three scenes** for a teaser describing what happens in each scene and how the character moves through their world - rooted in either the sunlit Overworld or the subterranean Underworld, even if their story draws them toward **the White Sphinx**, down **the Great Wells**, or out to **the Palace of Green Porcelain**.

And finally, create a title card and stinger (a brief, punchy tagline) for the character that leaves a lasting impression. We'll use that text in our final teaser video.

> [!NOTE]  
> Using Gemini in this challenge is fair game, but if you want to flex your creative muscles and do your own writing, please feel free to.

### Success Criteria

- You have created a core identity for a single new **Eloi** or **Morlock** character with the attributes: Character Name, Animation Style, Core Vibe/Keywords, Key Visual Features.
- You have created a detailed narrative with a clear story arc that introduces a fresh twist to the universe of 802,701 AD.
- You have created a text description/script for at least three scenes that introduce the character into the show.
- You have created a title card and stinger for the character that leaves a lasting impression.
- Your work is stored in a shared document (e.g. Google Doc) that's accessible by your team.

### Learning Resources

- [Introduction to Prompt Design](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/introduction-prompt-design)
- [AI-powered Prompt Writing](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/ai-powered-prompt-writing)

### Tips

- Focus on your story and keep in mind that you have 20-60 seconds to tell that story.
- Don't try to squeeze too many different things in a single scene.
- Using Gemini is fair game, but make sure that you keep its output brief and clear.
- Although Gemini will help with inspiration, it will generate similar (and rather bland) ideas if you enter the challenge description verbatim.

## Challenge 2: The Visual Blueprint

### Introduction

Now that we have our character's core identity and narrative, it's time to create our visuals. This is the storyboard of your teaser, which visually shows the flow of your narrative and your character within it.

### Description

We will now create our character. Using Nano Banana, generate a representative image of your character using your description of them and their core identity.

Once you have your character's image, generate more images that depict the character at different angles (front, side, back, 3/4, etc), ie: a character turn-around.

> [!NOTE]  
> Given the image limit as context when generating videos and images, consider creating a "contact sheet" for the character with all images at the various angles together in one image file. For multi-angle layout inspiration (shown in two different animation styles purely to spark ideas), see the [Typical Eloi Turnaround](./images/turnaround-eloi.png) and [Typical Morlock Turnaround](./images/turnaround-morlock.png).

Next, create images for your storyboard visualizing the scenes crafted in the previous challenge. These storyboard images should contain accurate and consistent depictions of the character when they are shown.

> [!NOTE]  
> These storyboard images will be used in the next challenge and there are multiple ways to reference them. You can use them as start/end frames, or you can use them as Subject reference. If you don't design your storyboard images with that idea or if you don't use them in the next challenge, you will struggle with consistency.

> [!IMPORTANT]  
> The storyboard images must be in 16:9 format because we'll use them as references for the video clips we'll create in the next challenge.

We've already created a storage bucket for you; make sure that all of this work is stored in that bucket, as we'll use these assets when we compose our final video (copying those images into your document and screenshotting will negatively impact the quality of these images).

### Success Criteria

- Multiple consistent images are generated that clearly define the character's appearance from various angles.
- You have generated distinct storyboard images.
- The character's appearance is visibly consistent across all storyboard images.
- The overall aesthetic, mood, and color palette are consistent.
- Your coach approves of the visual consistency of your images.
- The images are stored in the storage bucket that has been provided to you.

### Learning Resources

- [Agent Studio Quickstart](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/quickstart)
- [Nano Banana Prompting Guide](https://developers.googleblog.com/en/how-to-prompt-gemini-2-5-flash-image-generation-for-the-best-results/)

### Tips

- If you're in a squeeze for time, you can parallelize some tasks like image generation, and getting prompts ready for voice-over and the score.
- Keep in mind that some models will have limitations with respect to how many reference images you can include in a prompt and the maximum size. See for example the Technical Specifications for Nano Banana 2.
- There are also limits in the Studio UI; you might want to use the Import from Cloud Storage options instead of uploading your images in your prompt.

## Challenge 3: From Stills to Motion

### Introduction

With your storyboard and character created, it's time to bring your vision to life. This challenge is about converting your static scenes into dynamic video clips.

### Description

Using the Gemini Omni Flash family of models in Agent Studio, generate video clips for each of your storyboard scenes from Challenge 2. Make sure you use your generated images as references in your prompts to guide the model.

> [!IMPORTANT]  
> It's fine to have background sound or noises for some parts of your video, but keep in mind that you'll be generating voice-overs in a later challenge. Also, if you need to have dialog that syncs with lips on the screen, that needs to be done during video creation time.

Once finished, store your favorite clips for each scene in the storage bucket provided to you (ideally in a separate folder).

### Success Criteria

- High-quality video clips for each of the storyboard scenes are generated.
- The total runtime for your video should be 20-60 seconds
- The video aesthetics, mood, and color palette are highly consistent with the corresponding static images.
- The motion depicted is smooth and realistic.
- When viewed in sequence, the clips form a coherent narrative, with logical transitions.
- Your coach approves of the visual consistency of your videos and their fidelity to your storyboard images.
- The videos have been stored in the storage bucket that has been provided to you.

### Learning Resources

- [Generate videos with Gemini Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/overview)
- [Omni Prompting Guide](https://deepmind.google/models/gemini-omni/prompt-guide/)

### Tips

- Similarly to the previous challenge, if you're pressed for time, you can parallelize the video generation for the various scenes.

## Challenge 4: The Assembly

### Introduction

You have all your visual components. Now it's time for post-production. In this challenge, you'll act as the editor, assembling the generated clips into a single character teaser.

### Description

Using a video editor of your preference, stitch together the video clips you created in Challenge 3. The goal is to create a single, cohesive video file that flows logically and tells the intended story.

To close out the teaser, add in the character's name and any other static graphics you created in Challenge 2. Don't forget to add your title card and stinger here as well.

### Success Criteria

- The video is 20-60 seconds long
- The video tells a coherent story, using the shots generated in the previous challenge.
- The final assembled video is free of jarring cuts, ridiculous transitions (no star wipes!), or continuity errors.

### Tips

- [Google Vids](https://vids.google.com) is a great and free service for editing videos.

## Challenge 5: Giving It a Voice

### Introduction

A silent film can be powerful, but a voice-over can deliver a targeted message. In this challenge, we'll generate a set of professional-sounding voice-overs for your teaser.

### Description

First, write a short, compelling script for your teaser. The script should consist of multiple pieces of voice-over audio to be inserted into your teaser in different spots. The script should align with the core identity and narrative that you have defined for the character.

> [!NOTE]  
> Once again, Gemini is fair game to generate the script, but you're also free to use your own writing creativity.

Next, use the **Gemini Flash TTS** model to generate the voice-overs from your script.

Finally, add these audio tracks to the video you assembled in Challenge 4 in the proper places in your video sequence timeline.

### Success Criteria

- A short script is written describing multiple voice-overs needed in the teaser.
- Multiple high-quality voice-overs are generated.
- The voice-overs are successfully added to the video file, with timing that matches the visuals.

### Learning Resources

- [Prompting tips for Gemini Text to Speech](https://docs.cloud.google.com/text-to-speech/docs/gemini-tts#prompting_tips)

## Challenge 6: The Soundtrack

### Introduction

Music is an important layer of emotion in your teaser. To complete your masterpiece, you will use Google's Lyria model to compose a custom piece of background music that complements the visuals and voice-over.

### Description

Using the Lyria Pro model, generate a music track for the entire teaser.

Once you have a track you're happy with, add it as a final audio layer to your video sequence timeline. Make sure to balance the volume so that the music complements the voice-overs without overpowering them.

### Success Criteria

- A music track is generated for the entire length of the teaser.
- The music's mood and style align with the character's core vibe.
- The music is successfully added to the video, creating a final, polished teaser with visuals, voice-over, and a soundtrack.
- You've exported your final video as an MP4 file.

### Tips

- Keep in mind that Gemini itself can be a helping hand here. If you give it your storyboard it can give you a recommendation for a good soundtrack to use.
- The Lyria model is trained from the point of view of a musician and their instrument. You'll get better results if your prompt speaks in the language of instruments.
