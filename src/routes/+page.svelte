<script>
	import { getRemainingTime } from '$lib/remainingTime';

	const eventDate = new Date('2027-01-25T16:00:00.000-06:00');

	let remainingTime = $state(getRemainingTime(eventDate));

	setInterval(() => {
		remainingTime = getRemainingTime(eventDate);
	}, 1000);
</script>

<div>
	<enhanced:img class="album" src="$lib/assets/2027/album.jpg" fetchpriority="high" alt="" />
	<p><span>{remainingTime.days}</span><span>days</span></p>
	<p><span>{remainingTime.hours}</span><span>hours</span></p>
	<p><span>{remainingTime.minutes}</span><span>minutes</span></p>
	<p><span>{remainingTime.seconds}</span><span>seconds</span></p>
</div>

<style>
	p {
		font-size: 36px;
		margin: 0;
		display: grid;
		grid-template-columns: 55px 1fr;
	}

	.album {
		width: 100%;
		height: auto;
		margin-bottom: 2rem;
	}
</style>
