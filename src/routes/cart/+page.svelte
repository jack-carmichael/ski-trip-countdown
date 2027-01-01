<script>
	import products from '$lib/products.json';
	import { cart } from '$lib/cart.svelte.js';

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

	/** @type {Record<string, any>} */
	const productIDsToProduct = {};

	products.forEach((product) => {
		if (!product.sizes) {
			productIDsToProduct[product.id] = {
				name: product.name,
				price: product.price,
				image: product.image
			};
			return;
		}

		product.sizes?.forEach((size) => {
			productIDsToProduct[size.id] = {
				name: product.name,
				price: product.price,
				image: product.image,
				size: size.text
			};
		});
	});

	const cartItems = $derived.by(() => {
		/** @type {Record<string, any>} */
		const result = {};

		cart.forEach((cartItemID) => {
			if (!result[cartItemID]) {
				result[cartItemID] = { ...productIDsToProduct[cartItemID], count: 1 };
				return;
			}

			result[cartItemID].count += 1;
		});

		return result;
	});

	const subtotal = $derived.by(() => {
		let subtotal = 0;
		Object.entries(cartItems).forEach(([id, item]) => {
			subtotal += item.count * item.price;
		});
		return new Intl.NumberFormat('en-US', {
			style: 'currency',
			currency: 'USD'
		}).format(subtotal);
	});

	function handleRemoveItem(key) {
		const index = cart.lastIndexOf(key);

		if (index !== -1) {
			cart.splice(index, 1);
		}
	}

	function handleAddItem(key) {
		cart.push(key);
	}

	function getTotalPrice(price, count) {
		const formatted = new Intl.NumberFormat('en-US', {
			style: 'currency',
			currency: 'USD'
		}).format(price * count);

		return formatted;
	}

	let paused = $state(true);
	let loading = $state(false);

	const simulateLag = (minMs = 200, maxMs = 1500) => {
		const delay = Math.floor(Math.random() * (maxMs - minMs + 1)) + minMs;
		return new Promise((resolve) => setTimeout(resolve, delay));
	};

	async function handleSubmit() {
		loading = true;
		await simulateLag();
		loading = false;
		paused = false;
	}
</script>

{#if !Object.keys(cartItems).length}
	<p>Cart empty</p>
{:else}
	{#each Object.entries(cartItems) as [key, product] (key)}
		<div class="cartItem">
			<img src={imageModules[product.image].img.src} alt={product.name} />
			<div class="right-panel">
				<p>{@html product.name}</p>
				<p>{product.size}</p>
				<div class="footer">
					<div class="actions">
						<button onclick={() => handleRemoveItem(key)}>-</button>
						<span>{product.count}</span>
						<button onclick={() => handleAddItem(key)}>+</button>
					</div>
					<p class="total-price">{getTotalPrice(product.price, product.count)}</p>
				</div>
			</div>
		</div>
	{/each}
	<div class="checkout">
		<p><span>Subtotal</span><span>{subtotal}</span></p>
		<button
			onclick={() => {
				handleSubmit();
			}}
			disabled={loading}>{loading ? 'Rolling...' : 'Checkout'}</button
		>
	</div>
{/if}

<video src="/ski-trip-2027.mp4" bind:paused loop playsinline class={{ paused }}>
	<track kind="captions" /></video
>

<style>
	img {
		width: 100%;
		height: auto;
	}
	.cartItem {
		display: grid;
		grid-template-columns: 25% 1fr;
		gap: 1rem;
		border: 1px solid lightgray;
		padding: 1rem;
		margin-bottom: 1rem;
	}

	.right-panel {
		display: flex;
		flex-direction: column;

		p {
			margin: 0 0 0.5rem;
		}
	}

	.footer {
		display: flex;
		justify-content: space-between;
		width: 100%;
		margin-top: auto;
	}

	.actions {
		button {
			background: none;
			border: 1px solid lightgray;
			color: white;
			cursor: pointer;
		}
	}

	.total-price {
		margin: 0 0 0 auto;
	}

	.checkout {
		p {
			font-size: 1.5rem;
			display: flex;
			justify-content: space-between;
		}

		button {
			background: lightgray;
			color: black;
			cursor: pointer;
			padding: 0.5rem 1rem;
			width: 100%;

			&:hover:not(:disabled) {
				background: rgb(233, 233, 233);
			}

			&:disabled {
				cursor: auto;
				background: rgb(104, 104, 104);
			}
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
