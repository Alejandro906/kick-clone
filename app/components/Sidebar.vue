<script setup>
const activeTab = ref(1)

const { users } = useChannel()

</script>

<template>
    <div class="_sidebar">
        <!-- sidebar links -->
        <div class="sidebar-wrapper">
            <div class="sidebar-links">
                <div class="single-sidebar-link" :class="{'active' : activeTab === 1}" @click="activeTab = 1">
                    <!-- icon -->
                    <svg width="32" height="32" viewBox="0 0 16 16" fill="white" xmlns="http://www.w3.org/2000/svg" class="side-icon"><path d="M10 0H6L0 6V10H2V16H7V12H9V16H14V10H16V6L10 0Z" fill="current"></path></svg>
                    <!-- text -->
                    <span class="text-base font-semibold text-white">Home</span>
                </div>
            </div>
            <!-- browser -->
            <div class="sidebar-links">
                <div class="single-sidebar-link" :class="{'active' : activeTab === 2}" @click="activeTab = 2">
                    <!-- icon -->
                    <svg width="32" height="32" viewBox="0 0 32 32" fill="white" xmlns="http://www.w3.org/2000/svg" class="side-icon"><path d="M0 8V32H32V8H0ZM28 28H4V12H28V28Z" fill="current"></path><path d="M21.72 20L14.64 15.28H12.28V24.72H14.64L21.72 20Z" fill="current"></path><path d="M24.9 0H7.1V4H24.9V0Z" fill="current"></path></svg>
                    <!-- text -->
                    <span class="text-base font-semibold text-white">Browse</span>
                </div>
            </div>
            <!-- following -->
            <div class="sidebar-links">
                <div class="single-sidebar-link" :class="{'active' : activeTab === 3}" @click="activeTab = 3">
                    <!-- icon -->
                    <svg width="32" height="32" viewBox="0 0 32 32" fill="white" xmlns="http://www.w3.org/2000/svg" class="side-icon"><path d="M23.2975 6.5L26.5 9.7025V14.6112L16 24.455L5.5 14.6112V9.7025L8.7025 6.5H10.4L16 10.98L21.6 6.5H23.2975ZM24.75 3H20.375L16 6.5L11.625 3H7.25L2 8.25V16.125L16 29.25L30 16.125V8.25L24.75 3Z"></path></svg>
                    <!-- text -->
                    <span class="text-base font-semibold text-white">Following</span>
                </div>
            </div>
        </div>
        <!-- channel links -->
        <div class="channel-links">
            <div class="channel-header">
                <span class="text-sm font-semibold text-white">Recommended</span>
            </div>
            <!-- channels -->
            <div class="single-channel-container" v-for="(user, i) in users">
                <!-- image section -->
                <div class="channel-image-container">
                    <img class="user-img" :src="user.userImg">
                </div>
                <!-- channel details -->
                <div class="channel-details">
                    <!-- info -->
                    <div class="channel-info-c">
                        <span class="text-sm font-bold text-white">{{ user.username }}</span>
                        <span class="text-xs font-bold text-gray">{{ user.game }}</span>
                    </div>
                    <!-- viewer count -->
                    <div class="viewer-count-container">
                        <span class="circle-green"></span>
                        <span class="text-sm text-white">{{ user.views }}</span>
                    </div>
                </div>
            </div>
        </div>
        <!-- show more buttons -->
        <div class="show-more">
            <span class="text-xs text-gray font-semibold">Show More</span>
            <span class="text-xs text-gray font-semibold">Show Less</span>
        </div>
    </div>
</template>

<style>
.show-more{
    display: flex;
    align-items: center;
    justify-content: space-between;
    box-sizing: border-box;
    margin: 0px 12px;
}
.circle-green{
    width: 8px;
    height: 8px;
    background-color: rgb(83 252 24);
    border-radius: 100%;
}
.viewer-count-container{
    display: flex;
    align-items: center;
    gap: 0.25rem;
}
.channel-info-c{
    display: flex;
    flex-direction: column;
    gap: 0.125rem;
    flex: 1;
}
.channel-details{
    flex: 1;
    display: flex;
    gap: 0.25rem;
    align-items: flex-start;
}
.user-img{
    width: 100%;
    height: 100%;
    object-fit: cover;
}
.channel-image-container{
    width: 28px;
    height: 28px;
    overflow: hidden;
    border-radius: 100%;
}
.single-channel-container{
    display: flex;
    align-items: center;
    border-radius: 0.25rem;
    gap: 0.5rem;
    box-sizing: border-box;
    padding: 3px 6px;
}
.channel-header{
    height: 36px;
    box-sizing: border-box;
    padding: 0px 0.375rem;
    display: flex;
    align-items: center;
}
.channel-links{
    box-sizing: border-box;
    padding: 12px 0px;
    border-top: 0.125rem solid rgb(35 38 40);
}
.side-icon{
    width: 16px;
    height: 16px;
    color: #fff;
}
.single-sidebar-link.active{
    background-color: rgb(49 53 56);
}
.single-sidebar-link{
    display: flex;
    align-items: center;
    height: 40px;
    border-radius: 0.25rem;
    gap: 1rem;
    box-sizing: border-box;
    padding: 0px 8px;
    transition: background-color 0.15s cubic-bezier(.4,0,.2,1);
}
.single-sidebar-link:hover{
    background-color: rgb(49 53 56);
}
.sidebar-wrapper{
    box-sizing: border-box;
    padding-bottom: 12px;
}
.sidebar-links{
    display: flex;
    flex-direction: column;
}
._sidebar{
    position: fixed;
    left: 0;
    top: 60px;
    height: calc(100vh - 60px);
    width: 256px;
    box-sizing: border-box;
    padding: 12px;
    display: flex;
    flex-direction: column;
}
</style>