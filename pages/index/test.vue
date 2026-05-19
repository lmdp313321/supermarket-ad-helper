<template>
  <view class="container">
    <view class="header">
      <text class="title">测试页面</text>
    </view>
    <view class="content">
      <text>如果看到这个页面，说明代码没问题</text>
      <button @click="testOcr">测试OCR识别</button>
    </view>
  </view>
</template>

<script setup>
import { ref } from 'vue';

const testOcr = () => {
  uni.showModal({
    title: '测试',
    content: 'OCR功能测试中',
    showCancel: false
  });
};
</script>

<style>
.container {
  padding: 40rpx;
}
.header {
  margin-bottom: 40rpx;
}
.title {
  font-size: 40rpx;
  font-weight: bold;
}
.content {
  font-size: 32rpx;
}
button {
  margin-top: 40rpx;
}
</style>
