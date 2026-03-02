<img width="890" height="838" alt="header" src="https://github.com/user-attachments/assets/862ead95-c93a-458b-8d98-3ac2b719e88f" />

**Prompting in FooocusPlus, basics and hints**.

The header image above was created with FooocusPlus 1.0.9-13, utilising Flux1.Dev with the following prompt along with the TC Coloured Pencil Full Art style.

_a grey traditional styled alien dressed as a garden gnome holding a piece of chalk, standing in front of a large chalk board on a wall, covered in scribbled random chalk written gibberish words as if being punished in school_

The following is a fairly comprehensive how-to guide on effective prompting for major SDXL-based models (including base SDXL, Juggernaut XL, Pony Diffusion, and other SDXL variants) versus Flux series models (Flux.1 dev/schnell/pro variants, including tuned ones like Flux.1 Krea dev or Z-Image-Turbo), with a focus on usage in Fooocus (or FooocusPlus/RuinedFooocus forks that support Flux).
This guide highlights key differences in model architecture, prompt understanding, and best practices for success. Flux models represent a major leap in prompt adherence, natural language handling, and output quality compared to SDXL-era models, but they require adjusted techniques—especially since negative prompting is not supported (and often ineffective or ignored) in Flux, including in FooocusPlus implementations.

**Core Differences Between SDXL-Family and Flux-Family Models**
<TABLE WIDTH=643 BORDER=3 BORDERCOLOR="#000000" CELLPADDING=2 CELLSPACING=0>
	<COL WIDTH=98>
	<COL WIDTH=258>
	<COL WIDTH=269>
	<THEAD>
		<TR>
			<TH WIDTH=98>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Aspect</FONT></P>
			</TH>
			<TH WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">SDXL-Family
				(SDXL, Juggernaut, Pony, etc.)</FONT></P>
			</TH>
			<TH WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Flux-Family
				(Flux.1, Krea dev, Z-Image-Turbo, etc.)</FONT></P>
			</TH>
		</TR>
		<TR></TR>
	</THEAD>
	<TBODY>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Architecture</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Based on Stable
				Diffusion XL (latent diffusion, CLIP + OpenCLIP encoders)</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Flow-matching +
				advanced transformers (T5 + CLIP), much larger context, better
				coherence</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Prompt
				Style</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Works best with
				</FONT><STRONG><FONT FACE="Arial, sans-serif">comma-separated
				tags</FONT></STRONG><FONT FACE="Arial, sans-serif">, weights
				(e.g., (keyword:1.2)), artist names, quality boosters</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Excels at
				</FONT><STRONG><FONT FACE="Arial, sans-serif">natural language
				sentences</FONT></STRONG><FONT FACE="Arial, sans-serif">,
				descriptive paragraphs; tags/commas less necessary or even
				counterproductive</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Prompt
				Length</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Medium-long
				(75&ndash;150 tokens); too long dilutes adherence</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Handles long,
				detailed prompts extremely well (200+ tokens often better)</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Negative
				Prompt</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Very useful;
				common lists include &quot;blurry, deformed, ugly, low quality,
				extra limbs&quot;</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Not
				supported</FONT></STRONG><FONT FACE="Arial, sans-serif"> &mdash;
				Flux ignores or struggles with negation; use positive rephrasing
				instead</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Prompt
				Adherence</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Good but often
				requires heavy weighting, styles, and fixes for complex
				scenes/anatomy</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Excellent &mdash;
				follows complex instructions, poses, compositions, text rendering
				far better</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Strengths</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Vast ecosystem
				(LoRAs, fine-tunes), fast generation, great for stylised/anime
				(Pony) or realism (Juggernaut)</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Superior
				realism, anatomy, hands, text in image, lighting, fewer
				artifacts; more &quot;opinionated&quot;/cinematic</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Weaknesses</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Can struggle
				with exact poses, text, multi-subject scenes without tweaks</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Slower
				generation (especially dev), higher VRAM needs; less flexible
				with extreme stylisation without tuning</FONT></P>
			</TD>
		</TR>
		<TR></TR>
		<TR>
			<TD WIDTH=98>
				<P CLASS="western"><STRONG><FONT FACE="Arial, sans-serif">Fooocus
				Notes</FONT></STRONG></P>
			</TD>
			<TD WIDTH=258>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Native support;
				auto-expands prompts, styles work well, negative prompt effective</FONT></P>
			</TD>
			<TD WIDTH=269>
				<P CLASS="western"><FONT FACE="Arial, sans-serif">Supported in
				forks (e.g., Fooocus Plus/RuinedFooocus); negative prompt field
				often ignored for Flux</FONT></P>
			</TD>
		</TR>
	</TBODY>
</TABLE>
<html>
<body>
<!--StartFragment-->
<P CLASS="western"><FONT FACE="Arial, sans-serif">Flux generally
--
outperforms SDXL in raw quality and adherence, but SDXL-family models
remain faster and more customisable via community fine-tunes.</FONT></P>
<H3 CLASS="western"><FONT FACE="Arial, sans-serif">Best Practices
for SDXL-Based Models (Including Juggernaut XL, Pony, etc.)</FONT></H3>
<P CLASS="western"><FONT FACE="Arial, sans-serif">These models thrive
on structured, weighted prompts. In Fooocus, use the prompt box +
styles + quality sliders.</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><STRONG><FONT FACE="Arial, sans-serif">Prompt
Structure</FONT></STRONG><FONT FACE="Arial, sans-serif"> &mdash;
Start with subject -- details -- style -- quality.</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Example Prompt: "1girl, solo, beautiful woman with long flowing red hair, blue eyes, wearing elegant Victorian dress, standing in misty forest at golden hour, highly detailed, masterpiece"</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Add
weights for emphasis: &quot;(masterpiece:1.3), (best quality:1.2),
intricate details&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">For
Juggernaut XL (photo-realism-focused): Use trigger words like &quot;skin
textures, detailed skin, realistic, photo-realistic, sharp focus&quot;.
Keep first sentence clear and important. Avoid over 75 tokens for
best adherence. Include lighting (&quot;soft natural light&quot;,
&quot;dramatic shadows&quot;) and perspective (&quot;close-up
portrait&quot;).</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">For
Pony Diffusion (anime/stylised/furry strong): Use score tags at
start/end like &quot;score_9, score_8_up&quot; for quality. Natural
language or tags work; longer detailed prompts beat short ones.
Emphasise anatomy/actions with verbs (&quot;sitting&quot;, &quot;dynamic
pose&quot;).</FONT></P>
</UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><STRONG><FONT FACE="Arial, sans-serif">Negative
Prompt</FONT></STRONG><FONT FACE="Arial, sans-serif"> &mdash;
Essential. Common effective list: &quot;blurry, lowres, deformed,
ugly, mutated hands, extra limbs, poorly drawn face, bad anatomy,
watermark, text, signature&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><STRONG><FONT FACE="Arial, sans-serif">Tips
for Success</FONT></STRONG><FONT FACE="Arial, sans-serif">:</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Use
Fooocus styles/presets (e.g., &quot;Fooocus V2&quot;, &quot;Cinematic&quot;)
to auto-boost.</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Weight
important elements: (red hair:1.4)</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Experiment
with samplers (Euler a, DPM++ 2M Karras) and 20&ndash;40 steps.</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">For
realism (Juggernaut): Add &quot;raw photo, 8k&quot; or artist
references sparingly.</FONT></P>
<LI><P CLASS="western"><FONT FACE="Arial, sans-serif">For
anime/Pony: Include &quot;anime style, detailed background&quot;
and avoid realism boosters.</FONT></P>

<img width="890" height="838" alt="sdxl" src="https://github.com/user-attachments/assets/adad4adb-9f97-4cce-a3de-40d45544cc06" />

_Created with SDXL using the example prompt as shown above_

</UL>
</UL>
<H3 CLASS="western"><FONT FACE="Arial, sans-serif">3. Best Practices
for Flux Series Models (Flux.1 dev/schnell/pro, Krea dev,
Z-Image-Turbo in Fooocus Plus)</FONT></H3>
<P CLASS="western"><FONT FACE="Arial, sans-serif">Flux prefers
human-like descriptions. Negative prompts are not available at this
point so do nothing (or harm) &mdash; </FONT><STRONG><FONT FACE="Arial, sans-serif">avoid
them entirely</FONT></STRONG><FONT FACE="Arial, sans-serif"> in
FooocusPlus for Flux. Instead, positively describe what you want (or
rephrase to exclude via inclusion of opposites).</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><STRONG><FONT FACE="Arial, sans-serif">Prompt
Structure</FONT></STRONG><FONT FACE="Arial, sans-serif"> &mdash;
Write naturally, like describing a scene to a director.</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Example Prompt:
&quot;A cinematic portrait of a young woman with long wavy auburn hair and emerald green eyes, wearing a flowing white dress, standing confidently on a cliff-side at sunset with dramatic golden lighting and ocean waves crashing below, sharp focus, highly detailed, professional photography style&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Be
explicit about placement/composition: &quot;foreground: woman
facing camera, background: misty mountains, object A in front of
object B&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Specify
lighting, mood, and angles: &quot;dramatic side lighting&quot;,
&quot;low angle shot&quot;, &quot;serene atmosphere&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">For
text in image: Flux excels &mdash; just include &quot;sign reading
'Welcome' in bold red letters&quot;</FONT></P>
</UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><STRONG><FONT FACE="Arial, sans-serif">Negative
Prompt</FONT></STRONG><FONT FACE="Arial, sans-serif"> &mdash; Leave
blank or ignore the field in FooocusPlus. Rephrase negatives
positively:</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Instead
of &quot;no blur&quot;: &quot;sharp focus, crystal clear details&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Instead
of &quot;no extra limbs&quot;: &quot;perfect anatomy, two arms, two
legs&quot;</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Avoid
&quot;white background&quot; &mdash; it often blurs; say &quot;detailed
colourful background&quot; instead.</FONT></P>
</UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><STRONG><FONT FACE="Arial, sans-serif">Tips
for Success</FONT></STRONG><FONT FACE="Arial, sans-serif">:</FONT></P>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Use
natural sentences over tags/commas &mdash; Flux understands context
better.</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Longer,
descriptive prompts = better results (no token limit worry like
SDXL).</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Flux
is &quot;opinionated&quot; (especially Krea dev) &mdash; it adds
tasteful interpretation; embrace it for cinematic outputs.</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Settings
in Fooocus forks: 15&ndash;30 steps typical (schnell faster/lower
steps); CFG 3.5&ndash;7 (lower for creativity).</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">For
variants like Z-Image-Turbo: Similar to base Flux but faster &mdash;
prioritise concise yet descriptive prompts.</FONT></P>
<LI><P CLASS="western"><FONT FACE="Arial, sans-serif">Great for
realism, complex scenes, hands/text &mdash; fewer fixes needed vs
SDXL.</FONT></P>

<img width="890" height="838" alt="flux1krea" src="https://github.com/user-attachments/assets/c07c898b-d299-4c22-87df-9c9b54c0d506" />

_Created with Flux1Krea using the example prompt as shown above_

</UL>
</UL>
<H3 CLASS="western" ALIGN=CENTER><FONT FACE="Arial, sans-serif">Final
Tips to Succeed Across Models in Fooocus/FooocusPlus</FONT></H3>
<UL>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Start
simple, iterate: Generate, tweak prompt, regenerate with same seed
for comparison.</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Use
Fooocus auto-expansion (if enabled) for SDXL &mdash; it adds beauty
boosters.</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">For
Flux: Rely on prompt alone more; avoid over-relying on LoRAs
(support varies).</FONT></P>
<LI><P CLASS="western" STYLE="margin-bottom: 0cm"><FONT FACE="Arial, sans-serif">Test
both families: SDXL for speed/customisation, Flux for superior
quality/adherence.</FONT></P>
<LI><P CLASS="western"><FONT FACE="Arial, sans-serif">Community
resources if you get stuck: Ask at <A HREF="https://www.facebook.com/groups/fooocus" TARGET="_blank">PureFooocus</A>, or check Civitai
for model-specific example prompts.</FONT></P>
</UL>
<P CLASS="western" STYLE="margin-bottom: 0cm"><BR>
</P>

<!--EndFragment-->
</body>
</html>