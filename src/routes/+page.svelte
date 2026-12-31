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
	<p class="countdown">
		<span>{remainingTime.days}</span>
		<span>{remainingTime.hours}</span>
		<span>{remainingTime.minutes} </span>
		<span>{remainingTime.seconds}</span>
	</p>
</div>

<style>
	.countdown {
		font-size: 36px;
	}

	.album {
		width: 100%;
		height: auto;
	}
</style>
