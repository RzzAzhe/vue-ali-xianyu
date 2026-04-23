<template>
  <div id="app">
    <router-view></router-view>
  </div>
</template>
<script>
export default {
  name: 'app',
}
</script>
<style lang="css" >
#app {
	width: 100%;
	max-width: 1200px;
	min-width: 320px;
	margin: 0 auto;
	position: relative;
	min-height: 100vh;
	overflow-x: hidden;
}
* {
	margin: 0;
	padding: 0;
	box-sizing: border-box;
}
ul,li{
	list-style: none;
}
a{
	text-decoration: none;
}
img {
	max-width: 100%;
	height: auto;
}
</style>
