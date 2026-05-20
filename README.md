function CardJogador() {

  const nome = "Victor Wembanyama"
  const time = "San Antonio Spurs"
  const posicao = "Pivô"
  const altura = "2,24m"
  const numero = "1"

  function seguir() {
    alert("Você seguiu " + nome)
  }

  return (
    <div className="card">

      <img
        src="https://upload.wikimedia.org/wikipedia/commons/6/6d/Victor_Wembanyama_2023.jpg"
        alt="Wembanyama"
      />

      <h1>{nome}</h1>

      <p><strong>Time:</strong> {time}</p>
      <p><strong>Posição:</strong> {posicao}</p>
      <p><strong>Altura:</strong> {altura}</p>
      <p><strong>Número:</strong> {numero}</p>

      <button onClick={seguir}>
        Seguir jogador
      </button>

    </div>
  )
}

export default CardJogador

import './App.css'
import CardJogador from './CardJogador'

function App() {
  return (
    <div className="container">

      <CardJogador />
      <CardJogador />
      <CardJogador />

    </div>
  )
}

export default App

body {
  font-family: Arial;
  background-color: lightgray;
}

.container {
  display: flex;
  justify-content: center;
  gap: 20px;
  flex-wrap: wrap;
}

.card {
  width: 260px;
  background-color: white;
  padding: 20px;
  text-align: center;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

.card img {
  width: 120px;
  border-radius: 50%;
  margin-bottom: 10px;
}

.card h1 {
  color: black;
  font-size: 20px;
}

.card p {
  margin: 5px 0;
}

.card button {
  margin-top: 10px;
  background-color: black;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 6px;
  cursor: pointer;
}

.card button:hover {
  background-color: #333;
}
