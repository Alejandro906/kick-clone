<script setup>

</script>

<template>
    <div class="_navbar">
        <!-- 3 sections -->
        <!-- buger menu section -->
        <div class="burger-section">
            <!-- burger menu -->
            <div class="burger-menu">
                <div class="inner-menu">
                    <span class="white-stick"></span>
                    <span class="white-stick"></span>
                    <span class="white-stick"></span>
                </div>
            </div>
            <!-- logo -->
            <img class="logo-img" src="https://kick.com/img/kick-logo.svg" alt="kick-logo">
        </div>
        <!-- search section -->
        <div class="search-section">
            <span class="icon-container">
                <svg  xmlns="http://www.w3.org/2000/svg"  width="24"  height="24"  viewBox="0 0 24 24"  fill="none"  stroke="currentColor"  stroke-width="1.5"  stroke-linecap="round"  stroke-linejoin="round"  class="search-icon icon icon-tabler icons-tabler-outline icon-tabler-search"><path stroke="none" d="M0 0h24v24H0z" fill="none"/><path d="M10 10m-7 0a7 7 0 1 0 14 0a7 7 0 1 0 -14 0" /><path d="M21 21l-6 -6" /></svg>
            </span>
            <!-- search input -->
            <input type="text" class="search-input text-sm font-semibold text-white" placeholder="Search">
        </div>
        <!-- login section -->
        <div class="login-section">
            <!-- login button -->
            <div class="login-btn">
                <span class="text-base text-white font-semibold">Log In</span>
            </div>
            <!-- sign up button -->
            <div class="sign-up-btn">
                <span class="text-base text-white font-semibold text-black">Sign Up</span>
            </div>
        </div>
    </div>
</template>

<style>
.sign-up-btn{
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 0px 12px;
    box-sizing: border-box;
    border-radius: 0.25rem;
    background-color: rgb(83 252 24);
    height: 100%;
    cursor: pointer;
}
.login-btn{
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 0px 12px;
    box-sizing: border-box;
    border-radius: 0.25rem;
    height: 100%;
    transition: background-color 0.15s cubic-bezier(.4,0,.2,1);
    cursor: pointer;
}
.login-btn:hover{
    background-color: rgb(49 53 56);
}
.login-section{
    display: flex;
    align-items: center;
    gap: 0.5rem;
    height: 40px;
}
.search-input:focus{
    outline: none;
}
.search-input{
    flex: 1;
    background-color: transparent;
    border: none;
}
.search-icon{
    width: 16px;
    height: 16px;
    color: #fff;
}
.icon-container{
    display: flex;
    justify-content: center;
    align-items: center;
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    left: 0.75rem;
}
.search-section{
    width: 420px;
    height: 36px;
    border-radius: 100px;
    outline: 2px solid rgb(49 53 56);
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    box-sizing: border-box;
    padding-left: 2rem;
    padding-right: 2.5rem;
}
.logo-img{
    width: 97px;
    height: 26px;
}
.white-stick{
    width: 100%;
    height: 2px;
    background-color: #fff;
}
.inner-menu{
    width: 16px;
    height: 16px;
    display: flex;
    flex-direction: column;
    justify-content: space-evenly;
    gap: 2px;
}
.burger-menu{
    height: 100%;
    width: 40px;
    border-radius: 0.25rem;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: background-color 0.15s cubic-bezier(.4,0,.2,1);
    cursor: pointer;
}
.burger-menu:hover{
    background-color: rgb(49 53 56);
}
.burger-section{
    display: flex;
    align-items: center;
    gap: 0.625rem;
    height: 40px;
}
._navbar{
    position: fixed;
    left: 0;
    top: 0;
    height: 60px;
    background-color: rgb(20 21 23);
    width: 100vw;
    box-sizing: border-box;
    padding-left: 0.75rem;
    padding-right: 2.5rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: 0px 2px 4px 0px rgba(0, 0, 0, 0.2);
    z-index: 21;
}
</style>