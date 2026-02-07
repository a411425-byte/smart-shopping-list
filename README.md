import React, { useState } from 'react';
import { ShoppingBag, Map as MapIcon, Globe, Users, Camera, Search, Leaf, TrendingUp, CheckCircle, Navigation, Calculator } from 'lucide-react';

const SanXiaoOfficialWeb = () => {
  const [activeDish, setActiveDish] = useState('');
  const [ingredients, setIngredients] = useState([]);
  const [selectedRegion, setSelectedRegion] = useState('全台');

  // 模擬數據：食譜拆解
  const recipeData = {
    '紅燒肉': { items: ['五花肉', '青蔥', '薑片', '八角'], origin: '屏東內埔' },
    '清蒸魚': { items: ['現撈鱸魚', '蔥絲', '破布子'], origin: '屏東東港' },
    '絲瓜蛤蜊': { items: ['澎湖絲瓜', '蛤蜊', '薑絲'], origin: '澎湖/雲林' }
  };

  const handleSearch = () => {
    if(recipeData[activeDish]) {
      setIngredients(recipeData[activeDish].items);
      setSelectedRegion(recipeData[activeDish].origin);
    } else {
      setIngredients(['自定義食材 1', '自定義食材 2']);
    }
  };

  return (
    <div className="min-h-screen bg-gray-50 font-sans text-gray-900">
      {/* 1. 導覽列 */}
      <nav className="bg-white border-b sticky top-0 z-50">
        <div className="max-w-7xl mx-auto px-4 h-16 flex justify-between items-center">
          <div className="flex items-center space-x-2">
            <div className="bg-green-600 p-1.5 rounded-lg">
              <ShoppingBag className="text-white" size={24} />
            </div>
            <span className="text-2xl font-black tracking-tighter text-green-700 italic">三小公司 SAN XIAO</span>
          </div>
          <div className="hidden md:flex space-x-8 font-bold text-sm">
            <a href="#" className="text-green-600">智能採購</a>
            <a href="#" className="hover:text-green-600">市場地圖</a>
            <a href="#" className="hover:text-green-600">產地追蹤</a>
            <a href="#" className="hover:text-green-600">社群回報</a>
          </div>
          <button className="bg-gray-900 text-white px-5 py-2 rounded-full text-sm font-bold hover:bg-green-600 transition">
            登入 / 註冊
          </button>
        </div>
      </nav>

      {/* 2. Hero 區塊：AI 採購搜尋 */}
      <header className="bg-green-700 py-16 px-4">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-4xl md:text-5xl font-extrabold text-white mb-6">
            今天想煮什麼？三小幫你打理。
          </h2>
          <div className="relative max-w-2xl mx-auto">
            <input 
              type="text" 
              placeholder="輸入菜色 (例如：紅燒肉)" 
              className="w-full py-4 px-6 rounded-full text-lg shadow-2xl focus:outline-none"
              value={activeDish}
              onChange={(e) => setActiveDish(e.target.value)}
            />
            <button 
              onClick={handleSearch}
              className="absolute right-2 top-2 bg-green-600 text-white p-3 rounded-full hover:bg-green-500 transition"
            >
              <Search size={24} />
            </button>
          </div>
          <div className="mt-4 flex justify-center gap-3">
            {['紅燒肉', '清蒸魚', '絲瓜蛤蜊'].map(tag => (
              <span key={tag} onClick={() => setActiveDish(tag)} className="cursor-pointer bg-green-800/50 text-green-100 px-3 py-1 rounded-full text-xs border border-green-500 hover:bg-green-400 hover:text-green-900 transition">
                #{tag}
              </span>
            ))}
          </div>
        </div>
      </header>

      {/* 3. 三欄式核心功能區 (電腦版佈局) */}
      <main className="max-w-7xl mx-auto px-4 py-12">
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-8">
          
          {/* 左欄：採購清單與比價 */}
          <div className="lg:col-span-4 space-y-6">
            <div className="bg-white rounded-3xl p-6 shadow-sm border border-gray-200">
              <h3 className="text-xl font-bold mb-4 flex items-center">
                <CheckCircle className="text-green-500 mr-2" /> 智能採購清單
              </h3>
              <div className="space-y-3">
                {ingredients.length > 0 ? ingredients.map((item, i) => (
                  <div key={i} className="flex justify-between items-center p-3 bg-gray-50 rounded-xl border border-dashed border-gray-300">
                    <span className="font-medium">{item}</span>
                    <span className="text-xs bg-orange-100 text-orange-700 px-2 py-1 rounded">推薦 A 攤位</span>
                  </div>
                )) : <p className="text-gray-400 text-sm">搜尋菜色後自動生成清單</p>}
              </div>
              <button className="w-full mt-6 border-2 border-gray-900 py-3 rounded-xl font-bold flex items-center justify-center hover:bg-gray-900 hover:text-white transition">
                <Camera className="mr-2" size={20} /> 上傳手寫紙條記帳
              </button>
            </div>

            <div className="bg-gradient-to-br from-gray-800 to-gray-900 rounded-3xl p-6 text-white shadow-xl">
              <h3 className="text-lg font-bold mb-2 flex items-center"><Calculator className="mr-2" size={20}/> 傳統市場單位換算</h3>
              <p className="text-xs text-gray-400 mb-4">不再怕被坑，台斤公斤一秒換算</p>
              <div className="grid grid-cols-2 gap-4">
                <div className="bg-white/10 p-3 rounded-xl">
                  <p className="text-[10px] opacity-70">輸入台斤</p>
                  <p className="text-xl font-bold italic underline">1.0</p>
                </div>
                <div className="bg-white/10 p-3 rounded-xl border border-green-500">
                  <p className="text-[10px] opacity-70">等於公斤</p>
                  <p className="text-xl font-bold">0.6 kg</p>
                </div>
              </div>
            </div>
          </div>

          {/* 中欄：市場地圖導航 */}
          <div className="lg:col-span-5">
            <div className="bg-white rounded-3xl shadow-sm border border-gray-200 overflow-hidden h-full">
              <div className="p-6 border-b flex justify-between items-center">
                <h3 className="text-xl font-bold flex items-center">
                  <MapIcon className="text-blue-500 mr-2" /> 市場即時導航
                </h3>
                <span className="text-xs text-blue-600 bg-blue-50 px-2 py-1 rounded-full font-bold">南門市場</span>
              </div>
              <div className="h-[400px] bg-gray-200 relative bg-[url('https://www.transparenttextures.com/patterns/cubes.png')] flex items-center justify-center">
                {/* 模擬地圖標點 */}
                <div className="absolute top-1/4 left-1/3 group cursor-pointer">
                  <div className="bg-orange-500 p-2 rounded-full text-white shadow-lg animate-bounce">
                    <Navigation size={20} />
                  </div>
                  <div className="hidden group-hover:block absolute top-full mt-2 bg-white text-gray-900 text-xs p-2 rounded shadow-xl w-24">
                    阿滿姨菜攤<br/>#今日最青
                  </div>
                </div>
                <p className="text-gray-400 font-bold uppercase tracking-widest opacity-30 text-4xl transform -rotate-45">Map Preview</p>
              </div>
              <div className="p-4 bg-blue-50 flex items-center justify-between text-sm">
                <span className="text-blue-700 font-bold">即時人潮：適中</span>
                <span className="text-blue-700 underline cursor-pointer font-bold">切換其它市場</span>
              </div>
            </div>
          </div>

          {/* 右欄：產地來源與社群 */}
          <div className="lg:col-span-3 space-y-6">
            <div className="bg-white rounded-3xl p-6 shadow-sm border border-gray-200">
              <h3 className="text-xl font-bold mb-4 flex items-center text-green-700">
                <Globe className="mr-2" size={20} /> 產地追蹤
              </h3>
              <div className="text-center py-4 border-b">
                <p className="text-xs text-gray-400 uppercase">主要食材產地</p>
                <p className="text-2xl font-black text-green-600">{selectedRegion}</p>
              </div>
              <div className="mt-4 space-y-4">
                <div className="flex items-center space-x-3">
                  <div className="w-2 h-2 bg-green-500 rounded-full"></div>
                  <p className="text-xs text-gray-600">無農藥殘留檢驗合格</p>
                </div>
                <div className="flex items-center space-x-3">
                  <div className="w-2 h-2 bg-blue-500 rounded-full"></div>
                  <p className="text-xs text-gray-600">低溫冷鏈直送</p>
                </div>
              </div>
            </div>

            <div className="bg-white rounded-3xl p-6 shadow-sm border border-gray-200">
              <h3 className="text-lg font-bold mb-4 flex items-center">
                <Users className="text-orange-500 mr-2" /> 街坊即時報
              </h3>
              <div className="space-y-4">
                <div className="border-l-2 border-orange-500 pl-3">
                  <p className="text-xs font-bold">王太太 10分鐘前</p>
                  <p className="text-sm text-gray-600">「這攤的蔥真的很甜，老闆會送喔！」</p>
                </div>
                <div className="border-l-2 border-gray-200 pl-3 opacity-60">
                  <p className="text-xs font-bold">陳大叔 1小時前</p>
                  <p className="text-sm text-gray-600">「豬肉漲價了，大家多比價。」</p>
                </div>
              </div>
            </div>
          </div>

        </div>
      </main>

      {/* 4. Footer 頁腳 */}
      <footer className="bg-gray-900 text-white py-12 mt-12">
        <div className="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-3 gap-8 text-center md:text-left">
          <div>
            <h4 className="text-xl font-black italic mb-4 tracking-tighter">三小公司</h4>
            <p className="text-gray-400 text-sm">傳統市場的數位救星。我們不賣菜，我們賣的是對新鮮的堅持與鄰里的信任。</p>
          </div>
          <div>
            <h4 className="font-bold mb-4">服務項目</h4>
            <ul className="text-gray-400 text-sm space-y-2">
              <li>市場比價 API</li>
              <li>攤位數位轉型</li>
              <li>產地契作媒合</li>
            </ul>
          </div>
          <div>
            <h4 className="font-bold mb-4">聯繫我們</h4>
            <p className="text-gray-400 text-sm italic">「三小公司，關你三小（事）」—— 這就是我們的服務熱忱。