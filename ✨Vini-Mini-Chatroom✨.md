<img width="420" alt="Schermafbeelding 2023-05-15 om 22 18 49" src="https://github.com/zenitba/connecting-people-my-first-chatroom/assets/112856019/3757aca5-7ee0-4c07-a64e-a4be4feeaaed">

>

# ✅ Opdracht criteria

**De focus van deze sprint:**

De focus van deze sprint ligt op het maken van multi-user omgeving door het opzetten van een real-time verbinding tussen client en server.

**Het doel van deze opdracht:**

Je leert in deze deeltaak kleine aanpassingen maken aan een realtime webapp. Daarna leer je de huisstijl van een opdrachtgever toe te passen op deze webapp. Als je tijd over hebt zijn er een aantal uitdagingen, je voegt dan functionaliteit toe aan de chatroom die je als basis krijgt.

### Voor deze leertaak gelden de gedragscriteria:

`P: Je combineert aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving om een passende oplossing voor een opdrachtgever te realiseren.`

`L: Je maakt aangeboden en zelf gevonden materie eigen en gebruikt dit bij leertaken, deelt ervaring binnen de squad.`

**Deze opdracht is ✅ als:**

* De chatroom staat live en is opgemaakt naar de huisstijl van een opdrachtgever.

**Optineel functies bij de Chatrooms**

* ✅Voeg support toe voor het kiezen van een nickname en gebruik dit bij het versturen van berichten.

* ✅Verstuur (emit) een event als iemand connect of disconnect.

* ✅Voeg {gebruiker} is aan het typen functionaliteit toe.

* ✅Laat zien wie er online is.


# Bouwen
Ik heb de deeltaak gefork van Justus en vanuit daar heb ik een chatroom gemaakt in de huisstijl van de opdrachtgever.

Ik wou mijzelf een uitdaging geven dus heb ik de optionele functies toegevoegd in de chatroom.

**✅Voeg support toe voor het kiezen van een nickname en gebruik dit bij het versturen van berichten.**

```html
    <label for="handle">Gebruikersnaam</label>
```

**✅Verstuur (emit) een event als iemand connect of disconnect.**

```node
// aantal gebruiker waneer connected
io.on('connection', (socket) => {
  console.log('a user connected', socket.id)
  // aantal gebruiker waneer gebruiker online is
  count++
  io.emit('usercount', count)

  socket.on('chat', (data) => {
    io.emit('chat', data)
  })

  socket.on('disconnect', () => {
    console.log('user disconnected', socket.id)
    // aantal gebruiker waneer disconnected
    count--
    io.emit('usercount', count)
  })

  socket.on('typing', function(data){
    socket.broadcast.emit('typing', data);
})
})
```

**✅Voeg {gebruiker} is aan het typen functionaliteit toe.**

```js
/*waneer gebruiker typt*/
input.addEventListener('keypress', function(){
  socket.emit('typing', handle.value)
})
/*melding waneer andere gebruiker typt*/
socket.on('typing', data => {
  feedback.innerHTML = `<p><em> ${data} typ een bericht...</em></p>`
})
```

**✅Laat zien wie er online is.**

```js
let count =  document.querySelector('#count');
```

