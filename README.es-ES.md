# Demo de Cuenta y ERC20 para el "Encode Starknet.js 101 Workshop"

Instala la versión LTS más reciente de node (al momento de escribir esto, la versión es v16.16.0) 

Ejecuta `npm install` en este directorio.

En tu propio código, por favor ejecuta `npm install starknet@next` para obtener la versión más reciente de starknet.js.

El contrato de Cuenta utilizado en este taller fue creado por [OpenZeppelin](https://github.com/OpenZeppelin/cairo-contracts): **versión de contrato 0.5.1**


**Ejemplo de cuentas de Argent**:
Para un ejemplo de cómo hacer esto con la cuenta de Argent, echa un vistazo a este [tutorial](https://github.com/0xs34n/starknet.js-account).

La compilación de Account.json se realizó utilizando Nile y estas [instrucciones](https://github.com/OpenZeppelin/cairo-contracts#first-time).

El class hash se obtuvo con la herramienta [Starkli](https://github.com/xJonathanLEI/starkli).


## TEORÍA

Explicaciones de alto nivel de StarkWare:

https://starkware.notion.site/Deploy-a-contract-and-an-account-on-StarkNet-ed2fd13301d2414e8223bb72bb90e386

## Iniciar la demo:

**NOTA**: esta demo fue realizada y probada con la devnet local, lo cual recomendamos hacer también.

1. Instala la devnet siguiendo la [documentación](https://shard-labs.github.io/starknet-devnet/docs/intro) oficial 
2. Ve al repositorio de la devnet e inicia:
`starknet-devnet --seed 0` -> `--seed 0` asegura la creación de las mismas cuentas predesplegadas cada vez

### 1. Precalcular Dirección + Enviar Fondos

`node precalculate_address.js`

### 2. Desplegar Cuenta

`node deploy_account.js`

**NOTA:** si inicias así, el taller se ejecutará en la testnet goerli.

Para iniciar con la **devnet local**:
Ve al repositorio del taller e inicia de la siguiente manera:
`STARKNET_PROVIDER_BASE_URL=http://127.0.0.1:5050/ node deploy_account.js`

### 3. Desplegar ERC20 e interactuar

**NOTA:** probado únicamente en devnet

`STARKNET_PROVIDER_BASE_URL=http://127.0.0.1:5050/ node deploy_erc20.js`

---

## Videos:
Este taller, junto con información general sobre starknet.js, se muestra en los siguientes videos:

- https://www.youtube.com/watch?v=gqj0ENOE0EE
  
- https://youtu.be/6jGlDBRvckU?t=2167

**Nota:** estos videos están desactualizados con respecto al código, pero siguen siendo una buena introducción a Starknet.js

## ¿Preguntas?

Pregunta en el canal #starknet-js en el [Discord de StarkNet](https://discord.gg/C2JsG2j7Fs)

DMs - 0xSean#1534 en Discord
