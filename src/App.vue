<!-- <template>
  <div>
    <component v-bind:is="component"></component>
    <button @click="component = 'FormHelper'">Show for fill</button>
    <button @click="component = 'FormFill'">Show for Help</button>
  </div>

</template>
<script>
import Helper from './components/FormHelper.vue'
import Form from './components/FormFill.vue';


export default {
  components: { 
    'FormHelper': Helper,
    'FormFill': Form
  },
  data() {
    return {
      component: 'FormHelper'
    }
  }
}
</script> -->




<template>
  <div><keep-alive>
<component v-bind:is="compo"></component>
</keep-alive>
  <button @click="compo='FormFill'">FILL</button>
<button @click="compo='FormHelper'">HELPER</button>
  </div>
</template>
<script>

import Fill from './components/FormFill.vue';
import Helper from './components/FormHelper.vue';

export default {
components:{
      'FormFill':Fill,
    'FormHelper':Helper
  },
data(){
  return {
    compo:'FormFill'
  }
},
methods:{
handleSubmit:function(){
  alert('Thanks for logging in (form two)')
}
}

  

}
</script>
