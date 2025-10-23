<template>
    <!-- From Uiverse.io by alexruix --> 
<div class="input-group">
    <input type="task" class="input" id="task" name="task" placeholder="Escreva uma tarefa..." autocomplete="off">
    <input class="button--submit" value="Adicionar" type="submit">
</div>
</template> 

<script>
export default {
  name: 'InputTask',
}
</script>
<style>
    /* From Uiverse.io by alexruix */ 
.input-group {
  display: flex;
  align-items: center;
  margin-bottom: 50px;
}

.input {
    width: 450px;
    height: 100%;
  padding: 0 1rem;
  color: #000000;
  font-size: 15px;
  border: 1px solid #4d73cd;
  border-radius: 6px 0 0 6px;
  background-color: transparent;
}

.button--submit {
  height: 50px;;
  padding: .5em 1em;
  border: none;
  border-radius: 0 6px 6px 0;
  background-color: #4d89cd;
  color: #fff;
  font-size: 15px;
  cursor: pointer;
  transition: background-color .3s ease-in-out;
}

.button--submit:hover {
  background-color: #4d73cd;
}

.input:focus, .input:focus-visible {
  border-color: #4d73cd;
  outline: none;
}

</style>
