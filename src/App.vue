<script setup>
// 导入配置好的axios实例
import http from './utils/http'
</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-50 to-purple-50 p-8">
    <div class="max-w-4xl mx-auto">
      <!-- 标题 -->
      <h1 class="text-4xl font-bold text-center text-gray-800 mb-8">
        Vue + Axios + Tailwind CSS 项目模板
      </h1>
      
      <!-- Tailwind CSS 效果测试卡片 -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <!-- 卡片 1: 基础样式测试 -->
        <div class="bg-white rounded-lg shadow-lg p-6 border-l-4 border-blue-500">
          <h2 class="text-xl font-semibold text-gray-700 mb-4">基础样式测试</h2>
          <div class="space-y-3">
            <p class="text-gray-600">这是一段使用 Tailwind CSS 样式的文本。</p>
            <p class="text-blue-600 font-medium">蓝色强调文本</p>
            <p class="text-green-600 font-medium">绿色强调文本</p>
            <p class="text-red-600 font-medium">红色强调文本</p>
          </div>
        </div>
        
        <!-- 卡片 2: 按钮样式测试 -->
        <div class="bg-white rounded-lg shadow-lg p-6 border-l-4 border-green-500">
          <h2 class="text-xl font-semibold text-gray-700 mb-4">按钮样式测试</h2>
          <div class="space-x-2">
            <button class="bg-blue-500 hover:bg-blue-600 text-white font-medium py-2 px-4 rounded transition-colors">
              主要按钮
            </button>
            <button class="bg-gray-200 hover:bg-gray-300 text-gray-800 font-medium py-2 px-4 rounded transition-colors">
              次要按钮
            </button>
            <button class="bg-green-500 hover:bg-green-600 text-white font-medium py-2 px-4 rounded transition-colors">
              成功按钮
            </button>
          </div>
        </div>
        
        <!-- 卡片 3: 布局测试 -->
        <div class="bg-white rounded-lg shadow-lg p-6 border-l-4 border-purple-500">
          <h2 class="text-xl font-semibold text-gray-700 mb-4">布局测试</h2>
          <div class="flex justify-between items-center">
            <div class="w-1/3 bg-blue-100 p-4 rounded">左侧</div>
            <div class="w-1/3 bg-green-100 p-4 rounded text-center">中间</div>
            <div class="w-1/3 bg-red-100 p-4 rounded text-right">右侧</div>
          </div>
        </div>
        
        <!-- 卡片 4: 响应式测试 -->
        <div class="bg-white rounded-lg shadow-lg p-6 border-l-4 border-orange-500">
          <h2 class="text-xl font-semibold text-gray-700 mb-4">响应式测试</h2>
          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-3">
            <div class="bg-blue-100 p-3 rounded">响应式列 1</div>
            <div class="bg-green-100 p-3 rounded">响应式列 2</div>
            <div class="bg-red-100 p-3 rounded">响应式列 3</div>
          </div>
        </div>
      </div>
      
      <!-- Axios 配置信息 -->
      <div class="mt-8 bg-white rounded-lg shadow-lg p-6">
        <h2 class="text-xl font-semibold text-gray-700 mb-4">Axios 配置信息</h2>
        <div class="space-y-2 text-gray-600">
          <p><strong>基础URL:</strong> http://localhost:8000</p>
          <p><strong>超时时间:</strong> 5000ms</p>
          <p><strong>请求拦截器:</strong> 已配置</p>
          <p><strong>响应拦截器:</strong> 已配置（直接返回 res.data）</p>
        </div>
      </div>
    </div>
  </div>
</template>