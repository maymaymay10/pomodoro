<template>
  <svg data-name="圖層 1" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 409.13 742.26">
    <rect
      :class="{ active: '02356789'.includes(data) }"
      id="A"
      class="cls-1"
      x="50.22"
      y="0"
      width="308.91"
      height="34.45"
      rx="17.22"
      ry="17.22"
    />
    <rect
      :class="{ active: '2345689'.includes(data) }"
      id="B"
      class="cls-1"
      x="50.22"
      y="353.91"
      width="308.91"
      height="34.45"
      rx="17.22"
      ry="17.22"
    />
    <rect
      :class="{ active: '0235689'.includes(data) }"
      id="C"
      class="cls-1"
      x="50.22"
      y="707.81"
      width="308.91"
      height="34.45"
      rx="17.22"
      ry="17.22"
    />
    <rect
      :class="{ active: '045689'.includes(data) }"
      id="D"
      class="cls-1"
      x="-156.73"
      y="177.28"
      width="349.52"
      height="36.06"
      rx="18.03"
      ry="18.03"
      transform="translate(-177.28 213.33) rotate(-90)"
    />
    <rect
      :class="{ active: '02689'.includes(data) }"
      id="E"
      class="cls-1"
      x="-156.73"
      y="535.32"
      width="349.52"
      height="36.06"
      rx="18.03"
      ry="18.03"
      transform="translate(-535.32 571.38) rotate(-90)"
    />
    <rect
      :class="{ active: '01234789'.includes(data) }"
      id="F"
      class="cls-1"
      x="216.34"
      y="177.28"
      width="349.52"
      height="36.06"
      rx="18.03"
      ry="18.03"
      transform="translate(195.79 586.4) rotate(-90)"
    />
    <rect
      :class="{ active: '013456789'.includes(data) }"
      id="G"
      class="cls-1"
      x="216.34"
      y="535.32"
      width="349.52"
      height="36.06"
      rx="18.03"
      ry="18.03"
      transform="translate(-162.25 944.45) rotate(-90)"
    />
    <circle :class="{ active: data === ':' }" class="cls-1" cx="204.67" cy="194.18" r="27.6" />
    <circle :class="{ active: data === ':' }" class="cls-1" cx="204.67" cy="548.08" r="27.6" />
  </svg>
</template>

<script setup>
defineProps({
  color: String,
  data: String,
})
</script>
<style scoped>
svg {
  width: 100px;
  height: 150px;
  filter: drop-shadow(0px 0px 5px yellow);
}

rect,
circle {
  fill: transparent;
}

.active {
  fill: v-bind(color);
}
</style>
