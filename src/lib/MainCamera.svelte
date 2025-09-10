<script lang="ts">
  import { T } from "@threlte/core";

  let position: [x: number, y: number, z: number] = $state([0, 10, 4]);

  function move_to(pos: number[]) {}
</script>

<T.PerspectiveCamera
  makeDefault
  {position}
  oncreate={(ref) => {
    ref.lookAt(0, 0, 0);
  }}
  fov={75}
/>
