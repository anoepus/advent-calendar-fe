<script>
	import { navigate } from "svelte-routing";

	import { fetchPost } from "../../util/fetch.js";
	import { user } from "../../stores/userStore.js";

	let username = $state("");
	let password = $state("");
	let errorMessage = $state("");

	async function handleSubmit(event) {
		// event.preventDefault(); // stops browser from reloading the page on submit
		errorMessage = "";

		try {
			const result = await fetchPost("/auth/login", { username, password });

			if (result.token) {
				user.set({ username, token: result.token });
				navigate("/");
			} else {
				errorMessage = result.error
			}
		} catch (error) {
			errorMessage = "Could not reach the server.";
		}
	}
</script>

<fieldset>
	<legend>Login</legend>

	<form onsubmit={handleSubmit}>
		<label>
			<p>Username</p>
			<input type="text" bind:value={username} required />
		</label>
		<label>
			<p>Password</p>
			<input type="password" bind:value={password} required />
		</label>
		<br />
		<button type="submit">Login</button>
	</form>

	{#if errorMessage}
		<p>{errorMessage}</p>
	{/if}
</fieldset>
