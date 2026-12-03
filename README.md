# How to Make an OC Reference Sheet from One Character Image

*Learn how to make an OC reference sheet from one image. I tested PixAI's AI character sheet generator and fixed what it changed before the artist handoff.*

<img width="1456" height="819" alt="Header for a guide on making an OC reference sheet, showing a pink-haired anime girl in a cobalt track jacket stepping out of a framed rooftop scene, with faint side and back views of her behind and a pink sticky note with a question mark." src="https://github.com/user-attachments/assets/6f964edc-4876-4689-8e71-6af54104e2c2" />

*I made an OC reference sheet from one image of my character in PixAI, then checked what it got wrong.*

Say your original character (OC) has a signature bandana on her right arm, but you only have one picture of her to send an artist. When the commission comes back from a new angle, the bandana is on her left.

An OC reference sheet solves that problem by showing your character from several angles, so their outfit, colors, and accessories stay the same in every view. And you can build one from that single picture, as long as you treat the first version as a draft and check what the AI changed or guessed before it goes to your artist.

So how much fixing does an AI-made character sheet actually need? I tested this on Zuri, a street dancer I designed for this article, with a pink bandana on her right arm and one trouser leg rolled up.

To build her sheet, I used PixAI, an anime art platform with its own image models and editing tools. Its [Character Sheet Generator](https://pixai.art/ai-tools/character-card) turns a single image into a full character sheet.

<img width="2048" height="990" alt="Three versions of a pink-haired anime OC in a cobalt track jacket: the original full-body image, an unedited PixAI character reference sheet, and an annotated artist-ready sheet with corrections and notes." src="https://github.com/user-attachments/assets/398670ef-ac18-4f94-a617-2cd6ca2cab4d" />

*This shows Zuri's original image, PixAI's unedited draft, and my artist-ready OC reference sheet, with the guessed back marked for the artist to confirm.*

The generator kept her face consistent and got her hair and bandana right in every view, even from behind. But it also changed her wide-leg pants into joggers, swapped her high-tops for low-tops, and made up the back of her jacket. The tricky part is that the sheet doesn't tell you which details came from the original and which ones it guessed.

In fact, getting a draft worth correcting took me a few tries. I ran my tests on November 30, 2026, and kept the draft from my fifth run, after adjusting the prompt along the way. Each run cost 8,000 credits.

> **Disclosure:** This article was created in collaboration with PixAI. It also includes my PixAI referral link. If you sign up through it and complete the qualifying steps, we both receive bonus credits, and I may earn extra credits if you top up later. It costs you nothing.

Let's dive right in and walk through how I turned one image of Zuri into a sheet I'd send an artist, including the fixes I made afterward.

## Turn One Image into an OC Reference Sheet with PixAI

Behind the scenes, PixAI's Character Sheet Generator runs on PixAI Reference Pro, an image-editing model that works from your picture and a set of instructions. It uses them to lay out a character design sheet with multiple views, expressions, and outfit details.

Those instructions are built into the tool, so you can generate a sheet with one click or open Customize and edit them yourself. I'll cover both, starting with the one-click run.

### Step 1: Choose a Clear Source Image

Start with a clear image of your OC. You can use one you already have.

The generator uses this picture to create the other views on your OC reference sheet, so any details it can't see are left to its own interpretation. PixAI recommends a high-resolution image with even lighting and a simple background. I'd also suggest a full-body shot, so the generator can see details like shoes and trouser hems.

For this test, I created Zuri in PixAI using Tsubaki.3 in Pro mode, with a 3:4 aspect ratio and XL resolution (1232 × 1632). I kept Quality Tag and Prompt Helper turned off, and a batch of four images cost 7,800 credits.

Here's the prompt I used:

```text
anime illustration, semi-realistic anime style, solo, full body, a young woman standing on a sunny city rooftop, facing the viewer, front view, relaxed natural standing pose with her weight slightly on one leg, arms relaxed and both hands clearly visible, natural body proportions, fair skin, hot-pink dyed hair in a messy high bun with a few loose strands framing her face, warm brown eyes, calm confident closed-mouth smile, cobalt-blue cropped track jacket with white stripes down the sleeves, white tank top, a hot-pink bandana tied around her right upper arm, black wide-leg cargo pants with the left pant leg rolled up to the knee, right pant leg down to her ankle, white high-top sneakers, bright sunny day, vivid blue sky with fluffy white clouds, potted green plants along the rooftop edge far behind her, distant city skyline, rich saturated colors, slightly blurred background, character in sharp focus, detailed soft shading, realistic fabric folds, entire figure in frame from head to shoes
```

I also used the following negative prompt, adding a few terms to PixAI's default list to keep her feet in frame and her expression natural:

```text
lowres, worst quality, low quality, bad anatomy, explicit, text, watermark, cropped feet, out of frame, crowd, other people, open mouth, chibi, exaggerated proportions
```

The left trouser leg came out rolled to mid-calf instead of the knee. I kept the image anyway, since the two legs still looked clearly different, and that one-sided detail was what I wanted to test.

Here's Zuri, with the details I marked before generating her sheet:

<img width="1312" height="1808" alt="Full-body anime OC with pink hair in a messy bun, a cobalt cropped track jacket, a white tank top, wide-leg black cargo pants with the left leg rolled up, and white high-tops, with labels marking the details to keep consistent." src="https://github.com/user-attachments/assets/a07538de-7dc5-425c-8e00-2a11491d92c9" />

*Zuri's source image shows the details I marked to keep consistent, plus two that a front view can't show.*

Of those details, the bandana on her right arm and the rolled left trouser leg were the most important to track, since AI can easily flip or drop anything that appears on only one side. I also marked two things her image couldn't show, the back of her jacket and the back of her bun, so I'd know to check how the generator filled them in.

### Step 2: Upload Your OC to the AI Character Sheet Generator

Once you've picked your image and noted the details to watch, it's time to upload it. Open PixAI's Character Sheet Generator.

You can drag your image into the upload area or click "Choose from task" to select an image you've already generated on PixAI. I picked Zuri from my generation, which kept the original full-size file.

Next, choose the language for the sheet's labels. I selected English.

<img width="1908" height="1392" alt="PixAI Character Sheet Generator page showing an uploaded image of a pink-haired anime OC, a tutorial panel with example sheets, language options with English selected, and a purple Generate button costing 8,000 credits, marked with numbered steps." src="https://github.com/user-attachments/assets/defd6224-5bd6-4487-bf4d-c97369aa2970" />

*Zuri's image is uploaded to PixAI's AI character sheet generator, with English selected for the labels.*

There's no prompt box or option to select individual views. Once your image is uploaded and the language is set, simply click Generate. The tool adds its own built-in instructions behind the scenes, and my sheets came back at 1792 × 2368 pixels.

The first result had a few surprises. Alongside Zuri's jacket and tank top, the generator added items that weren't part of her design, including a backpack with a phone, a water bottle, and a "workout journal." It also redrew her pants as joggers and her high-tops as low-tops.

I ran it again with the default settings, and the second sheet added a different set of personal items that had nothing to do with Zuri. Since I wanted a sheet an artist could actually use, I went looking for a way to change the instructions.

### Step 3: Open the Customize Option

The way to do that is the Customize button, which appears below the purple Regenerate button once your first sheet is ready. It's easy to overlook, but it lets you see and edit what the AI character sheet generator is told to draw.

<img width="1040" height="1324" alt="PixAI Character Sheet Generator input panel with an uploaded pink-haired anime OC, language buttons, a purple Regenerate button costing 8,000 credits, and a highlighted Customize button below it." src="https://github.com/user-attachments/assets/d77c0c22-99fe-4aa8-adf3-8a474835bdee" />

*The Customize button appears under Regenerate after your first sheet is generated.*

Click Customize to open PixAI's image generator with the same settings used by the one-click tool. Your image appears as "Image 1," with PixAI Reference Pro selected, 2K resolution, and Auto aspect ratio. You'll also find the tool's built-in instructions in the prompt box.

This is where I found the reason behind some of Zuri's unexpected additions. The instructions ask for "everyday personal items that showcase the character's lifestyle," which explains why her first sheet included bags and gadgets she never had.

While exploring the Customize view, I ran into one thing to watch out for. If you reopen a generated sheet using Reuse parameters, PixAI loads the default prompt into the box again. I lost one run this way, so check the first line of your prompt before you generate.

### Step 4: Edit the Built-In Prompt

With PixAI's built-in prompt open in front of you, you can start shaping the sheet around your OC. You don't need to write a prompt from scratch. I kept PixAI's prompt in the Customize box and changed only the parts that didn't suit an OC reference sheet for an artist.

<img width="2048" height="965" alt="PixAI image generator in Customize mode, showing a character sheet prompt in the text box, an attached OC image labeled Image 1, the PixAI Reference Pro model, 2K resolution and Auto aspect ratio settings, and an 8,000-credit generate button." src="https://github.com/user-attachments/assets/2bf39b2a-b2a8-4a29-aabb-050086cfd6c1" />

*I edited PixAI's built-in prompt in the Customize view, with Zuri attached as Image 1.*

Here's a closer look at the changes I made:

- **Clothing:** PixAI's prompt breaks the outfit down layer by layer, including what's worn underneath. I narrowed it to the visible outfit: "Break down the character's visible outfit into individual pieces: jacket, top, pants, shoes, and accessories."
- **Back view:** The original prompt doesn't ask for a back view, and Zuri's image only shows her front. I added: "Draw one full-body back view of the same character, showing the back of the hairstyle and outfit."
- **Art style:** PixAI's prompt lets the model choose between a polished illustration and a concept sketch. I wanted one consistent look, so I changed that line to: "Soft watercolor-style 2D illustration with clean, sharp lines."
- **Background:** The original prompt already asks for a background that matches the character. I kept that instruction and added Zuri's setting: "a bright blue-sky rooftop scene with faint white blueprint grid lines."
- **Labels:** I asked for white arrows, white section titles, and white handwritten notes so they would stand out against the bright blue sky.

I left the other settings unchanged. It took three customized runs to get a draft I liked: the first came out flat and grey after I asked for a plain background, the second had heavy black arrows, and the third had the look I wanted plus a back view.

Even that third run wasn't perfect. Because I'd kept PixAI's line asking for an opened everyday bag, the sheet added a "Lifestyle Items" corner with a tote bag, water bottle, headphones, and sketchbook. Most of the labels also came out black instead of white.

To adapt the prompt for your own OC, swap in your character's outfit, describe a background that suits them, and change the language line if you want the labels in another language. If you only want the outfit on the sheet, also remove the "Associated Items" line and the phrase about everyday personal items near the top.

### Step 5: Review the Unedited Character Design Sheet

The character design sheet places Zuri's full figure in the center, with a clothing breakdown on the left, a back view and four expressions on the right, and material close-ups along the bottom.

Before making any changes, I saved the sheet as it was, so I could always compare my edits with the original result. I'd suggest doing the same with yours.

<img width="1550" height="2048" alt="Unedited AI character reference sheet of a pink-haired anime OC in a cobalt track jacket, with a central full-body figure, a clothing breakdown, a back view, four expression headshots, material close-ups, and a lifestyle items corner on a watercolor rooftop background." src="https://github.com/user-attachments/assets/1d1713e5-1f35-486f-b3eb-c19f238e63e3" />

*This is PixAI's unedited character design sheet for Zuri, and the tool inferred the back view and fabrics.*

At first glance, the sheet looks finished, and many details are right. Zuri's face and brown eyes stay consistent across the main figure and all four expressions. Her pink bun also carries through to the back view. The bandana stays on her right arm in both the front and back views, and the jacket keeps its white sleeve stripes.

The problems only show up when you compare it closely with your original image, and I'll go through those a little later.

## Credits and Runs Behind Zuri's Sheet

Each Character Sheet Generator run costs 8,000 credits, whether you use the default instructions or customize the prompt. Since it took me a few tries to get a sheet I liked, I kept track of the total cost:

- **Sheet runs:** I generated five sheets, two with PixAI's default instructions and three with my customized prompt.
- **Credits:** The five runs used 40,000 credits. Creating Zuri's original image cost another 7,800 credits.
- **Corrections:** My fixes didn't use any extra PixAI credits, since I made them in Claude using crops from my original image and added notes.

If the default sheet already works for your character, you might only need one run. I'd suggest [signing in to PixAI](https://eap.pixai.art/go/abirami) and trying the default settings first. You can customize the prompt once you see what needs fixing.

New to PixAI? You can also sign up through [my invitation link](https://pixai.art/referral?refCode=QCZS8EZS&utm_source=referral&ref_entry=bonus_quest&ref_platform=web&share_copy_id=SC-EN-LINK-T4). Verify your email if you registered with one, claim the Daily Reward on two separate days, and generate at least one image or video. We'll each receive 50,000 credits within 24 hours of you completing the last step. If you have any questions, check out the [full referral terms](https://blog.pixai.art/en/pixai-referral-program/).

## What Should You Check Before Sending the Sheet to an Artist?

A sheet can look finished and still show different versions of the same detail. So before sending your OC reference sheet to an artist, check each detail from your Step 1 list everywhere it appears, including the front figure, clothing breakdown, back view, and close-ups.

I found two changes in Zuri's outfit, plus one detail PixAI had to guess because it wasn't visible in my original image.

### The Trousers Changed Shape

In the original image, Zuri wears wide-leg black cargo pants, with the left leg rolled up to mid-calf. The main figure on the sheet gets this right, but the clothing breakdown shows tapered joggers with elastic cuffs. The back view has the same joggers, with both legs down.

<img width="1754" height="1414" alt="Three crops side by side: the source image showing wide-leg black cargo pants with the left leg rolled up, the PixAI draft's clothing breakdown showing tapered joggers with cuffed ankles, and the draft's back view showing both legs down to cuffed ankles." src="https://github.com/user-attachments/assets/40c871a2-e717-4244-9819-89d6301a91bd" />

*PixAI's clothing breakdown and back view turned Zuri's wide-leg cargo pants into tapered joggers.*

This is the kind of change an artist could easily copy. The clothing breakdown has its own illustration and label, so an artist might assume it's the correct version. I replaced it with a crop of Zuri's actual pants in the artist-ready sheet and added a note about the rolled left leg.

### The High-Tops Became Low-Tops

Zuri's white high-tops appear correctly on the main figure. But the close-up labeled "Sneaker" shows a low-top that stops below the ankle. It's also drawn in more detail than any other shoe on the page.

<img width="2048" height="997" alt="Three crops side by side: white high-top sneakers in the source image, the same high-tops on the PixAI draft's front figure, and the draft's labeled sneaker close-up showing a low-top shoe." src="https://github.com/user-attachments/assets/907d1b39-c7c7-4734-b188-fd8054383fc5" />

*Zuri's high-tops are correct in the source image and the front figure, but PixAI's sneaker close-up shows a low-top.*

Since the main figure gets the shoes right, this mismatch is easy to overlook. I replaced the close-up with a crop of her actual shoes and added "white high-tops" to the details for the artist to follow.

### The Back View PixAI Had to Guess

My original image only shows Zuri from the front, but the generated sheet includes a back view. PixAI gave her jacket a plain back with white stripes running down the sleeves and drew her bun from behind as a neat twist.

<img width="1042" height="1314" alt="Two crops side by side: the source image of a pink-haired anime OC in a cobalt track jacket seen from the front, and the PixAI draft's back view showing a plain jacket back and a pink bun from behind, labeled as AI guesses." src="https://github.com/user-attachments/assets/f26d86ce-8c5e-4411-a66f-5213022dda2e" />

*PixAI inferred the jacket back and bun in the back view, so I marked both for the artist to confirm.*

Both guesses look reasonable, but they aren't details I provided. If I'd imagined a logo across the back of her jacket, for example, the generated sheet wouldn't show it. So I left these details for the artist to confirm rather than treating PixAI's version as final. I also marked the fabrics it had invented for the same reason.

Here's every detail I checked and what I'd send the artist for each one:

<img width="2048" height="1975" alt="Comparison table listing trousers, shoes, jacket back and bun, fabrics, and extra items, each with a thumbnail from the PixAI draft, what the draft showed, and what to send the artist, marked Fixed, Confirm, or Removed." src="https://github.com/user-attachments/assets/80064899-67b9-42cf-9867-b882d5436bb1" />

*This table compares what the PixAI draft showed for each detail with what I'd send the artist instead.*

## What to Include in an OC Reference Sheet

My artist-ready version builds on the unedited PixAI draft, with my corrections added on top. I didn't regenerate the sheet. Instead, I used Claude to place crops from my original image over the parts PixAI got wrong and to add notes for the artist. You could also do this by hand in a free image editor.

<img width="1550" height="2048" alt="Annotated character reference sheet of a pink-haired anime OC, with the trousers and shoes replaced by crops from the source image, labels marking details to keep, and a notes box listing removed items and details to confirm." src="https://github.com/user-attachments/assets/07e4e71f-8121-4d30-99a5-bd1c9928e8c7" />

*My artist-ready OC reference sheet adds source-image crops, covers the extra items, and includes notes for the artist.*

Here's what I changed before I'd send it to an artist:

- **Changed in the image:** I replaced the trouser and shoe details with crops from my source image. I also covered the "Lifestyle Items" corner with a notes box because none of those items belong to Zuri.
- **Clarified with labels:** Short tags point out details an artist could easily get wrong, such as the bandana on her right arm and the rolled left trouser leg. I also replaced a garbled fabric label with a plain note.
- **Left to confirm:** I listed the back of the jacket, the bun from behind, and the fabrics under "Please confirm" because PixAI had to guess these details.

## An OC Reference Sheet Template You Can Copy

Along with the sheet itself, I'd send the artist a short written summary, since it makes the details easier to follow at a glance. Here's the template I used for Zuri, with four fields you can fill in for any OC.

The first is approved views, where you list the views you've signed off on and mark any that are still drafts. The second is palette, which lists the character's main colors and where each one appears.

Next is outfit and accessories, covering every piece the character wears, including which side a one-sided detail belongs on. The last field, details to confirm, is for anything your image doesn't show or the AI had to guess.

<img width="1880" height="1470" alt="Reference sheet template shown as four cards: approved views with a front image marked approved, and a back view marked pending, a palette of hot pink, cobalt, white, and black, outfit and accessories shown as cropped images, and details to confirm with the jacket back, bun, and fabrics marked confirm." src="https://github.com/user-attachments/assets/1c90d909-304e-4fa5-ab20-5b681e34d35a" />

*Zuri's filled-in OC reference sheet template shows where each field's details came from.*

For Zuri, I could fill in two fields directly from my source image. I sampled the palette from her hair, jacket, top, and pants, then listed only the outfit pieces she actually wears. I left out the extra items from the draft.

The other two fields needed my judgment. I marked the front view as approved because it matches my image, but left the back view pending because it's PixAI's version. Everything my image doesn't show went under details to confirm, so the artist knows which parts are approved and which still need a decision.

## Can You Send an AI Character Sheet Straight to an Artist?

It depends on what you're sending it for. For a first conversation about the design, the draft is enough. It gives an artist the overall look, the colors, and a rough idea of the back, which is plenty to talk through ideas or ask for a quote.

For a paid commission, I'd send the corrected version instead. Fix anything that contradicts your source image, like Zuri's trousers and shoes, and mark every detail the generator had to guess.

If you want to build the sheet out further with more views, alternate outfits, or a full expression set, [PixAI's guide to building a consistent OC or VTuber character sheet](https://blog.pixai.art/en/oc-vtuber-character-sheet-generation-guide-building-a-consistent-ai-character-with-pixai/) walks through those next steps.

## OC Reference Sheet FAQ

Here are quick answers to a few questions you might still have before making a sheet of your own:

**Can I make an OC reference sheet from a single character image?**
Yes, but treat the result as a draft. PixAI built Zuri's full sheet from one front-facing image, though a few outfit details still needed fixing before an artist could use it.

**What if my source image doesn't show the back of the outfit?**
The generator will draw a back anyway, so mark it as unconfirmed. If you already know what the back should look like, add a short note for the artist.

**What should I include before sending a reference sheet to an illustrator?**
Use the four template fields: approved views, palette, outfit and accessories, and details to confirm.

**Can I change what the Character Sheet Generator puts on the sheet?**
Yes. Click Customize to open the tool's built-in prompt and edit it to suit your OC. Each run costs 8,000 credits, and it may take a few tries to get close to what you want.

## Getting Your OC Reference Sheet Ready for an Artist

The Character Sheet Generator did more of the work than I expected. I started with one front-facing image of Zuri and got a full sheet with a back view, four expressions, and a clothing breakdown. Her face, hair, and bandana also stayed consistent across the sheet.

But the sheet didn't tell me which details it had changed or guessed. The joggers, low-top shoes, and plain jacket back all looked just as convincing as the details it got right. That's why checking the sheet and adding my own corrections made the bigger difference.

Before sending your sheet to an artist, compare it with your source image and check every detail across all the views. Replace anything that contradicts your original design, and clearly mark the details the AI had to guess.

Have an OC you'd like an artist to draw? [Start with one sheet on PixAI](https://eap.pixai.art/go/abirami) and see how much of it you'd keep.
