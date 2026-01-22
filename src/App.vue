<!-- Composition API (script setup) -->

<script setup>
import { ref, onMounted } from "vue"

const newColor = ref("")
const colors = ref([])
const toast = ref(null)

const paletteColors = [
  { name: "Bleu foncé", hex: "#001f3f" },
  { name: "Bleu clair", hex: "#7FDBFF" },
  { name: "Rouge vif", hex: "#FF4136" },
  { name: "Vert clair", hex: "#2ECC40" },
  { name: "Jaune soleil", hex: "#FFDC00" },
  { name: "Orange vif", hex: "#FF851B" },
  { name: "Violet clair", hex: "#B10DC9" },
  { name: "Rose pâle", hex: "#F012BE" },
  { name: "Gris clair", hex: "#DDDDDD" },
  { name: "Noir profond", hex: "#111111" }
]

function saveColors() {
  localStorage.setItem("colors", JSON.stringify(colors.value))
}

function generatePalette() {
  colors.value = []
  for (let i = 0; i < 100; i++) {
    const hue = Math.floor(i * 3.6)
    colors.value.push({
      name: "Grade " + (i + 1),
      hex: `hsl(${hue}, 80%, 50%)`
    })
  }
  saveColors()
}

function addColor() {
  if (!newColor.value) return

  for (let i = 0; i < 10; i++) {
    colors.value.push({
      name: "Shade " + (i + 1),
      hex: `color-mix(in srgb, ${newColor.value}, black ${i * 10}%)`
    })
  }

  newColor.value = ""
  saveColors()
}

function removeColor(index) {
  colors.value.splice(index, 1)
  saveColors()
}

function removeAll() {
  colors.value = []
  saveColors()
}

function copyColor(color) {
  navigator.clipboard.writeText(color.hex)
  showToast(color.hex + " copied!")
}

function showToast(message) {
  if (!toast.value) return
  toast.value.innerText = message
  toast.value.classList.add("show")
  setTimeout(() => {
    toast.value.classList.remove("show")
  }, 2000)
}

onMounted(() => {
  const saved = localStorage.getItem("colors")
  if (saved) {
    colors.value = JSON.parse(saved)
  }
})
</script>

























<template>
  
 <div id="app">
    <header>
      <h2>Magic Palette Generator</h2>
      <p class="subtitle">Create beautiful gradients and color schemes instantly</p>

      <div class="controls">
        <button @click="generatePalette">
          <span>✨ Generate Rainbow</span>
        </button>

        <div class="input-group">
          <input v-model="newColor" placeholder="Enter color name or hex..." @keyup.enter="addColor">
        </div>

        <button @click="addColor">
          <span>➕ Create Shades</span>
        </button>

        <button class="secondary danger" @click="removeAll">
          <span>🗑️ Clear All</span>
        </button>
      </div>
    </header>

    <div class="stats-bar">
      <span>Total Colors: <strong>{{ colors.length }}</strong></span>
      <span v-if="colors.length === 0">Start by generating a palette or adding a custom color!</span>
    </div>

    <div class="grid">
      <div class="empty-state" v-if="colors.length === 0">
        <p>No colors yet. Let's make some magic! 🎨</p>
      </div>

      <div class="color-card" v-for="(color, index) in colors" :key="index"
        :style="{ animationDelay: index * 0.05 + 's' }">
        <div class="color-preview" :style="{ backgroundColor: color.hex }">
          <div class="card-actions">
            <button class="action-btn" @click="copyColor(color)">📋 Copy Hex</button>
            <button class="action-btn danger" @click.stop="removeColor(index)">🗑️ Remove</button>
          </div>
        </div>
        <div class="card-info">
          <span class="color-name">{{ color.name }}</span>
          <span class="color-hex">{{ color.hex }}</span>
        </div>
      </div>
    </div>

    <!-- Notification Toast -->
    <div class="toast" ref="toast">Color copied to clipboard!</div>
  </div>




</template>



















<!-- 
methode Options API -->
<!-- 
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
  <title>Magic Palette Generator</title>
</head>

<body>
  <div id="app">
    <header>
      <h2>Magic Palette Generator</h2>
      <p class="subtitle">Create beautiful gradients and color schemes instantly</p>

      <div class="controls">
        <button @click="generatePalette">
          <span>✨ Generate Rainbow</span>
        </button>

        <div class="input-group">
          <input v-model="newColor" placeholder="Enter color name or hex..." @keyup.enter="addColor">
        </div>

        <button @click="addColor">
          <span>➕ Create Shades</span>
        </button>

        <button class="secondary danger" @click="removeAll">
          <span>🗑️ Clear All</span>
        </button>
      </div>
    </header>

    <div class="stats-bar">
      <span>Total Colors: <strong>{{ colors.length }}</strong></span>
      <span v-if="colors.length === 0">Start by generating a palette or adding a custom color!</span>
    </div>

    <div class="grid">
      <div class="empty-state" v-if="colors.length === 0">
        <p>No colors yet. Let's make some magic! 🎨</p>
      </div>

      <div class="color-card" v-for="(color, index) in colors" :key="index"
        :style="{ animationDelay: index * 0.05 + 's' }">
        <div class="color-preview" :style="{ backgroundColor: color.hex }">
          <div class="card-actions">
            <button class="action-btn" @click="copyColor(color)">📋 Copy Hex</button>
            <button class="action-btn danger" @click.stop="removeColor(index)">🗑️ Remove</button>
          </div>
        </div>
        <div class="card-info">
          <span class="color-name">{{ color.name }}</span>
          <span class="color-hex">{{ color.hex }}</span>
        </div>
      </div>
    </div>

    <!-- Notification Toast -->
    <!-- <div class="toast" ref="toast">Color copied to clipboard!</div>
  </div>

  <script>
    const app = Vue.createApp({
      data() {
        return {
          newColor: "",
          colors: [],
          paletteColors: [
            { name: "Bleu foncé", hex: "#001f3f" },
            { name: "Bleu clair", hex: "#7FDBFF" },
            { name: "Rouge vif", hex: "#FF4136" },
            { name: "Vert clair", hex: "#2ECC40" },
            { name: "Jaune soleil", hex: "#FFDC00" },
            { name: "Orange vif", hex: "#FF851B" },
            { name: "Violet clair", hex: "#B10DC9" },
            { name: "Rose pâle", hex: "#F012BE" },
            { name: "Gris clair", hex: "#DDDDDD" },
            { name: "Noir profond", hex: "#111111" }
          ]
        }
      },
      methods: {
        removeColor(index) {
          this.colors.splice(index, 1)
          this.saveColors()
        },
        generatePalette() {
          this.colors = []
          for (let i = 0; i < 100; i++) {
            const hue = Math.floor(i * 3.6);
            const colorString = `hsl(${hue}, 80%, 50%)`;
            this.colors.push({
              name: "Grade " + (i + 1),
              hex: colorString
            })
          }
          this.saveColors()
        },
        copyColor(color) {
          navigator.clipboard.writeText(color.hex)
          this.showToast(color.hex + " copied!")
        },
        removeAll() {
          this.colors = []
          this.saveColors()
        },
        addColor() {
          if (this.newColor !== "") {
            // Start with the base color itself if you want, or just shades
            // Current logic: Just 10 shades mixed with black
            for (let i = 0; i < 10; i++) {
              // Using modern CSS color-mix for the logic if supported, 
              // but for stability we just store the string.
              // However, we need to make sure the browser renders it. 
              let mix = `color-mix(in srgb, ${this.newColor}, black ${i * 10}%)`
              this.colors.push({
                name: "Shade " + i,
                hex: mix
              });
            }
            this.newColor = "";
            this.saveColors();
          }
        },
        saveColors() {
          localStorage.setItem("colors", JSON.stringify(this.colors))
        },
        showToast(message) {
          const toast = this.$refs.toast;
          toast.innerText = message;
          toast.classList.add('show');
          setTimeout(() => {
            toast.classList.remove('show');
          }, 2000);
        }
      },
      mounted() {
        const savedColors = localStorage.getItem("colors")
        if (savedColors) {
          this.colors = JSON.parse(savedColors)
        }
      }
    })

    app.mount("#app")
  </script>
</body>

</html>
    
 
    




  
 --> 
