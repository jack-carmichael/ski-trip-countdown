<script>
	import products from '$lib/products.json';
	import { cart } from '$lib/cart.svelte.js';

	import { error } from '@sveltejs/kit';

	/** @type {import('./$types').PageProps} */
	let { params } = $props();

	const product = products.find((p) => p.id === params.id);

	if (!product) {
		error(404, 'Page not found');
	}

	// Import all images in the folder as enhanced modules
	/** @type {Record<string, import('@sveltejs/enhanced-img').Picture>} */
	const imageModules = import.meta.glob(
		'/src/lib/assets/products/*.{avif,gif,heif,jpeg,jpg,png,tiff,webp}',
		{
			eager: true,
			query: { enhanced: true },
			import: 'default'
		}
	);

	let selected = $state();
	let loading = $state(false);
	const simulateLag = (minMs = 200, maxMs = 1500) => {
		const delay = Math.floor(Math.random() * (maxMs - minMs + 1)) + minMs;
		return new Promise((resolve) => setTimeout(resolve, delay));
	};
	async function handleSubmit(e) {
		e.preventDefault();
		loading = true;
		await simulateLag();
		loading = false;
		if (selected) {
			cart.push(selected.id);
		} else {
			cart.push(product.id);
		}
	}
</script>

<img src={imageModules[product.image].img.src} alt={product.name} />
<h1>{@html product.name}</h1>
<h2>${product.price}</h2>
{#if product.sizes}
	<form onsubmit={handleSubmit}>
		<select bind:value={selected}>
			<option disabled selected value="">Select size</option>
			{#each product.sizes as size}
				<option value={size}>
					{size.text}
				</option>
			{/each}
		</select>
		<button disabled={!selected || loading} type="submit"
			>{loading ? 'Adding...' : 'Add to cart'}</button
		>
	</form>
{:else}
	<form onsubmit={handleSubmit}>
		<button type="submit" disabled={loading}>{loading ? 'Adding...' : 'Add to cart'}</button>
	</form>
{/if}

<div>
	<div>
		<p>Items shipping to US and Canada only</p>
	</div>
	{#each product.details as detail, i}
		<details open={i === 0}>
			<summary>{detail.summary}</summary>
			{@html detail.html}
		</details>
	{/each}
</div>

<style>
	img {
		width: 100%;
		max-width: 350px;
		height: auto;
	}

	form {
		display: grid;
		grid-template-columns: 33% 33%;
		gap: 1rem;
	}

	select {
		background: none;
		border: 1px solid lightgray;
		color: lightgray;
		padding: 0.5rem 1rem;
		cursor: pointer;
	}

	summary {
		cursor: pointer;
	}

	button {
		background: lightgray;
		color: black;
		cursor: pointer;
		padding: 0.5rem 1rem;

		&:hover:not(:disabled) {
			background: rgb(233, 233, 233);
		}

		&:disabled {
			cursor: auto;
			background: rgb(104, 104, 104);
		}
	}
</style>
