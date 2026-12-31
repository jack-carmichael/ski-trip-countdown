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
</script>

<h1>Merch</h1>
<div class="product-grid">
	{#each products as product}
		<a href={`/product/${product.id}`} class="product">
			<img src={imageModules[product.image].img.src} alt={product.name} />
			<p>{product.name}</p>
			<p>{formatPrice(product.price)}</p>
		</a>
	{/each}
</div>

<style>
	.product-grid {
		display: grid;
		grid-template-columns: 1fr;
		gap: 2rem;

		@media screen and (min-width: 520px) {
			grid-template-columns: 1fr 1fr;
		}
	}
	.product {
		border: 1px solid lightgrey;
		padding: 0.5rem;
		color: lightgrey;
		text-decoration: none;

		img {
			width: 100%;
			height: auto;
		}

		&:hover {
			border-color: white;
			color: white;
			text-decoration: underline;
		}
	}
</style>
