<script setup>
const { justChatting } = useChannel()
</script>

<template>
     <div class="top-live-container">
        <span class="text-l font-semibold text-white">Just Chatting</span>
        <!-- topic grid  -->
        <div class="topic-grid">
            <!-- single topic container -->
            <div class="single-topic-container" v-for="(topic, i) in justChatting">
                <!-- live tag -->
                <div class="live-tag">
                    <span class="text-xs font-semibold text-live">Live</span>
                </div>
                <!-- image -->
                <div class="topic-image-c">
                    <img class="top-img" :src="topic.img" alt="channel-thumbnail">
                </div>
                <!-- details -->
                <div class="topic-details">
                    <!-- stream image -->
                    <div class="stream-image">
                        <img :src="topic.userImage" class="top-img">
                    </div>
                    <!-- topic info -->
                    <div class="topic-info">
                        <span class="text-white text-base font-semibold text-whitespace">IM EARLY - DONT QUESTION</span>
                        <span class="text-xs font-semibold text-gray">{{ topic.category }}</span>
                        <span class="text-xs font-semibold text-gray">{{ topic.kickName }}</span>
                        <!-- tags -->
                        <div class="tag-wrapper">
                            <div class="single-tag-container" v-for="(tag, i) in topic.tags">
                                <span class="text-xs text-white font-semibold">{{ tag }}</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
     </div>
</template>

<style>
.text-live{
    text-transform: uppercase;
    color: rgb(83 252 24);
}
.live-tag{
    height: 24px;
    padding: 0px 6px;
    position: absolute;
    top: 0.5rem;
    left: 0.5rem;
    background-color: rgb(20 21 23);
    opacity: 0.8;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 0.25rem;
}
.tag-wrapper{
    display: flex;
    gap: 0.25rem;
    margin-top: 0.25rem;
}
.topic-info{
    display: flex;
    flex-direction: column;
}
.stream-image{
    width: 32px;
    height: 32px;
    overflow: hidden;
    border-radius: 100%;
    flex-shrink: 0;
}
.topic-details{
    display: flex;
    gap: 0.5rem;
    justify-content: flex-start;
    box-sizing: border-box;
    padding: 0.5rem 0.375rem;
}
.topic-image-c{
    aspect-ratio: 16 / 9;
    overflow: hidden;
    border-radius: 0.25rem;
}
.single-topic-container{
    display: flex;
    flex-direction: column;
    overflow: hidden;
    position: relative;
}
.topic-grid{
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1rem;
    position: relative;
}
</style>