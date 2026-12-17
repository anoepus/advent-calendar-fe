<script>
	import { Link } from "svelte-routing";

	const { door } = $props();
</script>

<Link to={"/door/" + door.door_id}>
	<fieldset>
		<h2>{door.door_id}</h2>
	</fieldset>
</Link>
