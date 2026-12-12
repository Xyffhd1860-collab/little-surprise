# FINAL WEBSITE UPDATE PROMPT — SHIVI'S BIRTHDAY SURPRISE 🎀

I want to improve my existing birthday surprise website for Shivi. **Do not rebuild it from scratch.** First inspect the existing project, its files, HTML, CSS, JavaScript, media paths, music implementation, password protection, and interactions.

## CRITICAL WORKFLOW
1. Inspect the current project and identify the actual causes of the reported problems.
2. Present a complete page-by-page proposal, including the visual design, interactions, and technical fixes.
3. **Do not edit, replace, or delete any project files until I approve the proposal.**
4. After approval, implement the changes in the existing project, test them, and summarize exactly what changed.

## 1. Overall theme
Keep the existing champagne-gold, rose-gold, blush-pink, and ivory aesthetic consistent on every screen, including the password screen. Keep it elegant, dreamy, personal, and mobile-responsive. No unrelated redesigns.

## 2. Background music — KEEP THE SAME MUSIC
I like the current background music and want to keep the exact same track. A visible YouTube player/video box is appearing on the left side.

- Remove the visible YouTube video box, branding, and player interface, while respecting the music provider's requirements.
- If permitted and technically possible, use a hidden audio player or a properly licensed audio file for the same track.
- Add a small, elegant golden-pink play/pause control.
- Start playback only after visitor interaction.
- Keep playback smooth when navigating between sections.
- Do not replace the song.
- Do not simply hide an embedded YouTube player with CSS if that violates YouTube's requirements.
- If the current source cannot provide audio-only playback, explain the limitation and propose a compliant alternative before changing it.

## 3. Fix photographs and videos
Investigate why photographs are missing and video clips are not displaying or playing. Check actual filenames, folder locations, case sensitivity, paths, formats, and browser compatibility.

- Fix all incorrect media paths.
- Ensure every uploaded photograph displays.
- Ensure both uploaded video clips play.
- Convert HEIC images to JPG if needed for browser compatibility, preserving the originals.
- Include all three recently selected photographs.
- Keep original photographs and people's appearances unchanged.
- Use the photographs and clips in the cinematic friendship movie, not as a separate static photo gallery.
- Test on mobile and desktop.

## 4. Jar of Love — make it functional
Create a beautiful glass-style golden-pink jar containing ten folded notes. Clicking a note should animate it out of the jar, unfold it, and reveal its message. Allow the visitor to close it and choose another note.

Use these messages:
1. You are one of my favourite people.
2. Thank you for understanding my silence.
3. Our eye-contact communication deserves an award.
4. Life is more fun with you around.
5. I can gossip with you for literally hours.
6. You make even doing nothing feel special.
7. I'm grateful that we found our way back to each other.
8. You deserve all the happiness in the world.
9. Please never stop being your dramatic self.
10. Here's to a lifetime of memories together.

## 5. Friendship coupons — real scratch-off tickets
Do not make ordinary coupons with the reward already visible. Create elegant ticket-shaped scratch cards with champagne-gold foil, rose-gold details, tiny hearts, and the instruction “Scratch to reveal your surprise!”

The scratch interaction must genuinely work with finger/touch input on mobile and mouse input on desktop. Use an appropriate canvas or equivalent implementation. Gradually reveal the hidden reward as the visitor scratches.

Include these eight coupons:

1. **Unlimited Gossip Pass** — “One unlimited gossip session. No judgement, no time limit, full investigation. 😂”
2. **Emergency Bestie Call** — “Call me anytime. I will listen, even if it's the same story for the 50th time.”
3. **One Free Treat** — “Your favourite food or coffee, on me. No excuses!”
4. **No-Plan Bestie Day** — “A whole day of doing absolutely nothing together.”
5. **Banaras Trip Promise** — “One spiritual bestie trip. Ganga ghats, diyas, pictures, and memories. No separate trips! ❤️”
6. **One Emergency Hug** — “Redeem whenever life feels too much. Hug included, questions optional.”
7. **Relationship Drama Hotline** — “Bring every plot twist. I will listen to the entire story and give my expert commentary. 😂”
8. **One Memory-Making Day** — “We go out, take pictures, and make another memory for our movie.”

Extra coupon requirements:
- Some coupons should say “Use Anytime”.
- The Banaras coupon must say “Valid once. Non-negotiable.”
- Add a subtle scratch sound with a mute/unmute option.
- Show a small heart or sparkle animation when a reward is revealed.
- Include a Redeem button.
- When redeemed, move the coupon into a separate “Redeemed Coupons” collection.
- Clearly distinguish unused and redeemed coupons.
- Persist coupon redemption status locally on the same browser/device after refresh.
- Prevent accidental duplicate redemption.
- Make the scratch interaction work on both touchscreens and desktop.

## 6. Friendship movie — Our Story
Keep this as a cinematic, full-screen friendship movie, not a static scrapbook or separate photo cards. Include smooth fades, film-style transitions, slow zooms, captions, music, play/pause, replay, and next-chapter controls.

Present these memories in chronological order:
1. Our first school boat ride.
2. Class 9: Ayushi was in Section B and Shivi was in Section A.
3. Both of us being absent from school quite often.
4. Becoming closer after 2018.
5. The one-year period when we did not stay in contact. Do not invent a reason.
6. The hospital night when we slept side by side on the hospital bed.
7. The Darjeeling misunderstanding.
8. Ayushi's August 14 birthday and Shivi's midnight call, when we spoke for almost an hour and reconciled.
9. Our first sutta/cigarette memory together on Ayushi's terrace. Treat it as a personal memory, not as an endorsement of smoking.
10. Our gossip sessions, eye-contact communication, Instagram reels, and lazy days at home.
11. Our future Banaras trip.

Include this playful line:
“Whether it's one boy, two boys or another complicated chapter in your love life, I just want to see you happy, Shivi. 😂❤️”

End with: **“To be continued...”**

Do not fabricate shared photographs or events. Preserve the original photographs.

## 7. Birthday cake and wish letter
Preserve the existing cake and candle interaction. After the candles are blown out, extinguish the flames, show a little rising smoke, keep the cake visible, and let red hearts fall from the top. Display “Your wish is waiting, Shivi! ❤️” and a “Make a Wish ✨” button.

When clicked, show a clean white/ivory handwritten letter page with a thin gold border, a small pink heart, and a text area. Include “Dear Future Me...” and the instruction “Write down a wish for yourself. It can be anything your heart wants.”

On “Seal My Wish 💌”, animate the letter folding and closing, then place the sealed envelope in a golden-pink wish jar. Let Shivi click the envelope later to read it. Save wishes locally on the same browser/device. Never overwrite an existing wish without confirmation. Do not expose wishes publicly.

## 8. Original final birthday letter — DO NOT CHANGE
Preserve the original final birthday letter exactly as it currently exists. Do not rewrite, shorten, remove paragraphs, or change any wording. Preserve its signature: “Your Ayushi ♡”.

## 9. Technical safeguards and testing
- Preserve the existing password and decryption logic.
- Do not break the password-protected entry screen.
- Do not remove existing working features.
- Avoid unnecessary libraries, paid APIs, or unrelated changes.
- Keep the existing project structure wherever possible.
- Make all buttons and interactions functional.
- Use localStorage for appropriate local-only data.
- Test all images, videos, music controls, scratch interactions, redeemed coupons, Jar of Love notes, wish saving/opening, navigation, and password entry.
- Check mobile and desktop layouts.
- Do not claim a feature is fixed unless it has actually been tested.

## 10. What I need to approve before coding
Show me:
1. The final page-by-page website layout.
2. The Jar of Love appearance and interaction.
3. The scratch coupon design and how scratching/revealing works.
4. The redeemed coupon collection design.
5. How the existing music will play without a visible YouTube player, including any source limitations.
6. The identified causes of the missing photos/videos and the proposed fixes.
7. How the friendship movie will use the uploaded photographs and clips.
8. Any risks or limitations and how you will handle them.

**Stop after presenting the proposal and wait for my explicit approval. Do not edit any files before I approve.**