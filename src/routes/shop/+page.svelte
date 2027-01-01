<script>
	import products from '$lib/products.json';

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

	function formatPrice(price) {
		const formatted = new Intl.NumberFormat('en-US', {
			style: 'currency',
			currency: 'USD'
		}).format(price);

		return formatted;
	}
	let paused = $state(true);

	async function handleSubmit(e) {
		e.preventDefault();
		paused = false;
	}
</script>

<div class="product-grid">
	{#each products as product}
		<a href={`/product/${product.id}`} onclick={handleSubmit} class="product">
			<img src={imageModules[product.image].img.src} alt={product.name} />
			<p>{@html product.name}</p>
			<p>{formatPrice(product.price)}</p>
		</a>
	{/each}
</div>
<video src="/ski-trip-2027.mp4" bind:paused loop playsinline class={{ paused }}>
	<track kind="captions" /></video
>

<style>
	.product-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 2rem;
	}
	.product {
		border: 1px solid lightgrey;
		padding: 0.5rem;
		color: lightgrey;
		text-decoration: none;

		img {
			width: 100%;
			height: auto;
			aspect-ratio: 1/ 1;
		}

		&:hover {
			border-color: white;
			color: white;
			text-decoration: underline;
		}
	}

	video {
		&.paused {
			display: none;
		}

		position: fixed;
		top: 50%;
		left: 50%;
		min-width: 100%;
		min-height: 100%;
		width: auto;
		height: auto;
		transform: translateX(-50%) translateY(-50%);
	}
</style>
