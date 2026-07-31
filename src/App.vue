<template>
  <div>
    <HistogramSlider
      style="margin: 200px auto"
      type="double"
      :width="900"
      :bar-height="110"
      :data="data"
      :prettify="prettify"
      :clip="true"
      :drag-interval="true"
      :hide-from-to="true"
      :force-edges="false"
      :colors="['#4facfe', '#00f2fe']"
      :grid-num="2"
      @finish="finish"
    />

    <HistogramSlider
      ref="hist"
      style="margin: 200px auto"
      type="double"
      :width="900"
      :bar-height="110"
      :data="data"
      :prettify="prettify"
      :clip="true"
      :drag-interval="true"
      :hide-from-to="true"
      :force-edges="false"
      :colors="['#4facfe', '#00f2fe']"
      @finish="finish"
    />
  </div>
</template>

<script>
import HistogramSlider from './lib//HistogramSlider'
export default {
  components: {
    HistogramSlider
  },
  data() {
    return {
      data: require('../resources/data.json').map(d => new Date(d).valueOf()),
      prettify: function(ts) {
        return new Date(ts).toLocaleDateString('en', {
          year: 'numeric',
          month: 'short',
          day: 'numeric'
        })
      }
    }
  },

  mounted() {
    setTimeout(() => {
      this.$refs.hist.update({ from: this.data[20], to: this.data[69] })
    }, 2000)
  },

  methods: {
    finish(val) {
      console.log(val)
    }
  }
}
</script>
