<script lang="ts">
	import { onMount } from 'svelte';

	// Public Web3Forms key; it only allows sending to the owner's inbox.
	const ACCESS_KEY = 'dbf9a7ed-056b-4bec-8a84-dff6e8ae3948';
	const REDIRECT_URL = 'https://orbanlevi.hu/feedback/thanks';

	let form: HTMLFormElement;
	let captchaBox: HTMLDivElement;
	let captchaError = '';

	onMount(() => {
		// Match the hCaptcha widget to the page theme and width before it renders.
		if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
			captchaBox.dataset.theme = 'dark';
		}
		if (window.matchMedia('(max-width: 360px)').matches) {
			captchaBox.dataset.size = 'compact';
		}
		// Web3Forms' hosted hCaptcha loader (docs: spam-protection/hcaptcha).
		const script = document.createElement('script');
		script.src = 'https://web3forms.com/client/script.js';
		script.async = true;
		script.defer = true;
		document.body.appendChild(script);
		return () => script.remove();
	});

	// Web3Forms' recommended guard: don't post until the captcha is solved.
	// Also block when the widget never loaded (e.g. an ad-blocker), because
	// Web3Forms would reject the post and the answers could be lost.
	function onSubmit(event: SubmitEvent) {
		const response = form.querySelector<HTMLTextAreaElement>('textarea[name=h-captcha-response]');
		if (!response?.value) {
			event.preventDefault();
			captchaError = response
				? 'Please complete the “I am human” check before sending.'
				: 'The “I am human” check hasn’t loaded. Please allow hcaptcha.com or reload the page, then send again. Your answers stay on this page.';
			captchaBox.scrollIntoView({ block: 'center' });
			return;
		}
		captchaError = '';
	}
</script>

<svelte:head>
	<title>Feedback 2026 · Levente Orban</title>
	<meta name="description" content="Anonymous year-end feedback for Levente Orban." />
</svelte:head>

<h1>Feedback</h1>

<p>
	I'd love your honest feedback on working with me this year. It's anonymous: no names, no tracking.
	Takes ~3 minutes. Write however you like.
</p>

<form
	bind:this={form}
	class="feedback-form"
	action="https://api.web3forms.com/submit"
	method="POST"
	on:submit={onSubmit}
>
	<input type="hidden" name="access_key" value={ACCESS_KEY} />
	<input type="hidden" name="subject" value="Feedback 2026" />
	<input type="hidden" name="from_name" value="Feedback form" />
	<input type="hidden" name="redirect" value={REDIRECT_URL} />
	<!-- Honeypot: humans never see or tick this. -->
	<input
		type="checkbox"
		name="botcheck"
		class="hidden"
		style="display:none"
		tabindex="-1"
		autocomplete="off"
	/>

	<div class="field">
		<label for="q1"> 1. One word that describes working with me this year? </label>
		<input id="q1" type="text" name="1. One word" maxlength="60" autocomplete="off" />
	</div>

	<div class="field">
		<label for="q2"> 2. A moment this year when I was most helpful to you? </label>
		<textarea id="q2" name="2. Most helpful moment" rows="4"></textarea>
	</div>

	<div class="field">
		<label for="q3">
			3. One thing I should keep doing.<span class="req" aria-hidden="true">&nbsp;*</span>
		</label>
		<textarea id="q3" name="3. Keep doing" rows="4" required></textarea>
	</div>

	<div class="field">
		<label for="q4">
			4. One thing I should do less of, or stop.<span class="req" aria-hidden="true">&nbsp;*</span>
		</label>
		<textarea id="q4" name="4. Do less of or stop" rows="4" required></textarea>
	</div>

	<div class="field">
		<label for="q5">
			5. One thing I should start doing in 2027.<span class="req" aria-hidden="true">&nbsp;*</span>
		</label>
		<textarea id="q5" name="5. Start doing in 2027" rows="4" required></textarea>
	</div>

	<div class="field">
		<label for="q6"> 6. Anything you've wanted to tell me but haven't? </label>
		<textarea id="q6" name="6. Wanted to tell me" rows="7"></textarea>
	</div>

	<div class="field captcha">
		<div bind:this={captchaBox} class="h-captcha" data-captcha="true"></div>
		<p class="error" role="alert">{captchaError}</p>
	</div>

	<button type="submit" class="submit">Send</button>
</form>

<style>
	.feedback-form {
		margin-top: 32px;
		display: grid;
		gap: 28px;
	}

	.field {
		display: grid;
		gap: 8px;
		margin: 0;
		padding: 0;
		border: 0;
		min-width: 0;
	}

	label {
		font-size: 16px;
		font-weight: 600;
		line-height: 1.5;
		color: var(--text);
		padding: 0;
	}

	/* Visual marker only; the `required` attribute tells assistive tech. */
	.req {
		color: var(--error);
		font-weight: 700;
	}

	input[type='text'],
	textarea {
		width: 100%;
		font: inherit;
		/* 16px+ stops iOS Safari from zooming on focus. */
		font-size: 16px;
		line-height: 1.6;
		color: var(--text);
		background: var(--bg);
		border: 1px solid var(--field-border);
		border-radius: 6px;
		padding: 10px 12px;
	}
	textarea {
		resize: vertical;
		min-height: 96px;
	}
	input[type='text']:focus-visible,
	textarea:focus-visible {
		outline: 3px solid var(--focus);
		outline-offset: 1px;
		border-color: var(--focus);
	}

	.captcha {
		min-height: 78px;
	}
	.error {
		color: var(--error);
		font-weight: 600;
		font-size: 15px;
		margin: 0;
	}

	.submit {
		justify-self: start;
		min-height: 48px;
		padding: 12px 22px;
		border: 0;
		border-radius: 6px;
		background: var(--button-bg);
		color: var(--button-text);
		font: inherit;
		font-size: 16px;
		font-weight: 600;
		cursor: pointer;
	}
	.submit:hover {
		background: var(--button-hover);
	}
	.submit:focus-visible {
		outline: 3px solid var(--focus);
		outline-offset: 3px;
	}

	@media (max-width: 420px) {
		.submit {
			justify-self: stretch;
		}
	}
</style>
