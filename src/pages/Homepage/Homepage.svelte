<script>
	import { onMount } from "svelte";

	import { fetchGet } from "../../util/fetch.js";
	import Door from "../../components/Door/Door.svelte";

	let doors = $state([]);
	let errorMessage = $state("");

	onMount(async () => {
		try {
			const result = await fetchGet("/api/allCalendarDays");

			if (result.error) {
				errorMessage = result.error;
			} else {
				doors = result.calendarDays;
			}
		} catch (error) {
			errorMessage = "Could not reach the server.";
		}
	});
</script>

<fieldset>
	<legend>Calendar</legend>

	{#if errorMessage}
		<p>{errorMessage}</p>
	{/if}

	{#each doors as door (door.door_id)}
		<Door door={door} />
	{/each}
</fieldset>
