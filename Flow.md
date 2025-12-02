                ┌─────────────────────────────────────────────────────┐
                │                     FRONT-END                       │
                │  Usuario interactúa: deposita, puentea, redime      │
                └─────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    (1) Usuario envía ETH para depositar
                                  │
                                  ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                              CHAIN A (Origen)                             │
└───────────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                      ┌────────────────────────┐
                      │        VAULT A         │
                      └────────────────────────┘
                       │ recibe ETH del usuario
                       │
                       │ llama:
                       ▼
             rebaseTokenA.mint(user, amountETH, globalInterestRate)

                      ┌────────────────────────────┐
                      │      REBASE TOKEN A        │
                      └────────────────────────────┘
                       │ asigna interés individual
                       │ actualiza timestamp
                       │ mint tokens a usuario
                       ▼
                 Usuario ahora tiene RBT-A

───────────────────────────────────────────────────────────────────────────
                         (2) Usuario decide puentea RBT
───────────────────────────────────────────────────────────────────────────

FRONT-END envía transacción:
   routerA.ccipSend(
        destinationChain,
        message {
            receiver = usuario en chain B
            tokenAmounts = [ RBT-A , amount ]
            feeToken = LINK
        }
   )

                                  │
                                  ▼

                     ┌─────────────────────────┐
                     │     CCIP ROUTER A       │
                     └─────────────────────────┘
                       │ cobra fees en LINK
                       │ transfiere tokens al pool
                       ▼
               ┌────────────────────────────┐
               │   REBASE TOKEN POOL A      │
               └────────────────────────────┘
                      │ _validateLockOrBurn()
                      │ verifica que msg.sender == routerA
                      │ obtiene userInterestRate
                      │ quema los tokens en Chain A
                      ▼
        lockOrBurnOut = {
             destTokenAddress = address(RebaseTokenB)
             destPoolData     = encode(userInterestRate)
        }

                                  │
                                  ▼
                   CCIP NETWORK (Nodos Chainlink)
        ┌───────────────────────────────────────────────────────────┐
        │ - Validan firmas                                          │
        │ - Quorum de múltiples operadores                          │
        │ - RMN verifica riesgo                                     │
        │ - Ensambla mensaje para destino                            │
        └───────────────────────────────────────────────────────────┘

                                  │
                                  ▼

┌───────────────────────────────────────────────────────────────────────────┐
│                              CHAIN B (Destino)                            │
└───────────────────────────────────────────────────────────────────────────┘

                     ┌─────────────────────────┐
                     │     CCIP ROUTER B       │
                     └─────────────────────────┘
                       │ recibe mensaje CCIP válido
                       │ llama:
                       ▼
               ┌────────────────────────────┐
               │   REBASE TOKEN POOL B      │
               └────────────────────────────┘
                      │ _validateReleaseOrMint()
                      │ verifica msg.sender == routerB
                      │ decodifica destPoolData → userInterestRate
                      │ llama:
                      ▼
           rebaseTokenB.mint(user, amount, userInterestRate)

                      ┌────────────────────────────┐
                      │      REBASE TOKEN B        │
                      └────────────────────────────┘
                       │ asigna tasa individual
                       │ mint tokens exactos quemados en A
                       └───────────────────────────────┐
                                                       ▼
                                         Usuario ahora posee
                                           RBT en la chain B
                                           con su misma tasa
                                           de interés original



🧩 Explicación del diagrama
🔵 1. Depósito

Usuario envía ETH → Vault A

Vault A llama al RebaseToken A

RebaseToken A mintea RBT según interés global

Usuario recibe RBT-A

🔵 2. Paso al bridge cross-chain

Usuario pide mover sus RBT a chain B

FRONT llama al Router A (ccipSend)

Router A transfiere los tokens al Pool A

Pool A quema tokens y crea destPoolData (tasa usuario)

CCIP transporta el mensaje a Chain B

🔵 3. Recepción en chain B

Router B recibe mensaje validado

Router B llama a Pool B

Pool B decodifica destPoolData y llama a:
RebaseTokenB.mint(user, amount, userInterestRate)

🔵 4. Final

El usuario tiene:

Los mismos tokens (misma cantidad)

Igual tasa de interés personal

En la nueva red

🚀 ¿Quieres que te haga otro gráfico pero enfocado SOLO en seguridad?

Ejemplo:

Hacker → Router → Pool → Token


Mostrando exactamente dónde se bloquea al atacante.

O puedo hacer un diagrama interactivo por capas (red origen → CCIP → red destino).