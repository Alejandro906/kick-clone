<script setup>

</script>

<template>
    <Navbar />
    <Sidebar />
    <div class="main">
        <Toplive />
        <Topic />
        <Topic />
        <Topic />
    </div>
</template>

<style>
.main{
    margin-left: 256px;
    width: calc(100vw - 256px);
    box-sizing: border-box;
    padding: 1.75rem 2.5rem;
    margin-top: 60px;
}
</style>