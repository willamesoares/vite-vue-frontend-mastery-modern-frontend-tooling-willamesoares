<script setup lang="ts">
	import { ref } from "vue";

	const name = ref("");

	const alertName = () => {
		alert(`Hello, ${name.value}`);
	};
</script>

<template>
	<div>
		<h3>Hello There! What is your name?</h3>
		<input v-model="name" placeholder="Your name here">
		<button type="submit" @click="alertName">Say Hello</button>
	</div>
</template>

<style scoped>
</style>
