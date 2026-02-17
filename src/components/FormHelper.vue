<template>
    <div>
        <h1>Welcome to form 1 (Helper form)</h1>
        <h3>The imported content goes Here:</h3>
        <slot name="title" ></slot>
        <h3>Paragraph goes here:</h3>
<slot name="text"></slot>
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