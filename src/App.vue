<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'

const produtos = ref([])
const novo_produto = reactive({
  nome: '',
  preco: 0,
})

async function buscarProdutos() {
  const response = await axios.get('/produtos')
  produtos.value = response.data
}

async function adicionarProduto() {
  const response = await axios.get('/produtos/', novo_produto)
  novo_produto.nome = ''
  novo_produto.preco = 0
}
</script>

<template>
  <h1>Listagem de Produtos</h1>
  <form>
    <input v-model="novo_produto.nome" placeholder="Nome do Produto" />
    <input v-model.number="novo_produto.preco" type="number" placeholder="Preço do Produto" />
    <button type="button" @click="adicionarProduto">Adicionar Produto</button>
  </form>
  <ul>
    <li v-for="produto in produtos" :key="produto.id">{{ produto.nome }}</li>
  </ul>
  <button @click="buscarProdutos">buscar</button>
</template>

<style scoped></style>
