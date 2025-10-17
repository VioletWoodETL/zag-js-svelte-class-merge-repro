<script lang="ts" module>
  export interface ReproductionProps extends HTMLAttributes<HTMLDivElement> {
    children?: Snippet<[]>;
  }
</script>

<script lang="ts">
  import type { ClassValue, HTMLAttributes } from "svelte/elements";
  import type { Snippet } from "svelte";
  import { mergeProps } from "@zag-js/svelte";
  import "$lib/app.css";

  const builtinClasses: ClassValue = "round";

  const { children, ...rest }: ReproductionProps = $props();

  const attributes = $derived(
    mergeProps(
      {
        class: builtinClasses,
      },
      rest,
    ),
  );
</script>

<div {...attributes}>
  {@render children?.()}
</div>

<style>
  div {
    padding-inline: 1rem;
  }
</style>
