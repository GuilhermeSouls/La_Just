# Especificação Técnica: P2P LAN Gaming Efêmera

## 1. Visão Geral

* **Objetivo:** Estabelecer uma conexão de rede local (LAN) virtual e efêmera sob demanda entre jogadores remotos para uma única sessão de jogo, utilizando tunelamento P2P leve e sem necessidade de configurações complexas de rede (Port Forwarding).
* **Stack Escolhida:** * **Core/Motor de Rede (Daemon):** Go (Golang) — ideal para concorrência, manipulação de baixo nível (interfaces TUN/TAP) e compilação em binário único leve. Bibliotecas de STUN/ICE (ex: `pion/webrtc` ou STUN puro) para NAT Traversal.
* **Interface de Usuário (GUI):** HTML/JS/CSS puro servido localmente via WebSockets/API REST pelo daemon Go, ou framework leve como Wails (Tauri-like para Go), garantindo o desacoplamento total exigido no escopo.


* **Diretório Raiz:** `/home/guilhermehfs/Documentos/SDD/La_Just/` *(Preenchimento reservado ao usuário)*

## 2. Árvore de Diretórios

```text
[/home/guilhermehfs/Documentos/SDD/La_Just/
├── core/                       # Motor de rede isolado (Backend/Daemon)
│   ├── network/                # Lógica de interface TUN/TAP e roteamento virtual
│   ├── p2p/                    # Hole punching (STUN) e transporte P2P
│   ├── session/                # Gerenciamento de estado em RAM (códigos, IPs, peers)
│   └── main.go                 # Entrypoint do motor de rede
├── gui/                        # Interface de usuário isolada (Frontend)
│   ├── src/                    # Telas, componentes e assets
│   └── client.js               # Comunicação WebSocket/REST com o Core
├── api/                        # Contratos e DTOs entre Core e GUI
│   └── messages.go             # Definição de payloads de comunicação
├── build/                      # Scripts e artefatos de compilação (binário único)
└── go.mod                      # Dependências do projeto

```

## 3. Regras de Negócio e Fluxos

* **Efemeridade Estrita:** Nomes de exibição, códigos de sala e tabelas de roteamento virtual devem existir exclusivamente na memória RAM. Nenhuma operação de I/O em disco deve ser realizada para persistência de sessão.
* **Isolamento da Sessão:** A desconexão ou o encerramento do processo pelo usuário "Host" deve disparar um evento broadcast via P2P (ou encerramento do túnel) que invalida o código da sala e derruba imediatamente as conexões de todos os convidados.
* **Resolução de Conflitos de IP:** O módulo `network` deve implementar um algoritmo determinístico (ex: hash simples do código da sala + identificador do peer) para alocar endereços IPv4 dentro de uma sub-rede privada designada (ex: `10.13.0.0/16`), garantindo zero colisões sem necessidade de um servidor DHCP centralizado.
* **Tratamento de Erros:** * Se o NAT Traversal falhar (Symmetric NAT em ambas as pontas), o core deve abortar a conexão graciosamente e enviar um payload de erro à GUI indicando "Conexão P2P bloqueada pelo roteador". Não haverá fallback para Relay/TURN no MVP.
* Perda de heartbeat/ping entre os peers deve resultar na remoção instantânea do usuário da lista da GUI após um timeout curto (ex: 5 segundos).



## 4. Contratos e Lógica Básica

A comunicação entre o desacoplado motor de rede e a GUI ocorrerá via chamadas locais (REST ou WebSockets). Abaixo os contratos lógicos centrais:

```go
// Contrato de Sessão (api/messages.go)
type CreateRoomRequest struct {
    DisplayName string `json:"displayName"`
}

type CreateRoomResponse struct {
    RoomCode  string `json:"roomCode"`
    VirtualIP string `json:"virtualIp"`
}

type JoinRoomRequest struct {
    DisplayName string `json:"displayName"`
    RoomCode    string `json:"roomCode"`
}

type PeerState struct {
    DisplayName string `json:"displayName"`
    VirtualIP   string `json:"virtualIp"`
    LatencyMs   int    `json:"latencyMs"`
    Status      string `json:"status"` // "connected", "disconnected"
}

// Assinaturas do Motor P2P
type TunnelManager interface {
    InitializeInterface(ip string, mask string) error
    StartNATTraversal(stunServer string) (PublicEndpoint, error)
    ConnectToPeer(remoteEndpoint string) error
    Teardown() error
}

```

## 5. Roteiro de Implementação (Passo a Passo para a IA Local)

* **Passo 1:** Inicializar o repositório Go no `/home/guilhermehfs/Documentos/SDD/La_Just/` via `go mod init` e criar a estrutura exata de diretórios definida na Seção 2.
* **Passo 2:** Desenvolver o módulo `core/network`. Implementar a criação da interface de rede virtual (TUN/TAP) com alocação determinística de IP baseada no algoritmo de sub-rede isolada (ex: `10.13.x.x`).
* **Passo 3:** Desenvolver o módulo `core/p2p`. Implementar o cliente STUN para descobrir o IP público/porta e a lógica básica de UDP Hole Punching.
* **Passo 4:** Desenvolver o módulo `core/session`. Implementar o gerenciador em memória que gera códigos de sala únicos e mapeia `Nomes de Exibição` para IPs Virtuais e endpoints públicos.
* **Passo 5:** Criar o `core/main.go` expondo os contratos da Seção 4 através de uma API local (WebSocket na porta `localhost:9999`) para receber comandos e emitir telemetria (ping).
* **Passo 6:** Implementar o frontend (`gui/`). Criar uma interface single-page simples com três estados: Inicial (Criar/Entrar), Carregamento (Hole Punching) e Ativa (Lista de Peers com latência).
* **Passo 7:** Integrar Frontend e Backend. O frontend fará os requests para o WebSocket local. Testar a montagem e desmontagem completa da interface virtual e o isolamento de memória durante o encerramento do processo.
