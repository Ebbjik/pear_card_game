<template>
    <div class="game-container">
        <div class="stats">
            <!-- <p>已匹配: {{ matchedPairs }} / 8</p> -->
            <button @click="restartGame" class="restart-btn">重新开始</button>
        </div>
        <div class="card-grid">
            <div v-for="(card, index) in cards" :key="index" class="card"
                :class="{ 'matched': card.matched, 'disabled': card.matched }" @click="flipCard(index)">
                <div class="card-inner" :class="{ 'flipped': card.flipped }">
                    <div class="card-face front">
                        <img :src="card.image" alt="Card Face" class="card-back-img" />
                    </div>
                    <div class="card-face back">
                        <!-- <img :src="card.image" alt="Card Back" class="card-back-img" /> -->
                        <span>这是牌背</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>


<script setup>
import { onMounted, ref } from 'vue';

const imageImports = import.meta.glob('@pic/*.webp', { eager: true });
const images = Object.entries(imageImports).map(([key, mod]) => {
    const imageName = key.split('/').pop().split('.')[0]; // 提取图片名称，去掉路径和扩展名
    return {
        id: imageName, // 使用图片名称作为 key
        image: mod.default // 图片资源
    };
});

const cards = ref([]);
const flippedCards = ref([]);
const canFlip = ref(true);

function initializeCards() {
    cards.value = shuffleArray(images.map((image, index) => ({
        id: index,
        key: image.id,
        image: image.image,
        flipped: false,
        matched: false
    })));
}

function shuffleArray(array) {
    const newArray = [...array];
    for (let i = newArray.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [newArray[i], newArray[j]] = [newArray[j], newArray[i]];
    }
    return newArray;
}

function flipCard(index) {
    // 如果卡片已匹配、已翻转或正在处理中，则不允许翻转
    if (flippedCards.value.length === 2 || cards.value[index].matched || cards.value[index].flipped) {
        return;
    }

    cards.value[index].flipped = true;
    flippedCards.value.push({ index, value: cards.value[index].value });

    // 当翻了两张牌时检查是否匹配
    if (flippedCards.value.length === 2) {
        setTimeout(() => {
            checkForMatch();
        }, 500);
    }
}

function checkForMatch() {
    canFlip.value = false;

    const [first, second] = flippedCards.value;

    if (first.value === second.value) {
        // 匹配成功
        cards.value[first.index].matched = true;
        cards.value[second.index].matched = true;

        setTimeout(() => {
            flippedCards.value = [];
            canFlip.value = true;

            // 检查游戏是否结束
            if (cards.value.every(card => card.matched)) {
                alert('恭喜！游戏结束！');
            }
        }, 500);
    } else {
        // 不匹配，翻回去
        setTimeout(() => {
            cards.value[first.index].flipped = false;
            cards.value[second.index].flipped = false;

            flippedCards.value = [];
            canFlip.value = true;
        }, 1000);
    }
}

function restartGame() {
    flippedCards.value = [];
    initializeCards();
}

onMounted(() => {
    initializeCards();
});
</script>


<style scoped>
.game-container {
    text-align: center;
    background-color: aliceblue;
    min-height: 100vh;
    padding: 20px;
}

.stats {
    margin: 20px 0;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
}

.restart-btn {
    padding: 8px 16px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
}

.restart-btn:hover {
    background-color: #45a049;
}

.card-grid {
    display: grid;
    grid-template-columns: repeat(4, 150px);
    gap: 15px;
    justify-content: center;
    margin: 0 auto;
    max-width: 750px;
}

.card {
    width: 150px;
    height: 200px;
    perspective: 1000px;
    cursor: pointer;
}

.card.disabled {
    cursor: not-allowed;
    opacity: 0.7;
}

.card-inner {
    position: relative;
    width: 100%;
    height: 100%;
    transition: transform 0.6s;
    transform-style: preserve-3d;
}

.card-inner.flipped {
    transform: rotateY(180deg);
}


.card-face {
    position: absolute;
    width: 100%;
    height: 100%;
    backface-visibility: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 10px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.card-face.front {
    background-color: white;
    border: 2px solid #333;
    font-size: 36px;
    font-weight: bold;
    color: #333;
    transform: rotateY(180deg);
}

.card-face.back {
    background: linear-gradient(45deg, #667eea 0%, #764ba2 100%);
    border: 2px solid #333;
    transform: rotateY(0deg)
}

.card-back-img {
    width: 80%;
    height: auto;
    border-radius: 5px;
}

/* .card.matched .card-face.front {
    background-color: #d4edda;
    border-color: #c3e6cb;
} */

@keyframes matchSuccess {
    0% {
        transform: scale(1);
    }

    50% {
        transform: scale(1.1);
    }

    100% {
        transform: scale(1);
    }
}

.card.matched .card-inner.flipped {

    animation: matchSuccess 0.5s ease-in-out;
}

/* 响应式设计 */
/* @media (max-width: 768px) {
    .card-grid {
        grid-template-columns: repeat(3, 120px);
        gap: 10px;
    }

    .card {
        width: 120px;
        height: 160px;
    }
}

@media (max-width: 480px) {
    .card-grid {
        grid-template-columns: repeat(2, 100px);
    }

    .card {
        width: 100px;
        height: 140px;
    }

    .card-face.front {
        font-size: 28px;
    }
} */
</style>
