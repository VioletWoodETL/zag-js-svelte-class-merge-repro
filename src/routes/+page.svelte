<script lang="ts">
  import Reproduction from "$lib/Reproduction.svelte";
</script>

<article style:display="flex" style:flex-direction="column" style:gap="5px">
  <Reproduction>
    <p>No additional classes passed.</p>
  </Reproduction>

  <Reproduction class="blue-border">
    <p>With Blue Border</p>
  </Reproduction>

  <Reproduction class={["blue-border"]}>
    <p>Passing <code>blue-border</code> with array.</p>
  </Reproduction>

  <Reproduction class={{ "blue-border": true }}>
    <p>Passing <code>blue-border</code> with object.</p>
  </Reproduction>
</article>
