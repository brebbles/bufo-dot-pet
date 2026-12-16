# Bufo for your ChatGPT Dot

Make a close-up frog companion with open eyes, a flat muzzle and a bit of side-eye. When ChatGPT is working, he props a hand under his chin, glances up and blinks.

These steps were used with a Dot in a Personal ChatGPT account. You don't need a separate Business workspace for this setup. Your Dot needs to support custom pets.

## Install from a finished sprite sheet

1. Save the original transparent PNG or WebP that you have permission to use. A preview, GIF or screenshot won't work.
2. Open your Dot chat in your Personal ChatGPT account and attach the sheet.
3. Paste this:

```text
Use the attached v2 sprite sheet to create a custom pet named
Bufo Close-Up. Use the artwork as-is. Validate it and show me the animation
preview. Once it passes, create and select the pet. If Pets isn't available
here, tell me without changing my existing pet.
```

This creates a companion in that account; it doesn't install software or change the Dot's name or avatar. To reuse an existing pet instead, ask for a sprite-sheet update in place and name the pet.

## Generate your own

Attach a head reference and, optionally, a thinking reference you have permission to use. Attach them in your Dot chat and paste this:

```text
Use your Create Pet workflow to generate a transparent v2 pet
called Bufo Close-Up. Match the head reference: open eyes, a wide flat muzzle,
muted olive colour, side-eye and just a hint of throat. Keep the silhouette
and scale consistent across states.

For active work, make six subtle frames of a screen-left-facing hand-under-chin
thinking pose with an upward glance and a blink. If the thinking reference
faces screen-right, reorient that pose without flipping the other states.
Keep idle, waiting and review distinct from thinking.

Include all nine animation states and 16 look directions. Show the rendered
preview, validate the final sheet and give me the transparent PNG. Don't
create or select the pet unless I ask.
```

The v2 sheet is 1536 × 2288 px (8 columns by 11 rows, 192 × 208 px per cell), up to 20 MiB. The thinking loop goes in row 7, columns 0–5, counting from zero; columns 6–7 in that row stay transparent. The bottom two rows hold the 16 look directions. If you're updating just the thinking loop, preserve every other cell, preview the loop and validate the whole sheet before uploading it.

Generation is not a pixel-for-pixel rebuild. To get the exact same artwork, use the original validated sheet.

## Credits and artwork

[All the Bufo](https://github.com/knobiknows/all-the-bufo) and [bufo.fun](https://bufo.fun/) are references for the community Bufo emoji. This unofficial guide doesn't redistribute emoji files, private reference images or the derived sprite sheet. Use artwork you own or have permission to use.
