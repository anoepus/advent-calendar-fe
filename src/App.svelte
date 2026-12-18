<script>
	import { Router, Route } from "svelte-routing";
	import Nav from "./components/Nav/Nav.svelte";
	import Doorpage from "./pages/Doorpage/Doorpage.svelte";
	import Homepage from "./pages/Homepage/Homepage.svelte";
	import Login from "./pages/Login/Login.svelte";

	const url = "";
</script>

<Router {url}>
	<Nav />

	<Route path="/"><Homepage /></Route>
	<Route path="/login"><Login /></Route>
	<Route path="/door/:day" let:params><Doorpage day={params.day} /></Route>
</Router>
