<script>
	import { onMount } from "svelte";

	import { fetchGet } from "../../util/fetch.js";

	const { day } = $props(); //deconstruct day variable

	let door = $state(null);
	let errorMessage = $state("");

	onMount(async () => {
		try {
			const result = await fetchGet("/api/calendarDays/" + day);

			if (result.error) {
				errorMessage = result.error;
			} else {
				door = result.calendarDayInfo;
			}
		} catch (error) {
			errorMessage = "Could not reach the server.";
		}
	});
</script>

<fieldset>
	<legend>Door {day}</legend>

	{#if errorMessage}
		<p>{errorMessage}</p>
	{:else if door}
		<h3>{door.name}</h3>
		<a href={door.url} target="_blank" rel="noopener noreferrer">{door.url}</a>
	{:else}
		<p>Loading...</p>
	{/if}
</fieldset>