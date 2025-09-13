<script setup>
const { topLiveCategories } = useChannel()
const hoverIndex = ref(-1)
</script>

<template>
    <div class="top-live-container">
        <!-- title -->
        <span class="text-l font-semibold text-white">Top Live Categories</span>
        <!-- gird container -->
        <div class="top-grid-container">
            <div class="single-top-live-category" v-for="(item, i) in topLiveCategories" @mouseenter="hoverIndex = i" @mouseleave="hoverIndex = -1">
                <!-- hover effect -->
                <div class="right-ver" :class="{'open' : i === hoverIndex}"></div>
                <div class="right-hor" :class="{'open' : i === hoverIndex}"></div>
                <!-- left effect -->
                <div class="left-ver" :class="{'open' : i === hoverIndex}"></div>
                <div class="left-hor" :class="{'open' : i === hoverIndex}"></div>
                <!-- number index -->
                <div class="top-number-index">
                    <span class="text-num text-sha">{{ i + 1 }}</span>
                </div>
                <!-- image of category -->
                <div class="top-live-image-c">
                    <img class="top-img" :src="item.img">
                </div>
                <!-- detials catetory -->
                <div class="details-category-top">
                    <!-- top -->
                    <div class="details-top-section">
                        <span class="text-base text-white font-semibold text-whitespace">{{ item.category }}</span>
                        <span class="text-xs font-semibold text-gray">{{ item.watching }} watching</span>
                    </div>
                    <!-- bottom -->
                    <div class="detials-bottom-tag-section">
                        <div class="single-tag-container" v-for="(tag, i) in item.tags">
                            <span class="text-xs text-white font-semibold">{{ tag }}</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style>
.left-hor.open{
    opacity: 1;
}
.left-ver.open{
    opacity: 1;
}
.right-hor.open{
    opacity: 1;
}
.right-ver.open{
    opacity: 1;
}
.left-hor{
    position: absolute;
    left: 0;
    bottom: 0;
    height: 0.25rem;
    width: 0.5rem;
    background-color: rgb(83 252 24);
    margin-left: 0.25rem;
    opacity: 0;
    transition: opacity 0.15s cubic-bezier(.4,0,.2,1);
    opacity: 0;
}
.left-ver{
    position: absolute;
    left: 0;
    bottom: 0;
    height: 0.75rem;
    width: 0.25rem;
    background-color: rgb(83 252 24);
    transition: opacity 0.15s cubic-bezier(.4,0,.2,1);
    opacity: 0;
}
.right-hor{
    position: absolute;
    right: 0;
    bottom: 0;
    height: 0.25rem;
    width: 0.5rem;
    background-color: rgb(83 252 24);
    margin-right: 0.25rem;
    transition: opacity 0.15s cubic-bezier(.4,0,.2,1);
    opacity: 0;
}
.right-ver{
    position: absolute;
    right: 0;
    bottom: 0;
    height: 0.75rem;
    width: 0.25rem;
    background-color: rgb(83 252 24);
    transition: opacity 0.15s cubic-bezier(.4,0,.2,1);
    opacity: 0;
}
.text-sha{
    text-shadow: 0 4px 6px rgba(27, 23, 23, .2), 0 2px 4px rgba(0, 0, 0, .12);
}
.text-num{
    font-size: 32px;
    font-weight: 900;
    color: #fff;
}
.top-number-index{
    position: absolute;
    top: 0.5rem;
    left: 0.5rem;
}
.single-tag-container{
    background-color: rgb(66 71 77);
    height: 22px;
    box-sizing: border-box;
    padding: 0px 8px;
    border-radius: 100px;
}
.detials-bottom-tag-section{
    display: flex;
    gap: 0.25rem;
}
.text-whitespace{
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
.details-top-section{
    display: flex;
    flex-direction: column;
}
.details-category-top{
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    padding: 0px 4px 12px 4px;
    gap: 0.25rem;
}
.top-img{
    width: 100%;
    height: 100%;
    object-fit: cover;
}
.top-live-image-c{
    aspect-ratio: 164 / 219;
    border-radius: 0.25rem;
    overflow: hidden;
}
.single-top-live-category{
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
    overflow: hidden;
    position: relative;
    cursor: pointer;
}
.top-grid-container{
    display: grid;
    gap: 1rem;
    grid-template-columns: repeat(7, 1fr);
}
.top-live-container{
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    box-sizing: border-box;
    padding-bottom: 1.75rem;
    margin-bottom: 1.75rem;
    border-bottom: 0.125rem solid rgb(35 38 40);
}
</style>