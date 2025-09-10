<script lang="ts">
  import Planet from "./Planet.svelte";
  import Sun from "./Sun.svelte";
  import Camera from "./MainCamera.svelte";
  import { T, useTask } from "@threlte/core";
  import { Stars } from "@threlte/extras";
  import { Tween } from "svelte/motion";
  import { randFloat } from "three/src/math/MathUtils.js";

  let rot = $state([0.5, 0, 0]);

  const planets = [
    {
      url: "/models/winter.glb",
      pos: [4, 4, 0],
      rot_speed: randFloat(-1.5, 1.5),
    },
    {
      url: "/models/summer.glb",
      pos: [4, -4, 0],
      rot_speed: randFloat(-1.5, 1.5),
    },
    {
      url: "/models/autumn.glb",
      pos: [-4, 4, 0],
      rot_speed: randFloat(-1.5, 1.5),
    },
    {
      url: "/models/spring.glb",
      pos: [-4, 4, 0],
      rot_speed: randFloat(-1.5, 1.5),
    },
  ];

  useTask((delta) => {
    rot = rot.map((val) => {
      return val + delta * 0.15;
    });
  });
</script>

<Camera />
<Sun />
<Stars opacity={0.5} speed={0.1} />

{#each planets as planet}
  <T.Group
    rotation={[
      rot[0] * planet.rot_speed,
      rot[1] * planet.rot_speed,
      rot[2] * planet.rot_speed,
    ]}
  >
    <Planet url={planet.url} pos={planet.pos} />
  </T.Group>
{/each}
