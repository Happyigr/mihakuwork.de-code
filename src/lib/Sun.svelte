<script>
  import { T } from "@threlte/core";
</script>

<T.PointLight position={[0, 0, 0]} intensity={200} />
<T.Mesh position={[0, 0, 0]}>
  <T.SphereGeometry args={[1, 32, 32]} />
  <T.MeshStandardMaterial
    color="gold"
    emissive="gold"
    emissiveIntensity={2}
    roughness={0.1}
    metalness={0.3}
  />
</T.Mesh>
