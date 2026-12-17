<script>
	import { Router, Route } from "svelte-routing";
	import Doorpage from "./pages/Doorpage/Doorpage.svelte";
	import Homepage from "./pages/Homepage/Homepage.svelte";

	const url = "";
</script>

<Router {url}>
	<Route path="/"><Homepage /></Route>
	<Route path="/door/:day" let:params><Doorpage day={params.day} /></Route>
</Router>
