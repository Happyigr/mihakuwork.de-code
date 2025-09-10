<script>
  import { useTask } from "@threlte/core";
  import { GLTF, interactivity } from "@threlte/extras";
  import { Spring } from "svelte/motion";
  import { randFloat } from "three/src/math/MathUtils.js";

  let {
    url,
    pos,
    rot_speed_intern = randFloat(-0.5, 0.5),
    target_scale = 1.5,
  } = $props();

  let rotation = $state(0);
  let scale = new Spring(1);
  let position = $state(pos);

  interactivity();

  useTask((delta) => {
    rotation += delta * rot_speed_intern;
  });
</script>

<GLTF
  {url}
  {position}
  scale={scale.current}
  onpointerenter={() => {
    scale.target = target_scale;
  }}
  onpointerleave={() => {
    scale.target = 1;
  }}
  rotation.y={rotation}
/>
