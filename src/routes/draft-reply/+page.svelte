<script lang="ts">
	import { onDestroy } from 'svelte';
	import AnimatedShaderBackground from '$lib/components/AnimatedShaderBackground.svelte';

	const NOTICE_TYPES = [
		'Section 143(1) Intimation',
		'Section 148 Reassessment',
		'GST ASMT-10',
		'Section 139(9) Defective Return',
		'Other'
	];

	const LOADING_STEPS = [
		'Reading notice…',
		'Identifying discrepancies…',
		'Retrieving relevant provisions…',
		'Drafting reply…'
	];

	let noticeType = $state(NOTICE_TYPES[0]);
	let noticeText = $state('');
	let pan = $state('');
	let assessmentYear = $state('');
	let noticeDate = $state('');

	let loading = $state(false);
	let loadingStepIndex = $state(0);
	let loadingInterval: ReturnType<typeof setInterval> | null = $state(null);

	let result: {
		isValidNotice: boolean;
		rejectionReason: string | null;
		noticeSummary: string;
		draftText: string;
		citations: { text: string; confidence: 'high' | 'medium' | 'low' }[];
		wordCount: number;
	} | null = $state(null);

	let errorMsg = $state('');
	let copied = $state(false);

	// Simple client-side free-draft cap. Replace with real auth/DB later.
	const FREE_DRAFT_LIMIT = 1;
	let draftsUsed = $state(0);
	let emailGateOpen = $state(false);
	let email = $state('');
	let emailSubmitted = $state(false);

	if (typeof window !== 'undefined') {
		draftsUsed = Number(window.localStorage.getItem('ledra_drafts_used') || '0');
	}

	function startLoadingAnimation() {
		loadingStepIndex = 0;
		loadingInterval = setInterval(() => {
			if (loadingStepIndex < LOADING_STEPS.length - 1) {
				loadingStepIndex += 1;
			}
		}, 1100);
	}

	function stopLoadingAnimation() {
		if (loadingInterval) clearInterval(loadingInterval);
		loadingInterval = null;
	}

	onDestroy(stopLoadingAnimation);

	async function handleDraft() {
		errorMsg = '';
		result = null;

		if (draftsUsed >= FREE_DRAFT_LIMIT && !emailSubmitted) {
			emailGateOpen = true;
			return;
		}

		if (noticeText.trim().length < 20) {
			errorMsg = 'Please paste the full notice text before drafting.';
			return;
		}

		loading = true;
		startLoadingAnimation();

		try {
			const res = await fetch('/api/draft-reply', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({ noticeType, noticeText, pan, assessmentYear, noticeDate })
			});
			const data = await res.json();

			if (!res.ok) {
				errorMsg = data.error || 'Something went wrong. Please try again.';
			} else {
				result = data;
				if (result?.isValidNotice) {
					draftsUsed += 1;
					if (typeof localStorage !== 'undefined') {
						localStorage.setItem('ledra_drafts_used', String(draftsUsed));
					}
				}
			}
		} catch (e) {
			errorMsg = 'Network error. Please check your connection and try again.';
		} finally {
			loading = false;
			stopLoadingAnimation();
		}
	}

	function copyDraft() {
		if (!result?.draftText) return;
		navigator.clipboard.writeText(result.draftText);
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}

	function downloadDraft() {
		if (!result?.draftText) return;
		// .doc via HTML — opens cleanly in Word without needing a docx library.
		const html = `<html><head><meta charset="utf-8"></head><body><pre style="font-family:Calibri,Arial,sans-serif; white-space: pre-wrap; font-size:12pt;">${escapeHtml(
			result.draftText
		)}</pre></body></html>`;
		const blob = new Blob([html], { type: 'application/msword' });
		const url = URL.createObjectURL(blob);
		const a = document.createElement('a');
		a.href = url;
		a.download = `Reply_${noticeType.replace(/[^a-z0-9]+/gi, '_')}.doc`;
		a.click();
		URL.revokeObjectURL(url);
	}

	function escapeHtml(str: string) {
		return str
			.replace(/&/g, '&amp;')
			.replace(/</g, '&lt;')
			.replace(/>/g, '&gt;');
	}

	async function submitEmail() {
		if (!email.includes('@')) return;
		
		try {
			const res = await fetch('/api/waitlist', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({ email, noticeType })
			});

			if (res.ok) {
				emailSubmitted = true;
				emailGateOpen = false;
				handleDraft();
			} else {
				const data = await res.json();
				errorMsg = data.error || 'Failed to save email. Please try again.';
			}
		} catch (err) {
			errorMsg = 'Network error while saving email.';
		}
	}

	function autoResize(node: HTMLTextAreaElement) {
		const resize = () => {
			node.style.height = 'auto';
			node.style.height = node.scrollHeight + 'px';
		};
		node.addEventListener('input', resize);
		setTimeout(resize, 0);
		return {
			destroy() {
				node.removeEventListener('input', resize);
			}
		};
	}
</script>

<svelte:head>
	<title>Draft a Reply to Your IT Notice — Ledra</title>
</svelte:head>

<AnimatedShaderBackground>
<div class="page" style="position: relative; z-index: 10; background: transparent; height: 100vh; overflow-y: auto;">
	<nav>
		<a href="/" class="nav-logo">Ledra</a>
		<ul class="nav-links">
			<li><a href="/#features">Features</a></li>
			<li><a href="/#benefits">Benefits</a></li>
			<li><a href="/#pricing">Pricing</a></li>
		</ul>
		<a href="/" class="nav-cta">Back to Ledra</a>
	</nav>

	<main class="wrap">
		<header class="page-header">
			<span class="eyebrow">
				<span class="eyebrow-dot"></span>
				Compliance · ITD Notice Replies
			</span>
			<h1>Draft a Reply to Your IT Notice</h1>
			<p class="subhead">Paste your notice, get a structured draft with citations in minutes.</p>
		</header>

		<section class="panel">
			<div class="field-group">
				<label class="field-label" for="notice-type-tabs">Notice type</label>
				<div class="tabs" id="notice-type-tabs">
					{#each NOTICE_TYPES as type}
						<button
							class="tab"
							class:active={noticeType === type}
							onclick={() => (noticeType = type)}
						>
							{type}
						</button>
					{/each}
				</div>
			</div>

			<div class="field-group">
				<label class="field-label" for="notice-text">Notice text</label>
				<textarea
					id="notice-text"
					bind:value={noticeText}
					placeholder="Paste the full text of the notice here…"
					rows="10"
				></textarea>
			</div>

			<div class="meta-fields">
				<div class="field-group">
					<label class="field-label" for="pan">PAN <span class="optional">(optional)</span></label>
					<input id="pan" bind:value={pan} placeholder="AACCA1234D" />
				</div>
				<div class="field-group">
					<label class="field-label" for="ay">Assessment Year <span class="optional">(optional)</span></label>
					<input id="ay" bind:value={assessmentYear} placeholder="2024-25" />
				</div>
				<div class="field-group">
					<label class="field-label" for="nd">Notice Date <span class="optional">(optional)</span></label>
					<input id="nd" bind:value={noticeDate} placeholder="DD/MM/YYYY" />
				</div>
			</div>

			{#if errorMsg}
				<p class="error-text">{errorMsg}</p>
			{/if}

			<button class="draft-btn" onclick={handleDraft} disabled={loading}>
				{loading ? 'Drafting…' : 'Draft Reply'}
			</button>
		</section>

		{#if loading}
			<section class="panel loading-panel">
				<ul class="loading-steps">
					{#each LOADING_STEPS as step, i}
						<li class:done={i < loadingStepIndex} class:active={i === loadingStepIndex}>
							<span class="step-dot"></span>
							{step}
						</li>
					{/each}
				</ul>
			</section>
		{/if}

		{#if result && !loading}
			{#if !result.isValidNotice}
				<section class="panel">
					<p class="reject-text">
						{result.rejectionReason || "This doesn't look like a tax notice. Please paste the full notice text and try again."}
					</p>
				</section>
			{:else}
				<section class="panel output-panel">
					<div class="output-header">
						<div class="mac-dots">
							<span></span><span></span><span></span>
						</div>
						<span class="filename">Reply_{noticeType.replace(/[^a-zA-Z0-9]+/g, '_')}.doc</span>
						<span class="status-pill">AI Draft</span>
					</div>

					{#if result.noticeSummary}
						<p class="notice-summary"><strong>Summary:</strong> {result.noticeSummary}</p>
					{/if}

					<textarea 
						class="draft-text" 
						bind:value={result.draftText} 
						use:autoResize
					></textarea>

					{#if result.citations?.length}
						<div class="citations">
							<h3>Citations used</h3>
							<ul>
								{#each result.citations as c}
									<li>
										<span class="citation-text">{c.text}</span>
										{#if c.confidence !== 'high'}
											<span class="warn-badge">⚠ Verify before filing</span>
										{/if}
									</li>
								{/each}
							</ul>
						</div>
					{/if}

					<div class="action-bar">
						<button class="action-btn" onclick={copyDraft}>{copied ? 'Copied ✓' : 'Copy'}</button>
						<button class="action-btn" onclick={downloadDraft}>Download .doc</button>
						<button class="action-btn" onclick={handleDraft}>Regenerate</button>
					</div>

					<p class="footer-meta">
						AI generated — {result.wordCount} words, {result.citations?.length || 0} citation(s) cited
					</p>
				</section>
			{/if}
		{/if}

		<p class="disclaimer">
			Ledra generated draft for professional review. Not a substitute for legal or tax advice —
			verify all facts and citations before filing.
		</p>
	</main>

	{#if emailGateOpen}
		<div class="modal-backdrop">
			<div class="modal">
				<h2>Get unlimited drafts</h2>
				<p>You've used your free draft. Enter your email to keep drafting and join the Ledra waitlist.</p>
				<input type="email" bind:value={email} placeholder="you@firm.com" />
				<button class="draft-btn" onclick={submitEmail}>Continue</button>
				<button class="dismiss-btn" onclick={() => (emailGateOpen = false)}>Not now</button>
			</div>
		</div>
	{/if}
</div>
</AnimatedShaderBackground>

<style>
	:root {
		--bg: #000000;
		--bg1: #080808;
		--bg2: #0d0d0d;
		--bg3: #111111;
		--border: rgba(255, 255, 255, 0.06);
		--border2: rgba(255, 255, 255, 0.11);
		--text: #f5f5f7;
		--muted: #6e6e73;
		--muted2: #48484c;
		--white: #ffffff;
		--accent: #ffffff;
		--green: #34d399;
		--amber: #fbbf24;
	}

	* {
		box-sizing: border-box;
	}

	.page {
		background: var(--bg);
		color: var(--text);
		font-family: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'SF Pro Text',
			'Helvetica Neue', Arial, sans-serif;
		min-height: 100vh;
		font-size: 17px;
		line-height: 1.6;
	}

	nav {
		position: sticky;
		top: 0;
		z-index: 200;
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0 48px;
		height: 60px;
		background: rgba(0, 0, 0, 0.72);
		backdrop-filter: saturate(180%) blur(24px);
		border-bottom: 1px solid var(--border);
	}

	.nav-logo {
		font-size: 17px;
		font-weight: 600;
		color: var(--white);
		text-decoration: none;
		letter-spacing: -0.01em;
	}

	.nav-links {
		display: flex;
		gap: 36px;
		list-style: none;
		margin: 0;
		padding: 0;
	}

	.nav-links a {
		font-size: 14px;
		color: var(--muted);
		text-decoration: none;
		letter-spacing: -0.01em;
	}
	.nav-links a:hover {
		color: var(--white);
	}

	.nav-cta {
		padding: 8px 18px;
		background: var(--white);
		color: #000;
		border-radius: 980px;
		font-size: 13px;
		font-weight: 600;
		text-decoration: none;
		letter-spacing: -0.01em;
	}

	.wrap {
		max-width: 860px;
		margin: 0 auto;
		padding: 64px 24px 100px;
	}

	.page-header {
		text-align: center;
		margin-bottom: 40px;
	}

	.eyebrow {
		display: inline-flex;
		align-items: center;
		gap: 7px;
		font-size: 12px;
		font-weight: 500;
		letter-spacing: 0.05em;
		text-transform: uppercase;
		color: var(--muted);
		margin-bottom: 20px;
	}

	.eyebrow-dot {
		width: 5px;
		height: 5px;
		border-radius: 50%;
		background: var(--green);
	}

	h1 {
		font-size: 40px;
		font-weight: 600;
		letter-spacing: -0.02em;
		margin-bottom: 12px;
	}

	.subhead {
		color: var(--muted);
		font-size: 17px;
	}

	.panel {
		background: var(--bg2);
		border: 1px solid var(--border);
		border-radius: 16px;
		padding: 28px;
		margin-bottom: 24px;
	}

	.field-group {
		margin-bottom: 20px;
	}

	.field-label {
		display: block;
		font-size: 13px;
		font-weight: 500;
		color: var(--muted);
		margin-bottom: 10px;
		letter-spacing: -0.01em;
	}

	.optional {
		color: var(--muted2);
		font-weight: 400;
	}

	.tabs {
		display: flex;
		flex-wrap: wrap;
		gap: 8px;
	}

	.tab {
		background: var(--bg3);
		border: 1px solid var(--border2);
		color: var(--muted);
		padding: 8px 14px;
		border-radius: 980px;
		font-size: 13px;
		cursor: pointer;
		transition: all 0.15s;
	}
	.tab:hover {
		color: var(--text);
	}
	.tab.active {
		background: var(--white);
		color: #000;
		border-color: var(--white);
		font-weight: 600;
	}

	textarea,
	input {
		width: 100%;
		background: var(--bg3);
		border: 1px solid var(--border2);
		border-radius: 10px;
		padding: 14px;
		color: var(--text);
		font-family: inherit;
		font-size: 14px;
		resize: vertical;
	}
	textarea:focus,
	input:focus {
		outline: none;
		border-color: var(--muted);
	}
	textarea::placeholder,
	input::placeholder {
		color: var(--muted2);
	}

	.meta-fields {
		display: grid;
		grid-template-columns: 1fr 1fr 1fr;
		gap: 16px;
		margin-bottom: 20px;
	}

	.draft-btn {
		width: 100%;
		background: var(--white);
		color: #000;
		border: none;
		border-radius: 980px;
		padding: 14px;
		font-size: 15px;
		font-weight: 600;
		cursor: pointer;
		transition: opacity 0.2s;
	}
	.draft-btn:hover {
		opacity: 0.85;
	}
	.draft-btn:disabled {
		opacity: 0.5;
		cursor: not-allowed;
	}

	.error-text {
		color: #f87171;
		font-size: 13px;
		margin-bottom: 12px;
	}

	.reject-text {
		color: var(--amber);
		font-size: 15px;
	}

	.loading-panel {
		padding: 24px 28px;
	}

	.loading-steps {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 12px;
	}

	.loading-steps li {
		display: flex;
		align-items: center;
		gap: 10px;
		font-size: 14px;
		color: var(--muted2);
		transition: color 0.2s;
	}
	.loading-steps li.active {
		color: var(--text);
	}
	.loading-steps li.done {
		color: var(--muted);
	}

	.step-dot {
		width: 6px;
		height: 6px;
		border-radius: 50%;
		background: var(--muted2);
	}
	.loading-steps li.active .step-dot {
		background: var(--green);
		box-shadow: 0 0 6px var(--green);
	}
	.loading-steps li.done .step-dot {
		background: var(--muted);
	}

	.output-panel {
		padding: 0;
		overflow: hidden;
	}

	.output-header {
		display: flex;
		align-items: center;
		gap: 12px;
		padding: 14px 20px;
		background: var(--bg3);
		border-bottom: 1px solid var(--border);
	}

	.mac-dots {
		display: flex;
		gap: 6px;
	}
	.mac-dots span {
		width: 10px;
		height: 10px;
		border-radius: 50%;
		background: var(--muted2);
	}

	.filename {
		font-size: 13px;
		color: var(--muted);
		flex: 1;
	}

	.status-pill {
		font-size: 11px;
		font-weight: 600;
		background: rgba(52, 211, 153, 0.12);
		color: var(--green);
		padding: 4px 10px;
		border-radius: 980px;
	}

	.notice-summary {
		padding: 16px 20px 0;
		font-size: 13px;
		color: var(--muted);
	}

	.draft-text {
		white-space: pre-wrap;
		font-family: 'SF Mono', Menlo, monospace;
		font-size: 13px;
		line-height: 1.7;
		color: var(--text);
		padding: 20px;
		margin: 0;
		width: 100%;
		background: transparent;
		border: 1px solid transparent;
		border-radius: 8px;
		resize: none;
		overflow: hidden;
		display: block;
		transition: border-color 0.2s;
	}
	.draft-text:focus {
		outline: none;
		border-color: var(--border2);
	}

	.citations {
		padding: 0 20px 20px;
	}
	.citations h3 {
		font-size: 12px;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		color: var(--muted);
		margin-bottom: 10px;
	}
	.citations ul {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
		gap: 8px;
	}
	.citations li {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
		font-size: 13px;
		background: var(--bg3);
		border: 1px solid var(--border);
		border-radius: 8px;
		padding: 10px 14px;
	}
	.citation-text {
		color: var(--text);
	}
	.warn-badge {
		font-size: 11px;
		color: var(--amber);
		white-space: nowrap;
	}

	.action-bar {
		display: flex;
		gap: 10px;
		padding: 0 20px 20px;
	}
	.action-btn {
		background: var(--bg3);
		border: 1px solid var(--border2);
		color: var(--text);
		padding: 10px 16px;
		border-radius: 980px;
		font-size: 13px;
		font-weight: 500;
		cursor: pointer;
	}
	.action-btn:hover {
		border-color: var(--muted);
	}

	.footer-meta {
		padding: 0 20px 18px;
		font-size: 12px;
		color: var(--muted2);
	}

	.disclaimer {
		text-align: center;
		font-size: 12px;
		color: var(--muted2);
		margin-top: 32px;
		line-height: 1.6;
	}

	.modal-backdrop {
		position: fixed;
		inset: 0;
		background: rgba(0, 0, 0, 0.7);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 300;
	}

	.modal {
		background: var(--bg2);
		border: 1px solid var(--border2);
		border-radius: 16px;
		padding: 32px;
		width: 90%;
		max-width: 400px;
	}
	.modal h2 {
		font-size: 20px;
		margin-bottom: 10px;
	}
	.modal p {
		color: var(--muted);
		font-size: 14px;
		margin-bottom: 20px;
	}
	.modal input {
		margin-bottom: 14px;
	}

	.dismiss-btn {
		width: 100%;
		background: none;
		border: none;
		color: var(--muted);
		font-size: 13px;
		padding: 10px;
		cursor: pointer;
		margin-top: 6px;
	}
	.dismiss-btn:hover {
		color: var(--text);
	}

	@media (max-width: 640px) {
		nav {
			padding: 0 20px;
		}
		.nav-links {
			display: none;
		}
		h1 {
			font-size: 28px;
		}
		.meta-fields {
			grid-template-columns: 1fr;
		}
	}
</style>
