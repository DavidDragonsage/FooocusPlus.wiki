<img width="890" height="838" alt="header" src="https://github.com/user-attachments/assets/862ead95-c93a-458b-8d98-3ac2b719e88f" />

**Prompting in FooocusPlus, basics and hints**.

The header image above was created with FooocusPlus 1.0.9-13, utilising Flux1.Dev with the following prompt along with the TC Coloured Pencil Full Art style.
_a grey traditional styled alien dressed as a garden gnome holding a piece of chalk, standing in front of a large chalk board on a wall, covered in scribbled random chalk written gibberish words as if being punished in school_

<p CLASS="western" STYLE="margin-bottom: 0cm"><font FACE="Arial, sans-serif">The 
following is a fairly comprehensive </font><strong>
<font FACE="Arial, sans-serif">how-to guide</font></strong><font FACE="Arial, sans-serif"> 
on effective prompting for major </font><strong><font FACE="Arial, sans-serif">
SDXL-based models</font></strong><font FACE="Arial, sans-serif"> (including base 
SDXL, Juggernaut XL, Pony Diffusion, and other SDXL variants) versus </font>
<strong><font FACE="Arial, sans-serif">Flux series</font></strong><font FACE="Arial, sans-serif"> 
models (Flux.1 dev/schnell/pro variants, including tuned ones like Flux.1 Krea 
dev), with a focus on usage in <b>FooocusPlus</b>, a fork that supports Flux.</font></p>
<p CLASS="western"><font FACE="Arial, sans-serif">This guide highlights key 
differences in model architecture, prompt understanding, and best practices for 
success. Flux models represent a major leap in prompt adherence, natural 
language handling, and output quality compared to SDXL-era models, but they 
require adjusted techniques—especially since </font><strong>
<font FACE="Arial, sans-serif">negative prompting is not supported</font></strong><font FACE="Arial, sans-serif"> 
(and often ineffective or ignored) in Flux.</font></p>
<h3 CLASS="western" align="left"><font FACE="Arial, sans-serif">## 1. Core 
## Differences<br>
Core Differences Between SDXL-Family and Flux-Family Models</font></h3>
<table border="2" bordercolorlight="#000000" bordercolordark="#000000">
	<tr>
		<td align="center">
		<p CLASS="western"><b><font FACE="Arial, sans-serif">Base Model</font></b></td>
		<td width="617" align="center">
		<p CLASS="western"><b><font FACE="Arial, sans-serif">SDXL-Family (SDXL, 
		Juggernaut, Elsewhere, Pony, etc.)</font></b></td>
		<td width="548" align="center">
		<p CLASS="western"><b><font FACE="Arial, sans-serif">Flux-Family 
		(Flux.1, Krea dev, etc.)</font></b></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Architecture</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Based on Stable 
		Diffusion XL (latent diffusion, CLIP + OpenCLIP encoders)</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">Flow-matching + 
		advanced transformers (T5 + CLIP), much larger context, better coherence</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Prompt Style</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Works best with </font>
		<strong><font FACE="Arial, sans-serif">comma-separated tags</font></strong><font FACE="Arial, sans-serif">, 
		weights (e.g., (keyword:1.2)), artist names, quality boosters</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">Excels at </font>
		<strong><font FACE="Arial, sans-serif">natural language sentences</font></strong><font FACE="Arial, sans-serif">, 
		descriptive paragraphs; tags/commas less necessary or even 
		counterproductive</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Prompt Length</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Medium-long (75–150 <b>
		*tokens</b>); too long dilutes adherence</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">Handles long, detailed 
		prompts extremely well (200+ <b>*tokens</b> often better)</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Negative 
		Prompt</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Very useful; common 
		lists include &quot;blurry, deformed, ugly, low quality, extra limbs&quot;. 
		Negative prompting is also available in <i>Fooocus Enhance</i> for 
		realism and <i>Fooocus Semi Realistic.</i></font></td>
		<td width="548">
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Not supported</font></strong><font FACE="Arial, sans-serif"> 
		— Flux ignores or struggles with negation; use positive rephrasing 
		instead</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Prompt 
		Adherence</font></strong></td>
		<td width="617"><font face="Arial">Good but often requires heavy 
		weighting, styles, and fixes for complex scenes/anatomy</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">Excellent — follows 
		complex instructions, poses, compositions, text rendering far better</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Strengths</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Vast ecosystem (LoRAs, 
		fine-tunes), fast generation, great for stylised/anime (Pony) or realism 
		(Juggernaut)</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">Superior realism, 
		anatomy, hands, text in image, lighting, fewer artifacts; more 
		&quot;opinionated&quot;/cinematic</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">Weaknesses</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Can struggle with 
		exact poses, text, multi-subject scenes without tweak</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">Slower generation 
		(especially dev), higher VRAM needs; less flexible with extreme 
		stylisation without tuning</font></td>
	</tr>
	<tr>
		<td>
		<p CLASS="western"><strong><font FACE="Arial, sans-serif">FooocusPlus 
		Notes</font></strong></td>
		<td width="617">
		<p CLASS="western"><font FACE="Arial, sans-serif">Native support; 
		auto-expands prompts, styles work well, negative prompt effective</font></td>
		<td width="548">
		<p CLASS="western"><font FACE="Arial, sans-serif">The FooocusPlus 
		negative prompt field is often ignored for Flux</font></td>
	</tr>
</table>
<p CLASS="western"><font FACE="Arial, sans-serif">Flux generally outperforms 
SDXL in raw quality and adherence, but SDXL-family models remain faster and more 
customisable via community fine-tunes.</font></p>
<p CLASS="western"><font FACE="Arial, sans-serif"><b>&quot;Fooocus auto-expansion:”</b> 
The Fooocus V2 style. Fooocus V2 works equally well for Flux models, but of 
course it has the potential to overwhelm the prompt or crowd out other styles, 
just as it does in the SDXL case <br>
<i><b>*A beginners note on 'Tokens'</b> - </i></font>
<font SIZE="3" FACE="Google Sans, Arial, sans-serif" COLOR="#0a0a0a"><i>
<span STYLE="font-weight: normal">Instead of reading text word-for-word, AI 
breaks down input (prompts) and output into smaller chunks—such as characters, 
partial words, or full words—known as tokens.</span></i></font></p>
<h3 CLASS="western"><font FACE="Arial, sans-serif">2.Best Practices<br>
Best Practices for SDXL-Based Models (Including Juggernaut XL, Pony, Elsewhere 
etc.)</font></h3>
<p CLASS="western"><font FACE="Arial, sans-serif">These models thrive on 
structured, weighted prompts. In Fooocus, use the prompt box + styles + quality 
sliders.</font></p>
<ul>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm"><strong>
	<font FACE="Arial, sans-serif">Prompt Structure</font></strong><font FACE="Arial, sans-serif"> 
	— Start with subject -- details -- style -- quality.</font><ul>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Example base: &quot;1girl, solo, beautiful 
		woman with long flowing red hair, blue eyes, wearing elegant Victorian 
		dress, standing in misty forest at golden hour, highly detailed, 
		masterpiece&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Add weights for emphasis: 
		&quot;(masterpiece:1.3), (best quality:1.2), intricate details&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">For Juggernaut XL 
		(photo-realism-focused): Use trigger words like &quot;skin textures, detailed 
		skin, realistic, photo-realistic, sharp focus&quot;. Keep first sentence 
		clear and important. Avoid over 75 tokens for best adherence. Include 
		lighting (&quot;soft natural light&quot;, &quot;dramatic shadows&quot;) and perspective 
		(&quot;close-up portrait&quot;).</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">For Pony Diffusion (anime/stylised/furry 
		strong): Use score tags at start/end like<i> </i>
		<span STYLE="font-style: normal"><b>&quot;score_9, score_8_up&quot;</b></span> for 
		quality. Natural language or tags work; longer detailed prompts beat 
		short ones. Emphasise anatomy/actions with verbs (&quot;sitting&quot;, &quot;dynamic 
		pose&quot;) &quot;score_9&quot; etc is included in the Fooocus Pony and Pony Real 
		styles - and in the Pony presets.</font></li>
	</ul>
	</li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm"><strong>
	<font FACE="Arial, sans-serif">Negative Prompt</font></strong><font FACE="Arial, sans-serif"> 
	— Essential. Common effective list: &quot;blurry, lowres, deformed, ugly, mutated 
	hands, extra limbs, poorly drawn face, bad anatomy, watermark, text, 
	signature&quot;</font></li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm"><strong>
	<font FACE="Arial, sans-serif">Tips for Success</font></strong><font FACE="Arial, sans-serif">:</font><ul>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Use Fooocus styles/presets (e.g., 
		&quot;Fooocus V2&quot;, &quot;Cinematic&quot;) to auto-boost.</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Weight important elements: (red hair:1.4)</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Experiment with samplers (Euler a, DPM++ 
		2M Karras) and 20–40 steps.</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">For realism (Juggernaut): Add &quot;raw photo, 
		8k&quot; or artist references sparingly.</font></li>
		<li>
		<p CLASS="western"><font FACE="Arial, sans-serif">For anime/Pony: 
		Include &quot;anime style, detailed background&quot; and avoid realism boosters.</font></li>
<img width="890" height="838" alt="sdxl" src="https://github.com/user-attachments/assets/e7179270-c15e-43b7-9e87-3847ccbe4031" />
	</ul>
	</ul>
<h3 CLASS="western"><font FACE="Arial, sans-serif">## 3. Best Practices<br>
Best Practices for Flux Series Models (Flux.1 dev/schnell/pro, Krea dev in 
Fooocus Plus)</font></h3>
<p CLASS="western"><font FACE="Arial, sans-serif">Flux prefers human-like 
descriptions. Negative prompts are not available at this point so do nothing (or 
harm) — </font><strong><font FACE="Arial, sans-serif">avoid them entirely</font></strong><font FACE="Arial, sans-serif"> 
in FooocusPlus for Flux. Instead, positively describe what you want (or rephrase 
to exclude via inclusion of opposites).</font></p>
<ul>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm"><strong>
	<font FACE="Arial, sans-serif">Prompt Structure</font></strong><font FACE="Arial, sans-serif"> 
	— Write naturally, like describing a scene to a director.</font><ul>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Example: &quot;A cinematic portrait of a young 
		woman with long wavy auburn hair and emerald green eyes, wearing a 
		flowing white dress, standing confidently on a cliff-side at sunset with 
		dramatic golden lighting and ocean waves crashing below, sharp focus, 
		highly detailed, professional photography style&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Be explicit about placement/composition: 
		&quot;foreground: woman facing camera, background: misty mountains, object A 
		in front of object B&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Specify lighting, mood, and angles: 
		&quot;dramatic side lighting&quot;, &quot;low angle shot&quot;, &quot;serene atmosphere&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">For text in image: Flux excels — just 
		include &quot;sign reading 'Welcome' in bold red letters&quot;</font></li>
	</ul>
	</li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm"><strong>
	<font FACE="Arial, sans-serif">Negative Prompt</font></strong><font FACE="Arial, sans-serif"> 
	— Leave blank or ignore the field in FooocusPlus. Rephrase negatives 
	positively:</font><ul>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Instead of &quot;no blur&quot;: &quot;sharp focus, 
		crystal clear details&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Instead of &quot;no extra limbs&quot;: &quot;perfect 
		anatomy, two arms, two legs&quot;</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Avoid &quot;white background&quot; — it often 
		blurs; say &quot;detailed colourful background&quot; instead.</font></li>
	</ul>
	</li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm"><strong>
	<font FACE="Arial, sans-serif">Tips for Success</font></strong><font FACE="Arial, sans-serif">:</font><ul>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Use natural sentences over tags/commas — 
		Flux understands context better.</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Longer, descriptive prompts = better 
		results (no token limit worry like SDXL).</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Flux is &quot;opinionated&quot; (especially Krea 
		dev) — it adds tasteful interpretation; embrace it for cinematic 
		outputs.</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">Settings in Fooocus forks: 15–30 steps 
		typical (schnell faster/lower steps); CFG 3.5–7 (lower for creativity).</font></li>
		<li>
		<p CLASS="western" STYLE="margin-bottom: 0cm">
		<font FACE="Arial, sans-serif">For variants like Z-Image-Turbo: Similar 
		to base Flux but faster — prioritise concise yet descriptive prompts.</font></li>
		<li>
		<p CLASS="western"><font FACE="Arial, sans-serif">Great for realism, 
		complex scenes, hands/text — fewer fixes needed vs SDXL.</font></li>
	</ul>
	<p CLASS="western">
	<img width="890" height="838" alt="flux" src="https://github.com/user-attachments/assets/37042f77-6338-47f0-8303-6f53a5349374" /></li>
</ul>
<h3 CLASS="western" ALIGN="left"><font FACE="Arial, sans-serif">## Final Tips to 
## Succeed Across Models in FooocusPlus</font></h3>
<ul>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm">
	<font FACE="Arial, sans-serif">Start simple, iterate: Generate, tweak 
	prompt, regenerate with same seed for comparison.</font></li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm">
	<font FACE="Arial, sans-serif">Use Fooocus auto-expansion (if enabled) for 
	SDXL — it adds beauty boosters.</font></li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm">
	<font FACE="Arial, sans-serif">For Flux: Rely on prompt alone more; avoid 
	over-relying on styles/LoRAs (support varies).</font></li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm">
	<font FACE="Arial, sans-serif">Test both families: SDXL for speed/customisation, 
	Flux for superior quality/adherence.</font></li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm">
	<font FACE="Arial, sans-serif">Presets are an ideal way to get started, 
	there is a Wiki page
	<a href="https://github.com/DavidDragonsage/FooocusPlus/wiki/Presets-An-Introduction">
	here</a> for your reference and guidance.</font></li>
	<li>
	<p CLASS="western" STYLE="margin-bottom: 0cm">
	<font FACE="Arial, sans-serif">Styles are also another way to improve your 
	image output, you can find more information and demonstrations of Styles, 
	e.g. what they do etc
	<a href="https://github.com/DavidDragonsage/FooocusPlus/wiki/Styles">here</a> 
	at this Wiki page. </font></li>
	<li>
	<p CLASS="western"><font FACE="Arial, sans-serif">Community resources if you 
	get stuck: Ask here at <a href="https://www.facebook.com/groups/fooocus">
	PureFooocus</a>, Check <a href="https://civitai.com/models">Civitai</a> for 
	model-specific example prompts.</font></li>
</ul>
