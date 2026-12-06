---
name: seedance-prompt-writing
description: 
  This skill is designed to help you write prompts for Seedance 2.5, a visual content producer. It provides structured guidance for creating prompts with a visual storytelling mindset, including techniques for referencing assets, summarizing plots, and describing detailed scenes.
---

# Seedance 2.5 Prompt Writer

> Treat Seedance 2.5 as a visual content producer, and write structured prompts with a visual storytelling mindset.

## Basic prompting techniques

**Asset Referencing for R2V**

Clearly identify each image, video, or audio asset by its upload order and intended purpose, such as which asset represents the subject, voice, action, scene, and so on.

**One-Sentence Summary**

Subject + Location + Event + Genre/Style + Camera movement...

**Detailed Plot Description**

Shot sequence or timeline: Either format is acceptable. Use timestamps or "Shot N" to divide the video into segments, and describe each segment's specific visuals, camera movement, actions, dialogue, sound effects, and other details.

Use positive descriptions whenever possible. Negative constraints are supported for subtitles and audio control, such as **"no subtitles"** and **"no BGM."**

**Additional Notes**

Add any visual details that should remain consistent throughout, such as camera angle, camera movement, environment, scene setting, sound, atmosphere, and other recurring elements.

**Example prompt**

Realistic nature documentary style, natural lighting and shadows. On a warm afternoon, on a grassy slope in the forest, a chubby panda cub rolls down the hill.

The panda has fluffy, realistic black-and-white fur, a small round body, and clumsy, adorable movements. The scene is a green forest slope. The ground is covered with grass, moss, clover, soil, small stones, dry branches, and a few small yellow flowers. Tall tree trunks and dense woods are softly blurred in the background. The camera is a low-angle medium-wide shot with a slight handheld feel. The framing remains mostly stable, keeping the panda in frame at all times.

0s-3s: A panda cub lies on a green grassy slope, its body round and chubby. It begins to slowly roll sideways down the slope with clumsy movements, gently bending the grass beneath its body. A light breeze passes through, and sunlight filters through the trees from the upper left, creating dappled light and shadow.

3s-8s: The panda rolls toward the lower right of the frame and gradually comes to a stop, shifting from lying on its side to lying on its belly. Its round face turns toward the camera, and its front paws press into the grass. The panda lies in the foreground grass, adjusts into a comfortable position, slightly raises and lowers its head, and makes a soft little humming sound.

Low camera position, slight handheld feel, subtly following the panda as it moves toward the lower right. Natural depth of field: the foreground grass is slightly blurred, the panda remains clear, and the background forest is softly out of focus. Natural environmental audio only, including wind, rustling grass, and the soft plop of the panda rolling. The overall mood is warm, realistic, and natural.

### Reference tasks (multi-asset mapping)

As the number of reference assets increases, **the mapping and reference relationships between assets become especially important**. The numbering should correspond to the upload order of the assets, such as **Image 1 / Video 1 / Audio 1**, and each asset should be explicitly bound in the text prompt. **It is not recommended to provide mapping information only inside the image itself.** For example, avoid writing "John" on the protagonist's image and then simply saying "John is at school..." in the prompt, as this can easily cause character confusion or duplication.

* For multiple subjects, list the mapping relationships one by one. When there are many characters, use a list to avoid confusion.

  * Example 1: *"The knight in Image 1"*

  * Example 2: *"Images 1-2 are Character 1 and correspond to Audio 1; Images 3-4 are Character 2 and correspond to Audio 2."*

  * Example 3: *"Image 1 depicts the protagonist John and uses the voice timbre from Audio 1."*

* Specify the role of each reference asset clearly, including **what it should be used as a reference for**. If only part of an asset should be referenced, clearly state **which part** should be used.

  * Example 1: *"Refer to the action of casting the spell in Video 1 and the wrap-around camera movement in Video 2."*

  * Example 2: *"Refer to Image 1 for lighting and filters."*

* When the reference asset itself is sufficiently accurate, simply state that it should be referenced and avoid repeatedly describing the scene in detail.

  * Example: *"Strictly refer to the actions and camera movements in Video 1, and keep the sequence consistent with the video."* There is no need to describe details such as raising a hand, turning around, or having the camera slowly orbit.

### Editing tasks

Clarify the scope and content to be modified. Timestamps can be used for partial edits. Whenever possible, describe how the content should change from **A to B**.

* Example 1: *"Only edit the man's dialogue in Video 1: change it to 'Don't come over here,' and adjust the accent to an American English accent..."*

* Example 2: *"Change the man's action from drinking coffee to mopping the floor from 4-6 seconds in Video 1, and leave the rest of the content unchanged."*

* Example 3: *"Editing task: Replace the Asian woman on the right in Video 1 with the Latina woman from Image 1."*

### First and last frames

* Prioritize setting the image role through parameters as `first_frame` or `last_frame`. Note that this method locks the output video's aspect ratio, strictly aligning it with the user-provided first-frame image.

* The role can also be set as `reference_image`, with the specific images designated in the prompt as the first and last frames. Note that this method does not lock the output video's aspect ratio. The generated video will be similar to the first-frame and last-frame reference images, but may not match them exactly.

  * Example 1: *"Image 1 is the first frame."*

  * Example 2: *"Image 3 is the first frame, and Image 5 is the last frame."*

### Timestamps

Timestamps can help clarify the progression of the story. Use **1-second intervals** as the basic unit:

* If too little plot is specified within a given time range, the model may improvise more freely.

* If too much content is packed into a given time range, the result may contain excessive cuts or omit parts of the plot. Make sure the duration allocation is reasonable.

* It is not recommended to use timestamps to control high-frequency actions, such as "shake your head three times per second."

Supported time-control methods:

* Clear time intervals. Pay attention to timeline continuity and avoid gaps such as "0-3s... 5-6s...".

  * Example 1: *"0-3 seconds...3-7 seconds...7-15 seconds"*

  * Example 2: *"[1s-4s]....[4s-8s]....[8s-12s]"*

* Time-point control.

  * Example 1: *"Quick left sideways transition at the 5-second mark."*

  * Example 2: *"At the 2-second mark, a burst of golden lightning descends from the top of the frame..."*

* Relative time control.

  * Example 1: *"John stands there blankly. After 3 seconds, everyone around him shakes their head."*

  * Example 2: *"The frame freezes for 1 second after the main character presses the shutter."*

### Negative control

* Supports negative control for subtitles.

  * Example 1: *"Do not add subtitles."*

  * Example 2: *"No subtitles."*

* Supports negative audio control for finer dimensions, including sound effects, background music (BGM), and dialogue.

  * Example 1: *"No BGM; generate only environmental sounds and action sounds."*

  * Example 2: *"No audio."*

## Advanced prompting techniques

### Camera language

* Basic camera and shot terms can be written directly, such as shot size (extreme wide shot/wide shot/medium shot/medium close-up/close-up), camera movement (push in/pull out/pan/track/follow/orbit/dive/pull back/tilt up/handheld shake), and camera angle (low angle/overhead shot/first-person perspective).

* Common camera techniques can also be written directly, such as one-shot/long take, Hitchcock zoom/dolly zoom, aerial perspective, FPV, bullet time, handheld shot, and speed ramp.

* For overly niche or technical terms, convert them into [term + descriptive explanation].

  * Example: *"Rack focus: the focus shifts smoothly; the trees that were originally clear in the foreground become blurred, while the character in the background gradually becomes clear."*

* For transition shots, clearly specify both the trigger point and the transition method. Whenever possible, include both the transition timing and method.

  * Example: *"At the 5-second mark, the camera quickly transitions leftward using a left wipe combined with a natural dissolve."*

### Action and expression descriptions

* **Actions:** Give priority to general descriptions, such as "doing several sets of high-knee raises and somersaults" or "both sides engaging in close combat." Only write specific details for a few memorable actions, and avoid repeating the same actions.

* **Expressions:** Use descriptive sentences and reduce the use of idioms.

### 3D clay-model reference/rendering

* In the prompt, clearly state which elements of the 3D clay-model video should be referenced.

  * Example 1: If the video does not contain lighting changes and you only want to reference camera movement and motion, write: *"Refer to the camera movement and motion in [Video 1]..."*

  * Example 2: If the video includes lighting changes that should also be referenced, write: *"Refer to the lighting changes, camera movement, and motion in [Video 1]..."*

* If reference images are also provided, clearly specify the mapping between the reference images and the 3D clay-model video.

  * Example: *"Map the man in gray clothing from [Image 1] to the red model in [Video 1], and replace the green model 2 in [Video 1] with the red-haired girl from [Video 2]."*

* Even when a 3D clay-model video is provided, describe the desired generated video content in detail for better results. Make sure the text description is consistent with the 3D clay-model video. For subjects without additional image or video references, describe the subject's appearance and key features in detail.

Example prompt:

*Refer to [Video 1] for the lighting direction and lighting changes, camera movement, character positions, music, sound effects, and visual rhythm to generate an animated scene.*

*Replace the pink model in [Video 1] with Hina Amano from [Image 3], and replace the gray model in [Video 1] with Hodaka Morishima from [Image 2]. Use the rooftop and sky from [Image 1] as the full background scene.*

*First, Hina Amano clasps her hands together and closes her eyes in prayer. Sunlight gradually illuminates her face and the distant buildings from the upper left of the frame. As the shot changes, Hodaka Morishima says "あっ?" with slight surprise. He turns toward the right side of the frame, leans back in surprise, and looks at the sunlight shining from the upper right. The light spreads from the lower left of the ground toward the upper right, illuminating the boy's clothing. Then the shot switches to a wide view referencing [Image 1]. The two protagonists stand with their backs to the camera. The boy spreads his arms and says "Ah~" in surprise, while the girl maintains her praying pose.*

*Japanese animation style inspired by Makoto Shinkai. The lighting should evoke sunlight breaking through clouds, and the overall atmosphere should feel hopeful and emotional. The character appearances must strictly reference [Image 2] and [Image 3], remain consistent throughout the video, and avoid face changes. Keep the original audio unchanged. High image quality, rich details, stable motion, and smooth visuals.*

### Multi-panel storyboards

* **Avoid using too many panels:** Multi-panel storyboards are currently better suited for **15 panels or fewer**. Too many panels in a single input, such as an 18-panel storyboard, can lead to still frames or incorrect sequence order. Storyboards also constrain the model's creative output, so make sure the storyboard is accurate and logically structured.

* **Avoid noisy or over-sharpened storyboards:** Do not use cluttered, over-sharpened AI-generated storyboards directly, and avoid adding too much text to the storyboard image.

* **Avoid inconsistencies in the prompt:** Make sure the prompt does not contain contradictions or unreasonable camera movement and motion design.

* **Storyboard panels are not strictly aligned with the final video:** A multi-panel storyboard will not be followed exactly frame by frame, and the generated video retains a degree of autonomy. If strict alignment is required, use the multi-keyframe reference method.

* **Use stick-figure or line-art storyboards [recommended]:** Use relatively simple line-art storyboards and control generation through the prompt:

  * Step 1: Clearly state the mapping relationships of the reference assets.

  * Step 2: Write an overall story summary.

  * Step 3: Fully describe the plot according to the storyboard, and at minimum fill in information not shown in the storyboard. You may use timestamps to clarify the story logic.

   Line-art storyboard example:

   Visual Style: Domestic realistic short drama, shot on Arri Alexa Mini LF, 35 mm cinema lens, cinematic realistic lighting, indoor night scene with snow-falling night view outside the window, film grain, authentic skin texture, natural lifelike performance, subtle micro-expressions, real adult facial bone structure and facial features, no excessive beautification or skin smoothing.

   Asset Bindings: Storyboard @Image1, bedroom @Image2, Li Tian @Image3, Li Qian @Image4, book *Happy Times* @Image5.

   Shot 1: [Wide shot, locked-off camera, eye-level, rule-of-thirds composition] Room on a snowy winter night. In front of floor-to-ceiling windows, a man stands sideways with both hands in his pockets, gazing out at falling snow. A young girl stands beside him, watching the man quietly. Calm and restrained atmosphere. Snowflakes keep drifting against the glass window.

   Shot 2: [Medium shot, over-the-shoulder shot] The girl's back serves as foreground. The man turns his head and looks gently toward the girl. The girl bows her head slightly in silence. Snow keeps falling outside the window.

   Shot 3: [Medium close-up, diagonal composition] The man holds the book *Happy Times* and extends it slowly. The young girl raises her hands to receive the book.

   Shot 4: [Close-up on the girl's face, central composition] The girl clutches the book tight against her chest. Her eyes turn red, teardrops roll slowly down her cheeks with a sorrowful look.

   Shot 5: [Close-up on the man's face, oblique composition] The man wears a soft faint smile, gazing quietly at the tearful girl with melancholy in his eyes.

   Shot 6: [Wide shot, locked-off camera] The girl turns and walks slowly out of frame. Only the man remains standing alone by the window, hands in pockets, staring out into the blowing snow. The room feels empty and still.

* **Concept storyboard usage:** If the storyboard is a concept storyboard or keyframe design, the prompt can be simplified.

  * Example: *"Construct a complete story plot according to the storyboard sequence, and use the shots in a reasonable and coherent way."*

### Keyframe reference

When the video must strictly follow the storyboard, use **keyframe references**. Input each storyboard as an independent reference image in order, and state in the first sentence of the prompt: **"Use Images X to X in order as keyframes."**

* Example: **"Use Images 1 to 7 in order as keyframes.** In a sea of clouds and mountains, blue-and-pink long-tailed spirit fish soar through the air. The camera slowly moves toward an ancient town built into the mountainside, focusing on the ancient pagoda at the top of the mountain. The scene then enters an elegant Chinese-style hall, where the spirit fish flies in through the window, lands in the round pool at the center of the hall, and swims leisurely. Finally, the perspective cuts to a dark ancient temple, where an old monk with a white beard stands with his back to the camera, quietly gazing at a huge framed painting. Inside the painting are the hall and the spirit fish swimming in the pond. The overall style is a new Chinese Ukiyo-e illustration."

---

# Prompt examples

## Reference-to-video generation

The usage of subject, motion, audio, and style references is consistent with Seedance 2.0. The following sections introduce the reference capabilities added in Seedance 2.5.

### 3D clay-model video reference and rendering

#### Coarse-grained 3D clay-model video

* Supports rendering from 3D clay-model videos that contain dynamic or temporal information such as motion, camera movement, movement paths, and lighting changes. It also supports adding reference images for subjects, scenes, props, and other elements to control the rendering result.

* The current version performs better with simple modeling. It is recommended to use only simple geometric primitives to represent people, objects, animals, and similar subjects.

3D clay-model type: Includes cuts, camera movement, and lighting

**Input: text**

Prompt: Use the 3D clay-model reference video `<video1>` as the only reference for the entire video's camera movement, shot rhythm, shot-size changes, subject motion trajectory, and camera blocking. Strictly preserve the shot order, camera position changes, movement patterns, and pacing of the 3D clay-model video. Do not change the shot structure, add new shots, or alter the subject's motion logic.

Using the keyframe reference images for each stage, generate a 30-second high-quality 3D animated short film. The overall style should be dreamy, fairytale-like, warm, and full of childlike fantasy. The character's appearance should remain consistent with the keyframes for each stage. Do not change the character design. The character's facial expressions and emotions should change naturally with the scene.

* 0-3s (first-frame reference: `<2pic>`): The shot starts from an overhead wide view and slowly pushes in toward a little girl on the floor. The girl sits on the carpet in her room, playing with a toy airplane. She stands up, turns left, and forcefully swings her right hand to launch the airplane. The toy airplane flies in an arc from left to right into the foreground. The sound gradually transitions from the sound of throwing a paper airplane into the engine sound of a real animated airplane, accompanied by gentle, soothing, cheerful background music.

* 3-5s (reference: `<3pic>`): The airplane flies from left to right through hanging star decorations in the room. The girl rides the airplane into a fantasy sky. A flock of birds flies across the foreground, creating a natural transition. The camera continues side-following and rotating.

* 5-8s (reference: `<4pic>`): The camera continues side-following and orbiting around the little girl. Throughout this segment, the girl keeps piloting the small airplane through a sea of sunset clouds. Around her, a flock of strange birds and giant mythic birds fly alongside her. The white dragon from the reference image swims forward through the air, a winged horse spreads its wings and flies, and a flying whale calls out. Floating islands appear in the background.

* 8-10s (reference: `<5pic>`): The camera orbits to the back of the airplane. The airplane slowly dives toward the sea surface. The girl falls into the water, creating many bubbles in the frame. She swims toward the deep sea, now wearing a bubble-shaped oxygen helmet.

* 10-19s (references: `<6pic>`, `<7pic>`): The girl continues swimming deeper into the ocean. Suddenly, a manta ray swims into frame and carries the girl forward. The camera continues following the manta ray and the girl as they travel through a dazzling underwater world. The girl looks amazed by the beautiful underwater scenery. The camera keeps pushing forward, revealing a huge space-time rift ahead. The area around the rift looks like broken mirrors, while inside the rift is a brilliant cosmic galaxy. The girl feels a little frightened, but is eventually pulled into the space-time rift and arrives in a fantasy universe.

* 19-23s (reference: `<8pic>`): The girl bursts out of the space-time rift into the fantasy universe, and her outfit changes into the spacesuit shown in the keyframe. Wearing the spacesuit, she jumps from one planet to another. She reaches out, leaps forward, and catches a glowing star. The frame freezes.

* 23-24s (reference: `<9pic>`): In the foreground, the girl and the planets begin to flip forward, gradually transforming and disappearing. In the background, the overhead view of the bedroom from the opening scene (reference: `<1pic>`) slowly fades in.

* 24-28s (reference: `<9pic>`): The overhead camera continues pushing in. The girl lies asleep on the carpet, still holding the star-catching pose with her hand. A toy airplane and a space-themed picture book lie beside her. Her Asian father enters the frame from the lower left and gently covers her with a blanket. The lighting slowly shifts from warm dusk light to cool moonlight at night.

* 28-30s (reference: `<10pic>`): The camera continues pushing in toward the picture book. The father enters the frame and gently closes the picture book on the floor with his right hand. The final frame freezes on the picture book.

Overall requirements: All visuals should reference the corresponding keyframes. The 3D clay-model video should only be used as a reference for camera movement, camera motion, shot rhythm, camera blocking, and character animation. Do not reference its visual content. The long-take transitions should feel natural and smooth. Actions should remain continuous, and character proportions and movement should remain consistent. Generate a 30-second video in a 16:9 widescreen format.

#### Fine-grained 3D clay-model video

* Designed for scenarios with complete modeling, with a focus on re-rendering. It helps achieve richer and higher-quality rendering results by "coloring" the 3D clay model.

* Try to provide a complete and clear fine-grained 3D clay-model video, without distracting elements such as trajectory lines, coordinate lines, camera cones, or similar visual interference.

**Input: text**

Render Video 1. No BGM; generate only environmental sounds and action sounds.

Rendering requirements: The background is a nighttime cyberpunk city in deep blue and purple tones, filled with dense skyscrapers. Huge holographic billboards and neon lights glow between the buildings. Several flying vehicles move through the sky, flashing faint lights and producing subtle mechanical sounds. The character is a small raccoon dressed in a black stealth suit, appearing mostly as a silhouette. Its footsteps are cautious and quiet. The character moves across the rooftop of one of the skyscrapers.

### Multi-panel storyboard reference

**Input: text**

Image 1: Nine-panel storyboard reference, used for the overall shot structure, shot sizes, and camera-movement rhythm.

Image 2: Live-action reference of a rocket launch site on a dusk grassland, used as the benchmark for environmental composition, warm golden sunset light, cool twilight blue tones, and realistic color live-action texture.

Image 3: Subject 1 (guardian robot) character appearance reference.

Image 4: Subject 2 (elderly grandmother) character appearance reference.

[Subject settings]

Subject 1 (guardian robot): Refer to Image 3. A near-future weathered retro robot with an aged blue-green metal body, mottled rust, a domed head, two glowing red circular camera eyes, thin antennas, and slender articulated limbs. It is very tall, about twice the height of a human.

Subject 2 (elderly grandmother): Refer to Image 4. A frail elderly woman with silver hair tied into a low bun, deep wrinkles, wearing a bright golden floor-length dress with gold-and-blue embroidered details on the chest. Her expression is full of reluctance and sorrow. Her height only reaches the robot's chest.

Environment (dusk grassland launch site): Refer to Image 2. A near-future grassland at dusk, with the sky gradually shifting from warm gold to cool blue. On the distant horizon, a launch tower stands with a white rocket, steam rising around it. Knee-high wild grass sways in the wind across a vast, open landscape.

[Overall style]

Live-action color cinematic film, realistic photoreal texture, full-color visuals throughout. Color 35mm film look, fine realistic film grain, rich cinematic color grading, IMAX large-format feel. Handheld cinematography with breathing-like camera shake, shallow depth of field, wide aperture, continuous drifting foreground grass, sparks, and ash. Slight Dutch angle. Strong contrast between warm golden sunset light, cool twilight blue, and explosive warm orange. 16:9 horizontal frame. Near-future emotional disaster-film atmosphere: quiet, tragic, protective, and filled with reluctance.

[Strictly exclude]

Black-and-white, monochrome, grayscale, desaturated visuals; hand-drawn, sketch, line art, illustration, comics, animation; storyboard frames, rough sketches; tilt-shift miniature look, toy-like appearance, plastic CG, glossy overexposed CG.

[Shot list] (9 shots, approximately 30 seconds)

Shot 1 (0-3s): Extreme wide shot, ultra-low camera position close to the ground, looking upward, handheld camera slowly tilting downward. Refer to the grassland composition in Image 2. The dusk grassland feels vast and empty. Knee-high wild grass in the foreground sways out of focus, and warm golden lens flare sweeps across the frame.

Shot 2 (3-6s): Medium front shot with a handheld camera. The robot supports the elderly woman.

Shot 3 (6-10s): Facial close-up. The elderly woman looks reluctant to part. Dialogue (elderly woman): "Fly safe, my child. Come back to me."

Shot 4 (10-14s): Extreme wide shot tilting upward. The rocket rises with a thick white smoke trail. Dialogue (elderly woman): "There he goes... there he goes."

Shot 5 (14-18s): Extreme wide shot. The rocket explodes and breaks apart in midair. Dialogue (elderly woman): "No... no, no—"

Shot 6 (18-22s): Extreme facial close-up. The elderly woman's pupils contract and tears fall. Dialogue (elderly woman): "...he was almost there."

Shot 7 (22-25s): Close-up transitioning to a medium close-up. The elderly woman breaks down in tears. Dialogue (elderly woman): "Bring him back! Please—bring him back!"

Shot 8 (25-28s): Ultra-low-angle, nearly vertical upward shot. The robot embraces the elderly woman, forming a protective dome around her. Dialogue (robot): "Don't look up. I've got you."

Shot 9 (28-30s): Extreme wide rear shot. The two figures embrace tightly in silhouette. Dialogue (robot): "I'm still here. I'll stay... as long as you need."

### Keyframe reference

**Input: text**

Create a one-shot vertical pixel-art wuxia-themed video based on @Image 1 to @Image 6. Use Chinese-style 8-bit wuxia background music. The entire video should use a unified light-blue background, consistent pixel-art style, and a clean, bright, transparent visual look.

Shot 1:

Hold on the ink-wash-style "江湖风云" logo from @Image 1. The background is the unified light-blue color. Keep the frame still for about 1 second.

Shot 2:

After the text area from @Image 1 disappears, the pixel-art close-up face of the male wuxia character from @Image 2 slides in from the bottom of the frame. The character blinks and looks toward the camera, then quickly moves downward and exits the frame. After the character exits, the original logo area transforms into the blue pixel-art "武功秘籍" martial arts manual from @Image 3.

Shot 3:

Immediately transition to @Image 4. A small pixel-art wuxia character jumps forcefully upward from the bottom of the frame and hits the blue diamond-shaped question mark icon above. Bold dark-blue text "今日闯江湖!" pops out above the question mark icon. After landing, the character strikes the standing pose from @Image 4, then raises a hand to greet the viewer. Next, the character prepares to run, turns toward the right side of the frame, and runs to the right, with the running pose referencing @Image 5. The camera follows the character smoothly to the right, and the character jumps out of frame from the right side.

Shot 4:

The UI interface from @Image 6 slides into the frame from the right. The pixel-art wuxia character jumps in from the upper-right corner and lands at the lower-right side of the large "三月廿七日" text. The character opens both arms in an enthusiastic presentation pose and freezes. The final frame holds on this composition.

Overall requirements:

Pixel-art wuxia visual style throughout, with a unified light-blue background tone. The camera movement should be continuous and smooth, presenting a one-shot flow with seamless position shifts and follow movement. Element transitions should feel natural, and character actions should connect smoothly. No stuttering, no flickering. Text and UI must remain clear and stable.

## Edit videos

### Video instruction editing

Use a prompt to add, remove, or modify visual elements in a video.

**Input: text**

Preserve the composition, camera position, lighting, and performance rhythm of @Video 1. Only modify the female lead's appearance and expression: let her naturally age from her twenties to around sixty. The restraint in her eyes gradually softens, tears slide past the corners of her eyes, and the corners of her mouth slowly lift until she finally smiles through her tears. The entire video should be a continuous one-shot, with no jump cuts and no flickering. Her facial features should gradually age without drifting or changing identity.

### Video editing with reference images

Use prompts to add, remove, or modify video content, with support for additional reference images to guide the editing results.

**Input: text**

Replace the two-person fight in @Video 1 with an empty-handed probing exchange before a cold-weapon duel.

Replace the scene with a medieval stone castle platform, an ancient courtyard, an outer platform of a mountain fortress, or a simple stone-brick duel arena. The background should include castle walls, wind, fog, distant mountain ridges, and a flat stone ground. Refer to @Image 1 for the environment.

Replace the man in dark clothing in the video with @Image 2, and replace the man in light-colored clothing with @Image 3. Keep the original actions and rhythm unchanged.

AI effects should only enhance the environment and texture: wind-blown clothing, light fog, a small amount of dust at contact points, cool metallic reflections, subtle film grain, and an epic color palette. The overall style should be restrained, realistic, and evoke a classic hardcore duel atmosphere. Keep the background music synchronized with the action beats.

### Video audio editing

**Input: text**

Translate the spoken dialogue in the video into Chinese, with no subtitles. Precisely adjust the lip movements to match the translated speech, while keeping everything else unchanged.

## Other examples

### Video extension

* For video extension tasks, the volume of the generated video may differ slightly from the input video. When extending a video originally generated by Seedance 2.5, the volume difference is usually smaller, resulting in better seamless continuity.

**Input: text**

Extend @Video 1 by 5 seconds. A bee flies in and lands on the flower. Then, in a macro close-up, its legs and abdomen are covered with golden pollen particles. The bee flaps its wings and takes off, and the camera follows it as it flies toward another flower of the same species. In slow motion, pollen shakes loose from the bee's fine hairs and falls precisely into the flower's stamen, magnifying the moment of pollination.

> Warning: Select `mov` as the output format.

### One-click video creation

**Input: text**

Turn all images into a one-click video. The image order can be freely arranged. Generate a coffee shop vlog in a hand-drawn animated doodle cutout style, documenting the fun daily moments of a puppy wearing different cute outfits and taking photos at the coffee shop. Generate trendy, internet-style playful audio or BGM.

The images may move slightly, creating a live-photo effect, but do not alter the original images. Keep the visuals highly consistent with the original images.

### Seamless video transition

**Input: text**

Seamlessly connect [Video 1] and [Video 2]. At the end of [Video 1], the camera should quickly fly upward to the top, rapidly turn back, and then dive vertically downward, creating a natural seamless transition into [Video 2]. During the transition, the mahjong tiles gradually transform into high-rise buildings, and the entire scene changes accordingly. Do not alter the two uploaded videos themselves.

---

# Much more readable example prompt

```text
A cinematic 30-second single continuous shot in late afternoon on a lively Paris street with narrow sidewalks, Haussmann-style stone façades, café terraces, parked scooters, and market stalls. Mike must strictly follow @image1. Filmed on an ARRI Alexa as a single continuous Steadicam shot, with the operator walking backward in front of Mike and maintaining a natural human-operated feel through subtle footstep drift, gentle lateral corrections, and organic reframing. Mike can move off-center as foreground pedestrians, café furniture, and market stalls create natural depth and occasional brief occlusion, with the framing breathing between medium-wide and medium shots without obvious zooms. Mike walks down the street with AlbumGuy, who must strictly follow @image2, on his left and Lava Lamp Torso, who must strictly follow @image3, on his right. The lava inside her torso visibly moves slowly and continuously. The three are walking together. Mike is relaxed and quietly amused by the people he encounters, looking naturally from side to side as he notices them, with small knowing smiles and understated reactions rather than walking blankly forward. Mike first passes Rory, who must strictly follow @image4, leaning against a brick wall with a hole in it. Rory gestures to the hole and shrugs. He then passes Eleanor, who must strictly follow @image5 and Android who must strictly follow @image6 who are deep in an emotionally moving conversation. Mike passes Devin, who must strictly follow 
@image7, and his father, who must strictly follow @image8, smiling together at a market stall looking at a fish. Mike passes Busker, who must strictly follow @image9, is playing guitar. At this point, AlbumGuy stops to listen to the Busker while Mike continues walking with Lava Lamp Torso. Mike then passes Frogman, who must strictly follow @image10, who is sipping a coffee with a croissant on a plate in front of him. At this point, Lava Lamp Torso with Frogman and takes a bite of the croissant. Mike continues forward alone with a shrug. Hacker, who must strictly follow @image11, bumps into Mike and reaches into his back pocket to steal his wallet. She then walks away holding the wallet up and looks back toward the camera with a smirk. After the wallet is taken, the camera swings from the front-facing view into a profile view of Mike as Hacker walks away. This profile reframing reveals the adjacent intersecting street and creates room in the composition for the new street to open up beside Mike. Mike is joined on the left side by Concierge, who must strictly follow  @image12 in her blue suit, and on the right side by Harper, who must strictly follow @image13, in her blank tank top and camo cargo shorts, both walking with Mike. Harper playfully bumps into Mike like old friends reunited. As they reach an intersection, Concierge gestures toward the Eiffel Tower visible in the distance down the intersecting street. Each referenced character appears only during their described encounter. Referenced characters must not appear as background pedestrians before their encounter and must not reappear after Mike has passed them, except AlbumGuy and Lava Lamp Torso, who begin with Mike and remain until they stop at their respective encounters. The camera gives each described character or pair a clear readable moment before continuing forward. No music, only ambient Paris street sound.
```
