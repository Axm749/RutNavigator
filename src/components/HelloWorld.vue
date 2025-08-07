<template>
  <v-container>
    <p>hello, world</p>
    <v-card>
      <RutMap/>
    </v-card>
    <v-img
      src="https://optim.tildacdn.com/tild6537-3564-4964-b835-363939633465/-/resize/901x/-/format/webp/image.png.webp"
    />
  </v-container>
</template>

<script>
import RutMap from './RutMap.vue'
export default {
  name: 'HelloWorld',
  components:{
    RutMap
  },
  data: () => ({
    
  }),
}
</script>
