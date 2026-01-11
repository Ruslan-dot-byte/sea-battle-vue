<script setup>
    import { ref } from 'vue'

    const playerShipsCount = () => {
        return playerGrid.value.filter(cell => cell === 1).length
    }

    const playerGrid = ref(Array(100).fill(0))
    const enemyGrid = ref(Array(100).fill(0))
    const shots = ref(Array(100).fill(0))
    const shotsEnemy = ref(Array(100).fill(0))

    const isValidShipLength = (i) => {
  let length = 1

  const row = Math.floor(i / 10)
  const col = i % 10

  // горизонталь: влево
  for (let x = i - 1; x >= row * 10 && playerGrid.value[x] === 1; x--) {
    length++
  }
  // горизонталь: вправо
  for (let x = i + 1; x < (row + 1) * 10 && playerGrid.value[x] === 1; x++) {
    length++
  }

  // вертикаль: вверх
  for (let y = i - 10; y >= 0 && y % 10 === col && playerGrid.value[y] === 1; y -= 10) {
    length++
  }
  // вертикаль: вниз
  for (let y = i + 10; y < 100 && y % 10 === col && playerGrid.value[y] === 1; y += 10) {
    length++
  }

  return length <= 4
}

const getshipLength = (i) => {
    let length = 1
    const col = i % 10
    
    // Только горизонталь или только вертикаль (НЕ ОБОЕ!)
    let horizontal = 0, vertical = 0
    
    // Горизонталь
    for (let x = i - 1; x >= 0 && x % 10 === col && playerGrid.value[x] === 1; x--) horizontal++
    for (let x = i + 1; x < 100 && x % 10 === col && playerGrid.value[x] === 1; x++) horizontal++
    
    // Вертикаль  
    for (let y = i - 10; y >= 0 && y % 10 === col && playerGrid.value[y] === 1; y -= 10) vertical++
    for (let y = i + 10; y < 100 && y % 10 === col && playerGrid.value[y] === 1; y += 10) vertical++
    
    return horizontal > 0 ? horizontal + 1 : vertical + 1
}

    const isShipCounted = (i) => {
        return(i % 10 !== 0 && playerGrid.value[i - 1] === 1) || (i >= 10 && playerGrid.value[i - 10] === 1)
    }

    const isValidNewShipPosition = (i) => {
    const diagonals = []
    
    // Верх-лево
    if (i >= 11 && i % 10 !== 0) diagonals.push(i - 11)
    // Верх-право  
    if (i >= 11 && i % 10 !== 9) diagonals.push(i - 9)
    // Низ-лево
    if (i < 89 && i % 10 !== 0) diagonals.push(i + 11) 
    // Низ-право
    if (i < 89 && i % 10 !== 9) diagonals.push(i + 9)
    
    return diagonals.every(n => playerGrid.value[n] === 0)
}
    
    const fleet = ref([
        { size: 4, count: 1, placed: 0},
        { size: 3, count: 2, placed: 0},
        { size: 2, count: 3, placed: 0},
        { size: 1, count: 4, placed: 0}
    ])

    const toggleShip = (i) => {
        if (shots.value[i] === 1) return
    
        // ✅ БЛОКИРОВКА ПОДСЧЁТА 4-ПАЛУБНЫХ
        if (playerGrid.value.filter(cell => cell === 1).filter((cell, idx) => {
        let len = 1
        for(let x = idx-1; x >= 0 && x%10 === idx%10 && playerGrid.value[x] === 1; x--) len++
        for(let x = idx+1; x < 100 && x%10 === idx%10 && playerGrid.value[x] === 1; x++) len++
        return len === 4
    }).length >= 1) {
        alert('❌ МАКСИМУМ 1 четырёхпалубник!')
        return
    }
    
    if (fleet.value.every(t => t.placed >= t.count)) {
        alert('✅ ФЛОТ ГОТОВ! Стреляй!')
        return
    }
    
    if (playerGrid.value[i] === 0 && playerShipsCount() > 0) {
        if (!isValidNewShipPosition(i)) {
            alert('❌ Нельзя рядом с другими!')
            return
        }
    }
    
    playerGrid.value[i] = playerGrid.value[i] === 1 ? 0 : 1
    
    if (playerGrid.value[i] === 1 && !isValidShipLength(i)) {
        playerGrid.value[i] = 0
        alert('❌ Слишком длинный корабль!')
    }
    
    updateFleetCount()

    setTimeout(() => {
    let fourDeckCount = 0
    for(let row = 0; row < 10; row++) {
        // Горизонтальные 4-палубники
        for(let col = 0; col <= 6; col++) {
            const idx = row * 10 + col
            if(playerGrid.value[idx] === 1 && playerGrid.value[idx+1] === 1 && 
               playerGrid.value[idx+2] === 1 && playerGrid.value[idx+3] === 1) {
                fourDeckCount++
            }
        }
    }
    for(let col = 0; col < 10; col++) {
        // Вертикальные 4-палубники  
        for(let row = 0; row <= 6; row++) {
            const idx = row * 10 + col
            if(playerGrid.value[idx] === 1 && playerGrid.value[idx+10] === 1 && 
               playerGrid.value[idx+20] === 1 && playerGrid.value[idx+30] === 1) {
                fourDeckCount++
            }
        }
    }
    
    if(fourDeckCount > 1) {
        alert('❌ МАКСИМУМ 1 четырёхпалубник!')
        // Очищаем последнее поле
        playerGrid.value = Array(100).fill(0)
        updateFleetCount()
    }
        }, 0)
}

    const updateFleetCount = () => {
        fleet.value.forEach(type => type.placed = 0)
         for(let i = 0; i < 100; i++) {
            if(playerGrid.value[i] === 1 && !isShipCounted(i)) {
                const length = getshipLength(i)
                if (length >= 1 && length <= 4) {
                    const typeIndex = 4 - length
                        if(fleet.value[typeIndex].placed <fleet.value[typeIndex].count) {
                            fleet.value[typeIndex].placed++
                        }
                }
            }
         }
    }

    const shoot = (i) => {
        if (shotsEnemy.value[i] !==0) return
            shotsEnemy.value[i] = 1
        if (enemyGrid.value[i] === 1) {
            alert('💥 ПОПАЛ!')
        } else {
            alert('💨 Мимо!')
        }
 }

    const enemyPlaceShips = () => {
        for (let i = 0; i < 15; i++) {
        const randomCell = Math.floor(Math.random() * 100)
        enemyGrid.value[randomCell] = 1
      }
      alert('✅ Компьютер расставил корабли! Теперь стреляй по правому полю!')
    }

    </script>

<template>
  <div class="battle-container">

    <div class="fleet-panel" >
        <h3>⚓ Флот</h3>
        <div class="fleetlist" >
            <div v-for="(type, index) in fleet" :key="'fleet-'+index" class="fleet-type">
                {{ type.size }}×{{ type.count }}: {{ type.placed }}/{{ type.count }}
                
            </div>
        </div>
    </div>

    <div class="fleet-status">
        Готово: {{ fleet.every(t => t.placed === t.count) ? '✅' : '⏳' }}
    </div>

    <div class="grid-container">
            <h3> 🛳️ Твои корабли (расставь сам) </h3>
            <div class="grid">
                <button v-for="(cell, i) in playerGrid.flat()"
                :key="'p-'+i"
                :class="['cell', {ship: cell===1, hit: shots[i]===1 && cell ===1, miss:shots[i]===1 && cell===0}]"
                @click="toggleShip(i)">
            </button>
            </div>
        </div>

  <div class="grid-container"> 
        <h3>🤖 Компьютер</h3>
        <div class="grid">
            <button v-for="(cell, i) in enemyGrid.flat()"
            :key="'e-'+i"
            :class="['cell', {hit: shotsEnemy[i]===1 && cell===1, miss: shotsEnemy[i]===1}]"
            @click="shoot(i)">
            </button>
        </div>
        <button @click="enemyPlaceShips" class="start-btn">🤖 Компьютер расставляет корабли</button>
    </div>
  </div>  
</template>

<style scoped>
.battle-container {
    display: flex;
    justify-content: center;
    gap: 30px;
    min-height: 100vh;
    height: auto;
    background-image: url('battle.jpg');
    background-size: cover;
    background-position: center;
    background-attachment: fixed;
    background-repeat: no-repeat;
    padding: 0px;
    margin: 0;
}

.grid-container {
    text-align: center;
}

.grid{
    display: grid;
    grid-template-columns: repeat(10, 35px);
    gap: 1px;
    padding: 5px;
    border: 2px solid navy;
}

.cell {
    width: 35px; height: 35px;
    border: none;
    background: white;
    cursor: pointer;
}

.start-btn {
    margin-top: 10px;
    padding: 10px 20px;
    background: #10b981;
    color:white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 14px;
}

.start-btn:hover {
    background: #059669;
}

.battle-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 115%;
  height: 115%;
  background: url('battle.jpg') center/cover no-repeat;
  background-attachment: fixed;
  z-index: -1; /* Фон позади контента */
}

.fleet-panel {
    width: 130px;
    height: 170px !important;
    background: rgba(0,50,100,0.9);
    color: white;
    padding: 10px;
    border-radius: 8px;
    text-align: center;
    border: 2px solid gold;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    box-shadow: 0 4px 8 px rgba(0,0,0,0.3);
}

.fleet-type {
    margin: 4px 0;
    font-family: monospace;
    font-size: 12px;
    padding: 2px;
}

.fleet-status {
    margin-top: 5px;
    font-weight: bold;
    font-size: 14px;
    padding-top: 5px;
    border-top: 1px solid rgba(255,255,255,0.3);
}

.ship {background: navy !important;}
.hit {background: red !important;}
.miss {background: gray !important;}
</style>