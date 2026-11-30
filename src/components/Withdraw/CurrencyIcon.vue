<script setup lang="ts">
/*Props*/
const props = defineProps<{name?: string}>();

/*Constants*/
const colors: Record<string, string> = {
  USDT: '#26A17B',
  USDT0: '#26A17B',
  USDC: '#2775CA',
  XAUT0: '#D4A84B'
};
</script>

<template>
  <svg
    viewBox="0 0 32 32"
    xmlns="http://www.w3.org/2000/svg"
    class="currency__icon"
    v-if="props.name === 'USDC'"
  >
    <circle
      cx="16"
      cy="16"
      r="16"
      :fill="colors[props.name ?? ''] ?? '#26A17B'"
    />
    <circle
      cx="16"
      cy="16"
      r="10.5"
      fill="none"
      stroke="#fff"
      stroke-width="1.6"
    />
    <text
      x="16"
      y="21"
      text-anchor="middle"
      font-size="14"
      font-weight="700"
      fill="#fff"
    >
      $
    </text>
  </svg>
  <svg
    v-if="props.name && ['USDT', 'USDT0'].includes(props.name)"
    width="286"
    height="286"
    viewBox="0 0 286 286"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    alt="USDT0"
    class="currency__icon"
  >
    <path
      d="M143 286c78.977 0 143-64.023 143-143S221.977 0 143 0 0 64.023 0 143s64.023 143 143 143Z"
      fill="url(#usdt0_svg__a)"
    ></path>
    <path
      d="M143 280c75.663 0 137-61.337 137-137S218.663 6 143 6 6 67.337 6 143s61.337 137 137 137Z"
      fill="url(#usdt0_svg__b)"
    ></path>
    <path
      d="M159.785 204.277h-33.57v33.57h33.57v-33.57ZM126.215 137.139h-33.57v67.138h33.57v-67.138ZM193.354 137.139h-33.57l.001 67.138h33.569v-67.138ZM214.1 103.569V70H71.9v33.569h54.315v33.57h33.569l.001-33.57H214.1Z"
      fill="#F2F2F2"
    ></path>
    <defs>
      <linearGradient
        id="usdt0_svg__a"
        x1="285.724"
        y1="45.602"
        x2="67.026"
        y2="290.089"
        gradientUnits="userSpaceOnUse"
      >
        <stop stop-color="#00CC96"></stop>
        <stop offset="0.524" stop-color="#00805E"></stop>
      </linearGradient>
      <linearGradient
        id="usdt0_svg__b"
        x1="249.225"
        y1="55.339"
        x2="49.591"
        y2="254.973"
        gradientUnits="userSpaceOnUse"
      >
        <stop stop-color="#009970"></stop>
        <stop offset="1" stop-color="#00664B"></stop>
      </linearGradient>
    </defs>
  </svg>
  <svg
    v-if="props.name && ['XAUT', 'XAUT0'].includes(props.name)"
    width="286"
    height="286"
    viewBox="0 0 286 286"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    class="currency__icon"
    alt="XAUT0"
  >
    <path
      d="M143 286c78.977 0 143-64.023 143-143S221.977 0 143 0 0 64.023 0 143s64.023 143 143 143Z"
      fill="url(#xaut0_svg__a)"
    ></path>
    <path
      d="M143 280c75.663 0 137-61.337 137-137S218.663 6 143 6 6 67.337 6 143s61.337 137 137 137Z"
      fill="url(#xaut0_svg__b)"
    ></path>
    <path
      d="M159.785 204.277h-33.57v33.57h33.57v-33.57ZM126.215 137.139h-33.57v67.138h33.57v-67.138ZM193.354 137.139h-33.57l.001 67.138h33.569v-67.138ZM214.1 103.569V70H71.9v33.569h54.315v33.57h33.569l.001-33.57H214.1Z"
      fill="#F2F2F2"
    ></path>
    <defs>
      <linearGradient
        id="xaut0_svg__a"
        x1="253.877"
        y1="51.5"
        x2="45.5"
        y2="259.877"
        gradientUnits="userSpaceOnUse"
      >
        <stop stop-color="#E6CB81"></stop>
        <stop offset="0.5" stop-color="#807147"></stop>
      </linearGradient>
      <linearGradient
        id="xaut0_svg__b"
        x1="249.225"
        y1="55.339"
        x2="49.591"
        y2="254.973"
        gradientUnits="userSpaceOnUse"
      >
        <stop stop-color="#998756"></stop>
        <stop offset="1" stop-color="#665A39"></stop>
      </linearGradient>
    </defs>
  </svg>
</template>
