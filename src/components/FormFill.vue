<template>
    <div>
        <h1>Welcome to form 2 (Fill form)</h1>
        <label>Name</label>
       <input type="text" />
      <label>Age</label>
      <input type="number"/>
    </div>
</template>
<script>
export default {

}
</script>


<style scoped>
h1{
    color:red;
}
slot {
    color:green;
}
</style>