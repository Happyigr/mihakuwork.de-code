<script>
  import { Canvas } from "@threlte/core";
  import TopBar from "./lib/TopBar.svelte";
  import Planets from "./lib/Planets.svelte";
</script>

<TopBar />

<div style="position: fixed; top: 0; left: 0; height: 100%; width: 100%">
  <Canvas>
    <Planets />
  </Canvas>
</div>
<div style="height: 4000px;"></div>
